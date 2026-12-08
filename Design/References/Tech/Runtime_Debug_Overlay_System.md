# Runtime Debug Overlay System

리서치 날짜: 2026-12-08

## 개요

게임이 실행 중인 상태에서 개발자가 필요한 수치(FPS, 현재 GameState, 고양이·작물 HP, 현재 장비, 웨이브 번호, 적 수 등)를 화면 한쪽에 오버레이로 표시하는 시스템. 버튼 하나로 켜고 끌 수 있고, 릴리즈 빌드에서는 완전히 제거된다.

OnionCat에는 `OnionCat > Debug` 메뉴와 `HitFeelSettings.asset` 런타임 조절이 이미 있지만, **플레이 중 수치를 화면에서 바로 읽는 오버레이**가 없어 개발 테스트 속도를 높이는 데 유용하다.

## Unity 구현 방법

### 1. DebugOverlay 컴포넌트 (IMGUI 방식)

가장 단순한 방법. 별도 Canvas 없이 OnGUI로 그림.

```csharp
#if UNITY_EDITOR || DEVELOPMENT_BUILD
public class DebugOverlay : MonoBehaviour
{
    private bool _visible = false;
    private static DebugOverlay _instance;

    private void Awake()
    {
        if (_instance != null) { Destroy(gameObject); return; }
        _instance = this;
        DontDestroyOnLoad(gameObject);
    }

    private void Update()
    {
        // F1 키로 토글 (개발 빌드 전용)
        if (Input.GetKeyDown(KeyCode.F1))
            _visible = !_visible;
    }

    private void OnGUI()
    {
        if (!_visible) return;

        GUI.color = new Color(0, 0, 0, 0.6f);
        GUI.DrawTexture(new Rect(8, 8, 300, 220), Texture2D.whiteTexture);
        GUI.color = Color.white;

        GUILayout.BeginArea(new Rect(16, 16, 284, 204));
        GUILayout.Label($"FPS: {(1f / Time.unscaledDeltaTime):F1}");
        GUILayout.Label($"State: {GameManager.Instance?.State}");
        GUILayout.Label($"HP: {GameManager.Instance?.Run?.Hp}");
        GUILayout.Label($"Enemies: {EnemyBase.Active.Count}");
        GUILayout.Label($"Room: {DungeonManager.Instance?.CurrentRoomId}");
        GUILayout.Label($"Seeds: {GameManager.Instance?.Run?.Seeds}");
        GUILayout.Label($"Chapter: {MetaProgress.data?.chapter}");
        GUILayout.EndArea();
    }
}
#endif
```

### 2. 릴리즈 빌드에서 완전 제거

```csharp
// Bootstrap 씬에서 조건부 추가
#if UNITY_EDITOR || DEVELOPMENT_BUILD
var debugGo = new GameObject("DebugOverlay");
debugGo.AddComponent<DebugOverlay>();
#endif
```

또는 `PlayerSettings > Scripting Define Symbols`에서 `DEVELOPMENT_BUILD`를 제어.

### 3. 커스텀 항목 등록 (확장 패턴)

```csharp
public class DebugOverlay : MonoBehaviour
{
    private static readonly List<Func<string>> _lines = new();

    public static void Register(Func<string> lineProvider) =>
        _lines.Add(lineProvider);

    // 사용 예 (어느 컴포넌트에서든)
    // DebugOverlay.Register(() => $"CatSpecial Gauge: {wildGauge:F1}");
}
```

각 시스템이 자기 수치를 직접 등록 → DebugOverlay는 출력만 담당.

### 4. TextMeshPro Canvas 방식 (더 예쁜 버전)

```
Canvas (Overlay, Sort Order 999)
  └── DebugPanel (Image, 반투명 배경)
       └── DebugText (TMP_Text, monospace)
```

```csharp
private void Update()
{
    if (!_visible) return;
    _sb.Clear();
    _sb.AppendLine($"FPS {(1f / Time.unscaledDeltaTime):F0}");
    // ... 나머지 항목
    _debugText.SetText(_sb);
}
```

StringBuilder를 재사용하면 GC Alloc 없음.

### 5. Pixel Art 프로젝트 주의사항

- IMGUI는 Pixel Perfect Camera와 무관하게 화면 픽셀 기준으로 그려짐 → 위치·크기가 화면 해상도에 고정되지 않음
- TMP Canvas Overlay 방식도 동일 (UI Scale 무관)
- 개발 빌드 전용이므로 디자인 품질보다 가독성 우선 — 고정 폰트 크기(14~16px)

## OnionCat 적용 포인트

### 바로 등록하면 유용한 항목

| 항목 | 코드 경로 |
|------|-----------|
| FPS | `1f / Time.unscaledDeltaTime` |
| GameState | `GameManager.Instance.State` |
| HP | `GameManager.Instance.Run.Hp` |
| 고양이 대쉬 충전량 | `CatController.dashCharges` |
| 야성 게이지 | `CatSpecial.gauge` (private이면 property 추가) |
| 활성 적 수 | `EnemyBase.Active.Count` |
| 현재 방 ID | `DungeonManager.Instance.CurrentRoomId` |
| 씨앗(골드) | `GameManager.Instance.Run.Seeds` |
| 이야기 단계 | `MetaProgress.data.chapter` |
| 시간 스케일 | `Time.timeScale` |

### 기존 디버그 시스템과의 역할 분담

| 기존 | 역할 |
|------|------|
| `OnionCat > Debug` 에디터 메뉴 | 세트 지급, 무적, 적 제거 — **능동적 조작** |
| `HitFeelSettings.asset` | 타격감 수치 런타임 조절 |
| **DebugOverlay (신규)** | 현재 상태 수치 **읽기 전용 표시** |

### 구현 순서 (추정 2시간 이내)
1. `DebugOverlay.cs` 생성 (IMGUI 방식, F1 토글)
2. Bootstrap.cs 에서 `#if DEVELOPMENT_BUILD` 조건부 생성
3. GameManager, EnemyBase, RunData에서 주요 수치 public 접근자 확인·추가
4. `#define DEVELOPMENT_BUILD`로 테스트, 릴리즈 빌드에서 사라지는지 확인

## 참고 링크
- Unity IMGUI Reference: https://docs.unity3d.com/Manual/GUIScriptingGuide.html
- Unity Scripting Define Symbols: https://docs.unity3d.com/Manual/CustomScriptingSymbols.html
- TMP_Text.SetText(StringBuilder): https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/api/TMPro.TMP_Text.html
