# 디스플레이 모드 · 해상도 · 전체화면 시스템

리서치 날짜: 2026-12-05

## 개요

Unity 게임에서 **창 모드 / 테두리 없는 창(Borderless) / 전체화면(Fullscreen)** 전환과 해상도 선택을 올바르게 구현하는 방법. 설정 메뉴에서 가장 흔히 버그가 나는 항목이지만, Unity 내장 API로 처리하면 비교적 쉽게 구현 가능.

OnionCat과의 관계:
- 1920×1080 HUD 고정 픽셀 (PPU 96)이므로 해상도 변경 시 UI 스케일이 올바르게 맞아야 함
- 스팀 출시를 대비해 Steam Deck(기본 800p), 고해상도 모니터, 멀티모니터 환경을 모두 지원해야 함

---

## Unity에서 디스플레이 모드 종류

| 모드 | Unity `FullScreenMode` | 특성 |
|---|---|---|
| 전체화면 (Exclusive) | `FullScreenMode.ExclusiveFullScreen` | GPU가 화면 독점, 최고 성능, Alt+Tab이 느림 |
| 테두리 없는 창 | `FullScreenMode.FullScreenWindow` | 창이지만 해상도 같음, 빠른 Alt+Tab, **권장** |
| 최대화 창 | `FullScreenMode.MaximizedWindow` | macOS 용도, Windows에서는 FullScreenWindow와 같음 |
| 일반 창 | `FullScreenMode.Windowed` | 크기 조절 가능한 창 |

**실용 가이드**: 대부분의 PC 게임은 기본값으로 **테두리 없는 창(FullScreenWindow)** 을 쓴다. 플레이어 혼란이 가장 적고, 모니터 간 이동도 자연스러움.

---

## Unity 구현 방법

### 1. 기본 디스플레이 설정 변경

```csharp
using UnityEngine;
using System.Collections.Generic;
using System.Linq;

public class DisplaySettings {
    // 현재 해상도 목록 (중복 제거, 내림차순)
    public static List<Resolution> GetSupportedResolutions() {
        return Screen.resolutions
            .GroupBy(r => (r.width, r.height))  // 같은 해상도 중복 제거 (refresh rate 다른 것)
            .Select(g => g.OrderByDescending(r => r.refreshRateRatio.numerator).First())
            .OrderByDescending(r => r.width)
            .ThenByDescending(r => r.height)
            .ToList();
    }

    // 해상도 + 디스플레이 모드 한 번에 적용
    public static void Apply(int width, int height, FullScreenMode mode) {
        Screen.SetResolution(width, height, mode);
    }
    
    // 편의 메서드
    public static void SetBorderless() {
        Apply(Screen.currentResolution.width, Screen.currentResolution.height,
              FullScreenMode.FullScreenWindow);
    }
    
    public static void SetWindowed(int width, int height) {
        Apply(width, height, FullScreenMode.Windowed);
    }
}
```

### 2. 설정 저장/불러오기

```csharp
public class DisplaySettingsManager : MonoBehaviour {
    private const string KEY_WIDTH     = "display_width";
    private const string KEY_HEIGHT    = "display_height";
    private const string KEY_MODE      = "display_mode";
    
    // 게임 시작 시 저장된 설정 복원
    void Awake() {
        if (PlayerPrefs.HasKey(KEY_WIDTH)) {
            LoadAndApply();
        }
        // 없으면 Unity 기본값 (Player Settings에서 지정)
    }
    
    public void SaveAndApply(int width, int height, FullScreenMode mode) {
        PlayerPrefs.SetInt(KEY_WIDTH, width);
        PlayerPrefs.SetInt(KEY_HEIGHT, height);
        PlayerPrefs.SetInt(KEY_MODE, (int)mode);
        PlayerPrefs.Save();
        
        DisplaySettings.Apply(width, height, mode);
    }
    
    void LoadAndApply() {
        int w    = PlayerPrefs.GetInt(KEY_WIDTH, 1920);
        int h    = PlayerPrefs.GetInt(KEY_HEIGHT, 1080);
        var mode = (FullScreenMode)PlayerPrefs.GetInt(KEY_MODE,
                        (int)FullScreenMode.FullScreenWindow);
        
        DisplaySettings.Apply(w, h, mode);
    }
}
```

