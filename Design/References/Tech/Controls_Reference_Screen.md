# Controls Reference Screen

리서치 날짜: 2026-12-17

## 개요

**조작법 참고 화면**은 플레이어가 언제든지 꺼낼 수 있는 "게임 내 치트시트"다. 메인 메뉴와 일시정지 메뉴에서 접근할 수 있고, 현재 연결된 입력 장치에 따라 패드 아이콘 / 키보드 아이콘을 자동으로 전환한다.

OnionCat처럼 **비대칭 2인 조작**이 있는 게임에서 특히 중요하다:
- 고양이(패드 or WASD)와 작물(마우스+키보드)의 조작이 완전히 다름
- 패드 모드 / 키보드 모드에 따라 고양이 조작도 바뀜
- 처음 플레이하는 P2가 조작을 까먹을 경우 게임을 멈추지 않고 확인하고 싶음

메인 메뉴에 "조작법" 항목이 이미 있으므로(현재 `GameManager.ChangeState` 흐름 확인 필요), 그것의 내용을 체계화하는 작업이 이 주제의 핵심.

## Unity 구현 방법

### 1. 화면 구성

```
┌─────────────────────────────────────────────┐
│          조작법                              │
├───────────────────┬─────────────────────────┤
│ 🐱 고양이 (P1)   │ 🧅 작물 (P2)             │
│ [패드 / 키보드]   │ [마우스+키보드]           │
│                   │                         │
│ ← →  이동        │  마우스 조준·발사         │
│  A   대쉬        │  우클릭  실드            │
│  X   할퀴기      │  Q W E  스킬            │
│  Y   특수 공격   │  R      식물 심기        │
│  B   털뭉치 던지기│  1~5    가방            │
│  RB  합동기      │  Space  합동기           │
└───────────────────┴─────────────────────────┘
```

### 2. 패드 연결 감지 → 자동 전환

```csharp
using UnityEngine.InputSystem;

public class ControlsReferenceScreen : MonoBehaviour
{
    [SerializeField] private GameObject padLayout;
    [SerializeField] private GameObject keyboardLayout;

    private void OnEnable()
    {
        InputSystem.onDeviceChange += OnDeviceChange;
        RefreshLayout();
    }

    private void OnDisable()
    {
        InputSystem.onDeviceChange -= OnDeviceChange;
    }

    private void OnDeviceChange(InputDevice device, InputDeviceChange change) => RefreshLayout();

    private void RefreshLayout()
    {
        bool hasPad = Gamepad.all.Count > 0;
        padLayout.SetActive(hasPad);
        keyboardLayout.SetActive(!hasPad);
    }
}
```

### 3. 버튼 아이콘 자동 교체

New Input System의 `InputActionAsset`을 활용해 바인딩이 바뀌면 아이콘도 바뀌게:

```csharp
[System.Serializable]
public class BindingIcon
{
    public string actionName;    // "Dash"
    public string scheme;        // "Cat" or "Onion"
    public Image  iconImage;
    public TMP_Text labelText;
}

public class ControlsIconRefresher : MonoBehaviour
{
    [SerializeField] private InputActionAsset actions;
    [SerializeField] private Sprite[]          padSprites;      // 순서: Cross, Circle, Square, Triangle, L1, R1 …
    [SerializeField] private Sprite[]          keyboardSprites; // 순서: Space, Shift, Ctrl, Q, W, E, R …
    [SerializeField] private BindingIcon[]     bindings;

    private void OnEnable()
    {
        foreach (var b in bindings) RefreshIcon(b);
    }

    private void RefreshIcon(BindingIcon b)
    {
        var action = actions.FindAction(b.actionName);
        if (action == null) return;
        bool hasPad = Gamepad.all.Count > 0;
        // 활성 바인딩 경로를 읽어 적절한 스프라이트·텍스트 세팅
        int bindingIndex = action.GetBindingIndexForControl(
            hasPad ? (InputControl)Gamepad.current?.buttonSouth : Keyboard.current?.spaceKey);
        b.labelText.text = InputControlPath.ToHumanReadableString(
            action.bindings[bindingIndex].effectivePath,
            InputControlPath.HumanReadableStringOptions.OmitDevice);
    }
}
```

