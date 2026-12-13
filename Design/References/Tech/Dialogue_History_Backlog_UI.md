# Dialogue History / Backlog UI 시스템

리서치 날짜: 2026-12-13

## 개요

**대화 기록(백로그)** — 플레이어가 지나간 대사를 스크롤해서 다시 읽을 수 있는 UI.  
비주얼 노벨에서는 필수, 액션 게임에서도 빠른 대사가 많거나 협동 중 한 명이 놓쳤을 때 유용.

OnionCat은 `Dialogue.Play` / `Dialogue.Say`로 말풍선 대사를 쓰는데,  
두 플레이어가 동시에 게임을 하다 보면 **스토리 대사를 한 명이 흘려보내는 일**이 자주 생긴다.  
"[메뉴] → 대화 기록" 탭으로 지나간 대사를 한국어로 다시 읽을 수 있으면 접근성·몰입 모두 향상.

---

## Unity 구현 방법

### 1. 대사 로그 데이터 구조

```csharp
public struct DialogueLine
{
    public string SpeakerName;    // "낡은 책", "새벽"
    public Color NameColor;       // 이름표 색
    public string Text;           // 본문
    public float Timestamp;       // Time.unscaledTime — 언제 나왔는지
}
```

### 2. DialogueLogger — 싱글턴 수집기

```csharp
public class DialogueLogger : MonoBehaviour
{
    public static DialogueLogger Instance { get; private set; }

    // 최대 100줄만 보관 (성능)
    private readonly List<DialogueLine> _log = new(100);
    public IReadOnlyList<DialogueLine> Log => _log;

    public event System.Action OnLogUpdated;

    void Awake()
    {
        if (Instance != null) { Destroy(gameObject); return; }
        Instance = this;
        DontDestroyOnLoad(gameObject);
    }

    public void Record(string speaker, Color nameColor, string text)
    {
        if (_log.Count >= 100) _log.RemoveAt(0);
        _log.Add(new DialogueLine
        {
            SpeakerName = speaker,
            NameColor   = nameColor,
            Text        = text,
            Timestamp   = Time.unscaledTime
        });
        OnLogUpdated?.Invoke();
    }
}
```

### 3. 기존 Dialogue.Say에 훅 연결

`Dialogue.Say` 호출부에 한 줄 추가:

```csharp
// Dialogue.cs 안의 Say 메서드
public static void Say(Transform speaker, string name, string text, Color nameColor)
{
    // 기존 말풍선 로직 ...

    // 로그 기록 추가
    DialogueLogger.Instance?.Record(name, nameColor, text);
}
```

### 4. 백로그 UI — ScrollRect + 동적 셀

```csharp
public class DialogueBacklogUI : MonoBehaviour
{
    [SerializeField] ScrollRect scrollRect;
    [SerializeField] RectTransform content;
    [SerializeField] DialogueLogCell cellPrefab;   // TMP_Text 두 개 (이름·본문)

    readonly List<DialogueLogCell> _cells = new();

    void OnEnable()
    {
        Rebuild();
        DialogueLogger.Instance.OnLogUpdated += Rebuild;
        // 열 때 가장 최근(아래)으로 스크롤
        Canvas.ForceUpdateCanvases();
        scrollRect.verticalNormalizedPosition = 0f;
    }

    void OnDisable()
    {
        if (DialogueLogger.Instance)
            DialogueLogger.Instance.OnLogUpdated -= Rebuild;
    }

    void Rebuild()
    {
        // 기존 셀 초기화 (풀 미구현 시 간단히 DestroyImmediate)
        foreach (var c in _cells) Destroy(c.gameObject);
        _cells.Clear();

        foreach (var line in DialogueLogger.Instance.Log)
        {
            var cell = Instantiate(cellPrefab, content);
            cell.Set(line.SpeakerName, line.NameColor, line.Text);
            _cells.Add(cell);
        }
    }
}
```

### 5. DialogueLogCell 프리팹 구조

```
DialogueLogCell (HorizontalLayoutGroup)
  ├─ NameLabel (TMP_Text, 고정 너비 120px, Galmuri11, 색상 = nameColor)
  └─ LineText  (TMP_Text, 나머지 너비, Galmuri11, 흰색, word wrap)
```

ContentSizeFitter를 셀에 추가해 Text 높이에 맞게 자동 늘어나게.

### 6. 열기 조작

- **키보드 모드** : `Tab` 또는 `Esc 메뉴 → 대화 기록` 탭
- **패드 모드** : `Select/Back + Y` 콤보 or 일시정지 메뉴 하위 탭
- 열리는 순간 `Time.timeScale = 0` (일시정지) → 닫으면 복귀 (GameManager를 거치지 않고 직접 조작해도 무방 — 단, `IsGameplayActive` 플래그는 꺼야 조작이 새지 않음)

---

## OnionCat 적용 포인트

### 협동 중 "놓친 대사" 문제 해결

P2(양파)가 마우스 조준에 집중하다 보면 P1(고양이)이 본 말풍선을 완전히 흘리는 경우가 많음.  
`Dialogue.Play` 한 줄마다 `DialogueLogger.Record`를 호출해두면  
두 플레이어 모두 메뉴에서 언제든 기록을 확인 가능.

### 말하는 책 / 그리모 대사 가독성

스토리 대사는 한 자씩 출력되는 말풍선이라 빠른 플레이어가 클릭으로 넘기면 **상대방이 읽기 전에 사라진다**.  
백로그 UI가 있으면 "빠른 넘기기 허용 + 나중에 다시 읽기"를 동시에 지원.

### 구현 순서 (추천)

1. `DialogueLine` struct + `DialogueLogger` 추가 (코드 5분)
2. `Dialogue.Say`에 `Record()` 한 줄 추가
3. 가장 단순한 ScrollRect 창 하나로 테스트 (UI는 나중에 다듬어도 됨)
4. 일시정지 메뉴 탭 or 단독 단축키로 열기 연결
5. 셀 디자인은 Galmuri11 + 이름표 색상 반영

### 주의

- 런 로그는 **런 중에만** 유효 → 씬 전환 시 `DialogueLogger._log.Clear()` 또는 DontDestroyOnLoad 대신 런 범위를 GameManager 수명에 맞춤
- 100줄 상한으로 메모리 걱정 없음 (한 줄 ≈ 수백 바이트)
- **TMP 동적 아틀라스 주의**: 백로그 창을 열 때 새 한글 글자가 처음 그려지면 아틀라스가 커질 수 있음 → 커밋 전 `ClearFontAssetData(true)` 습관 유지

---

## 참고 링크

- [Unity ScrollRect 공식 문서](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/script-ScrollRect.html)
- [TextMeshPro 한글 동적 아틀라스 가이드](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/FontAssetsCreator.html)
- [ContentSizeFitter + VerticalLayoutGroup 자동 높이](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/HOWTO-UIFitContentSize.html)