### 3. 설정 UI (Dropdown + Toggle)

```csharp
using UnityEngine;
using UnityEngine.UI;
using TMPro;
using System.Collections.Generic;
using System.Linq;

public class DisplaySettingsUI : MonoBehaviour {
    [SerializeField] private TMP_Dropdown _resolutionDropdown;
    [SerializeField] private TMP_Dropdown _modeDropdown;
    [SerializeField] private Button _applyButton;
    
    private List<Resolution> _resolutions;
    
    void Start() {
        _resolutions = DisplaySettings.GetSupportedResolutions();
        
        // 해상도 목록 생성
        var options = _resolutions.Select(r => $"{r.width} × {r.height}").ToList();
        _resolutionDropdown.ClearOptions();
        _resolutionDropdown.AddOptions(options);
        
        // 현재 해상도 선택
        int current = _resolutions.FindIndex(
            r => r.width == Screen.width && r.height == Screen.height);
        _resolutionDropdown.value = Mathf.Max(0, current);
        
        // 디스플레이 모드 (3가지만)
        _modeDropdown.ClearOptions();
        _modeDropdown.AddOptions(new List<string> {
            "전체화면",         // ExclusiveFullScreen
            "테두리 없는 창",   // FullScreenWindow — 기본 추천
            "창 모드"           // Windowed
        });
        
        // 현재 모드 선택
        _modeDropdown.value = Screen.fullScreenMode switch {
            FullScreenMode.ExclusiveFullScreen => 0,
            FullScreenMode.FullScreenWindow    => 1,
            _                                  => 2
        };
        
        _applyButton.onClick.AddListener(OnApplyClicked);
    }
    
    void OnApplyClicked() {
        var res  = _resolutions[_resolutionDropdown.value];
        var mode = _modeDropdown.value switch {
            0 => FullScreenMode.ExclusiveFullScreen,
            1 => FullScreenMode.FullScreenWindow,
            _ => FullScreenMode.Windowed
        };
        
        FindFirstObjectByType<DisplaySettingsManager>().SaveAndApply(res.width, res.height, mode);
    }
}
```

### 4. OnionCat 고정 HUD와의 호환

OnionCat의 HUD 캔버스는 1920×1080 고정 픽셀이므로, Canvas Scaler 설정이 중요:

```
Canvas Scaler 권장 설정 (CoreHUD):
  UI Scale Mode: Scale With Screen Size
  Reference Resolution: 1920 × 1080
  Screen Match Mode: Match Width or Height
  Match: 0 (Width 기준) ← 가로가 더 중요한 게임이면
```

```csharp
// 해상도 변경 후 Canvas Scaler가 자동으로 조정하지만,
// Pixel Perfect Camera와 충돌할 수 있으니 확인
void OnResolutionChanged(int width, int height) {
    // PPU 96 기준 Pixel Perfect Camera 업데이트
    var cam = Camera.main.GetComponent<PixelPerfectCamera>();
    // Unity의 Pixel Perfect Camera는 자동으로 처리하므로 별도 코드 불필요
    // 단, refResolutionX/Y가 올바르게 설정됐는지 확인 (1920×1080)
}
```

### 5. Steam Deck / 저해상도 대응

Steam Deck 기본 해상도는 1280×800. OnionCat의 1920×1080 기준 UI가 어떻게 보일지 확인 필요:

```csharp
// 첫 실행 시 자동 해상도 감지
public static (int width, int height) GetRecommendedResolution() {
    int sw = Screen.currentResolution.width;
    int sh = Screen.currentResolution.height;
    
    // 작은 화면(Steam Deck, 노트북)
    if (sw <= 1280 || sh <= 800) {
        return (1280, 720);
    }
    // HD
    if (sw <= 1920) {
        return (1920, 1080);
    }
    // 4K — 창 모드 기본 (전체화면 성능 부담)
    return (1920, 1080);
}
```

---

## OnionCat 적용 포인트

### 설정 메뉴에 추가할 항목

현재 `Settings_Menu.md`에 해상도/화면 설정이 있다면 연동. 없다면:

```
설정 메뉴 디스플레이 섹션:
  ├── 해상도 (Dropdown) — 지원 목록 자동 생성
  ├── 화면 모드 (Dropdown) — 전체화면 / 테두리없는창 / 창
  ├── [적용] 버튼 — 클릭 시 즉시 변경
  └── 취소 — 이전 설정 복원 (5초 카운트다운 후 자동 복원 옵션)
```

### 주의: "적용 후 되돌리기" UX

해상도를 잘못 선택해서 화면이 안 보이는 경우를 방지:
```csharp
// 적용 버튼 클릭 시 "5초 내에 확인 안 하면 되돌림"
IEnumerator ConfirmResolutionChange(int oldW, int oldH, FullScreenMode oldMode) {
    float timer = 5f;
    _confirmPanel.SetActive(true);  // "이 설정을 유지하시겠어요? (5초)"
    
    while (timer > 0 && !_confirmed) {
        timer -= Time.unscaledDeltaTime;
        _timerText.text = $"{Mathf.CeilToInt(timer)}초";
        yield return null;
    }
    
    if (!_confirmed) {
        // 자동으로 이전 설정으로 복원
        DisplaySettings.Apply(oldW, oldH, oldMode);
    }
    _confirmPanel.SetActive(false);
}
```

### 첫 실행 시 기본값

```
Player Settings (Unity):
  Default Screen Width: 1920
  Default Screen Height: 1080
  Fullscreen Mode: Fullscreen Window (Borderless)  ← 가장 범용적
  Resizable Window: ON (창 모드에서 크기 조절 허용)
```

---

## 흔한 버그와 해결

| 버그 | 원인 | 해결 |
|---|---|---|
| 해상도 목록에 같은 해상도 여러 개 | refreshRate가 다른 중복 | GroupBy로 중복 제거 |
| 창 모드에서 UI가 잘림 | Canvas Scaler 설정 오류 | Match Width or Height 확인 |
| Alt+Tab 후 화면 검정 | Exclusive FullScreen | FullScreenWindow로 변경 |
| Steam Deck에서 UI가 너무 작음 | 1920×1080 기준 UI | Canvas Scaler의 Reference 맞추기 |
| 멀티모니터에서 잘못된 모니터 사용 | Unity 기본은 주모니터 | `Screen.MoveMainWindowTo` (Unity 2022+) |
| 해상도 변경 후 플레이어 위치 이상 | 물리/카메라 계산 오류 | 해상도 변경 이벤트에서 카메라 재보정 |

---

## 참고 링크

- [Unity 공식 — Screen 클래스](https://docs.unity3d.com/ScriptReference/Screen.html)
- [Unity 공식 — Canvas Scaler](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/api/UnityEngine.UI.CanvasScaler.html)
- [Unity 공식 — Pixel Perfect Camera](https://docs.unity3d.com/Packages/com.unity.2d.pixel-perfect@5.0/manual/index.html)
- [FullScreenMode 열거형](https://docs.unity3d.com/ScriptReference/FullScreenMode.html)
- [Steam Deck 해상도 가이드](https://partner.steamgames.com/doc/steamdeck/recommendations)
- [게임 해상도 설정 UX 가이드](https://www.gamedeveloper.com/design/best-practices-for-resolution-selection-ui)