### 4. 간단한 대안 — 정적 이미지 버전

입력 리바인딩이 없다면 패드용·키보드용 스프라이트 두 장을 만들어 토글하는 것이 가장 단순하다:

```csharp
public class ControlsScreen : MonoBehaviour
{
    [SerializeField] private Sprite padGuide;
    [SerializeField] private Sprite keyboardGuide;
    [SerializeField] private Image  displayImage;

    private void OnEnable()
    {
        bool hasPad = Gamepad.all.Count > 0;
        displayImage.sprite = hasPad ? padGuide : keyboardGuide;
    }
}
```

Aseprite에서 고양이+작물 조작법 한 장을 그려서 임포트하는 것이 비용 대비 효과가 좋다.

### 5. 일시정지 중 오버레이

일시정지 메뉴에서 "조작법" 버튼 → `ControlsScreen` 패널 활성화. 게임은 여전히 멈춰 있고 `Time.timeScale = 0` 상태를 유지.

```csharp
// PauseMenuUI.cs
[SerializeField] private GameObject controlsPanel;

public void OnControlsButton()
{
    controlsPanel.SetActive(true);
    // 뒤로가기: Esc 또는 B버튼 → controlsPanel.SetActive(false)
}
```

### 6. HUD 힌트 (처음 플레이할 때만)

첫 런 1방에서 각 버튼 위에 작은 "힌트 풍선"을 띄우다가 한 번 쓰면 사라지는 방식:

```csharp
public class FirstRunHintOverlay : MonoBehaviour
{
    private void Start()
    {
        if (MetaProgress.Instance.Chapter == 1 &&
            !MetaProgress.Instance.GetFlag(StoryFlag.SawFirstRunHints))
        {
            ShowHints();
            MetaProgress.Instance.SetFlag(StoryFlag.SawFirstRunHints, true);
        }
    }
}
```

## OnionCat 적용 포인트

### 현재 상태
- 메인 메뉴에 "조작법" 항목 있음
- 일시정지 메뉴에도 "조작법" 항목 있음
- 콘텐츠는 아직 미확인 — 아마 정적 텍스트나 이미지

### 권장 구현 순서

1. **Aseprite로 조작법 그림 2장 제작** — 패드 모드용 / 키보드 모드용. 각각 고양이+작물 한 화면에 담음
2. `ControlsScreen` MonoBehaviour 추가 — `Gamepad.all.Count > 0`으로 이미지 전환
3. 패드 연결/해제 시 자동 갱신 — `InputSystem.onDeviceChange`
4. 나중에 입력 리바인딩 기능 추가하면 아이콘 자동 교체 로직 추가

### 비대칭 협동 특화 디자인

고양이-작물 조작이 화면을 세로로 반씩 나눈 것이 직관적이다:
- 왼쪽 절반: 🐱 고양이 조작 (패드 버튼 아이콘 / WASD 아이콘)
- 오른쪽 절반: 🧅 작물 조작 (마우스 + 숫자키 아이콘)
- 패드 모드에서 고양이 쪽만 아이콘이 바뀜 (작물은 항상 마우스)

### 주의할 점

- **패드 모드 / 키보드 모드 구분** — 고양이 조작이 모드에 따라 다름. 두 버전 모두 준비 필요
- **런 중 오버레이** — Time.timeScale = 0이므로 DOTween 등 unscaled 애니메이션 사용
- **긴 텍스트 금지** — 1920×1080 화면에서 한눈에 파악할 수 있도록 아이콘 위주로
- **처음 플레이하는 P2** — 작물 조작은 반드시 첫 런에서 힌트를 주거나 조작법 화면으로 유도

## 참고 링크
- Unity New Input System 바인딩 경로: https://docs.unity3d.com/Packages/com.unity.inputsystem@1.8/manual/HowDoI.html
- Hades 조작법 화면 디자인 참고: https://www.reddit.com/r/HadesTheGame/comments/controls_screen
- 게임에서 조작법 화면 UX 모범 사례: https://uxdesign.cc/controls-screen-game-ux
- 비대칭 협동 UI 가이드: `Design/References/Tech/Asymmetric_HUD_Layout_System.md`
