# First Launch Screen Flow (첫 실행 화면 흐름 설계)

리서치 날짜: 2026-12-03

## 개요

게임을 처음 실행했을 때 플레이어가 보게 되는 화면들의 순서와 설계.
단순히 메인 메뉴로 가는 것이 아니라, 플레이어 경험에 중요한 첫 인상을 만들고 필요한 설정을 받는 흐름.

인디 게임에서 자주 놓치는 부분이지만, Steam/itch.io에 출시할 때 반드시 갖춰야 하는 완성도 항목.

---

## 첫 실행 화면 순서 (권장)

```
[앱 시작]
  ↓
① 스플래시 화면 (로고 + 로딩)
  ↓
② 법적 고지 / 연령 확인 (선택사항)
  ↓
③ 언어 선택 (선택사항 — 자동 감지 가능하면 생략)
  ↓
④ 접근성 옵션 선택 (화면 흔들림, 색각이상 모드 등)
  ↓
⑤ 메인 메뉴
  ↓
⑥ [첫 게임 시작 시] 튜토리얼/FTUE
```

두 번째 실행부터는 ①→⑤로 직행 (이미 완료된 단계 건너뜀).

---

## Unity 구현 방법

### 1. "첫 실행 여부" 플래그 관리

```csharp
public static class FirstLaunchManager {
    const string KEY_FIRST_LAUNCH = "FirstLaunchDone";
    const string KEY_LANG_SET = "LanguageSet";
    const string KEY_ACCESSIBILITY_SET = "AccessibilitySet";
    
    public static bool IsFirstLaunch => !PlayerPrefs.HasKey(KEY_FIRST_LAUNCH);
    public static bool NeedsLanguageSelect => !PlayerPrefs.HasKey(KEY_LANG_SET);
    public static bool NeedsAccessibilitySelect => !PlayerPrefs.HasKey(KEY_ACCESSIBILITY_SET);
    
    public static void MarkFirstLaunchDone() {
        PlayerPrefs.SetInt(KEY_FIRST_LAUNCH, 1);
        PlayerPrefs.Save();
    }
}
```

### 2. 화면 흐름 오케스트레이션 (Coroutine 방식)

```csharp
public class LaunchFlowController : MonoBehaviour {
    
    async void Start() {
        // ① 스플래시 (항상)
        await ShowSplash();
        
        // ② 법적 고지 (첫 실행만)
        if (FirstLaunchManager.IsFirstLaunch) {
            await ShowLegalNotice();
        }
        
        // ③ 언어 선택 (설정 안 된 경우)
        if (FirstLaunchManager.NeedsLanguageSelect) {
            await ShowLanguageSelect();
            PlayerPrefs.SetInt("LanguageSet", 1);
        }
        
        // ④ 접근성 (첫 실행만)
        if (FirstLaunchManager.IsFirstLaunch) {
            await ShowAccessibilityOptions();
        }
        
        // 완료 처리
        FirstLaunchManager.MarkFirstLaunchDone();
        
        // ⑤ 메인 메뉴로
        SceneManager.LoadSceneAsync("MainMenu");
    }
    
    // 각 화면 표시 후 사용자 입력 대기 (Task/UniTask 활용)
    async Task ShowSplash() {
        splashScreen.SetActive(true);
        await Task.Delay(2000);  // 2초 또는 로딩 완료까지
        splashScreen.SetActive(false);
    }
    
    async Task ShowLegalNotice() {
        legalScreen.SetActive(true);
        await WaitForButtonPress(confirmButton);  // "확인" 버튼 클릭 대기
        legalScreen.SetActive(false);
    }
}
```

### 3. 접근성 첫 실행 선택 화면 설계

```csharp
public class AccessibilityFirstRunScreen : MonoBehaviour {
    // 화면 흔들림
    [SerializeField] Toggle screenShakeToggle;
    // 색각이상 모드
    [SerializeField] Dropdown colorblindDropdown;  // 없음/적록색맹/청황색맹
    // 텍스트 크기
    [SerializeField] Slider textSizeSlider;  // 100%/125%/150%
    
    void Start() {
        // 기본값: 흔들림 ON, 색각이상 OFF, 텍스트 100%
        screenShakeToggle.isOn = true;
        colorblindDropdown.value = 0;
        textSizeSlider.value = 1.0f;
        
        // "나중에 설정에서 변경 가능" 안내 문구 표시
        infoText.text = "이 설정은 나중에 설정 메뉴에서 언제든 바꿀 수 있습니다.";
    }
    
    public void OnConfirm() {
        // 설정 저장 → AccessibilitySettings로 전달
        AccessibilitySettings.ScreenShake = screenShakeToggle.isOn;
        AccessibilitySettings.ColorblindMode = colorblindDropdown.value;
        AccessibilitySettings.TextScale = textSizeSlider.value;
        AccessibilitySettings.Save();
        
        PlayerPrefs.SetInt("AccessibilitySet", 1);
        PlayerPrefs.Save();
        
        OnScreenCompleted?.Invoke();
    }
}
```

### 4. 비동기 버튼 대기 헬퍼

```csharp
// UniTask 없을 때 사용하는 간단한 패턴
IEnumerator WaitForButtonPressCoroutine(Button button, System.Action onPress) {
    bool pressed = false;
    button.onClick.AddListener(() => pressed = true);
    yield return new WaitUntil(() => pressed);
    button.onClick.RemoveAllListeners();
    onPress?.Invoke();
}
```

### 5. PlayerPrefs vs 세이브 파일

| 저장 방법 | 용도 | 주의 |
|---------|------|------|
| `PlayerPrefs` | 화면 흐름 플래그, 언어 설정 | 쉽게 삭제됨 (레지스트리 등) |
| JSON 세이브 파일 | 게임 진행 데이터 | 더 안전, 마이그레이션 가능 |

권장: 첫 실행 플래그는 `PlayerPrefs`로 충분. 접근성 설정은 `SettingsData`에 포함해 JSON으로 관리.

---

## 각 화면 설계 가이드

### 스플래시 화면 (Splash Screen)
- **목적**: 로딩 중 로고 표시 + 첫인상
- **시간**: 최소 1초, 최대 3초 (로딩이 길면 진행 바 표시)
- **내용**: 개발사 로고 → 엔진 로고 → 게임 로고 순
- OnionCat: "Milkbar Games" (또는 개인 스튜디오명) 로고 → OnionCat 타이틀

### 법적 고지 화면 (Legal Notice)
- **필수 여부**: 한국 출시 시 GRAC 등급 고지 필요 (12세, 15세, 청불)
- **내용**: 게임 등급, 개인정보 처리방침 링크, 저작권 고지
- **UI 패턴**: 스크롤 가능한 텍스트 + 하단 "확인" 버튼
- 주의: "확인" 버튼이 너무 쉽게 누르면 법적 효력 없음 → "동의합니다" 체크박스 추가 권장

### 언어 선택 화면 (Language Select)
- **자동 감지**: `Application.systemLanguage`로 자동 선택 가능
  ```csharp
  if (Application.systemLanguage == SystemLanguage.Korean)
      SetLanguage("ko");
  ```
- **화면 표시 조건**: 자동 감지 실패 시, 또는 언어가 2개 이상일 때
- OnionCat: 현재 한글만 지원 → 언어 선택 화면 불필요. 나중에 영어 추가 시 구현.

### 접근성 옵션 화면 (Accessibility Quick Setup)
- **목적**: 플레이 전 필요한 접근성 설정을 한 번에
- **중요**: 너무 많은 옵션 → 압박감. 최대 3~4개만
- **추천 항목**:
  - 화면 흔들림 (기본: 켜짐) — 멀미 방지
  - 텍스트 크기 (기본: 보통) — 고령자/시력 약한 플레이어
  - 색각이상 모드 (기본: 없음)
  - (OnionCat) 비대칭 협동 모드 안내 — 고양이/양파 역할 설명 한 화면

---

## 흔히 놓치는 것들

### 1. 세이브 삭제 후 다시 첫 실행 흐름
- 플레이어가 세이브 초기화(Save Reset)하면 첫 실행 플래그도 같이 초기화할지 결정
- 보통: 게임 진행만 초기화, 언어/접근성 설정은 유지 권장

### 2. 패키지 업데이트 후 새 설정 추가
- v1.0에서 없던 접근성 옵션이 v1.1에 추가되면 기존 플레이어는 선택 화면을 못 봄
- 해결책: 버전별 플래그 관리
  ```csharp
  const int CURRENT_SETTINGS_VERSION = 2;
  if (PlayerPrefs.GetInt("SettingsVersion", 0) < CURRENT_SETTINGS_VERSION) {
      ShowNewSettings();
      PlayerPrefs.SetInt("SettingsVersion", CURRENT_SETTINGS_VERSION);
  }
  ```

### 3. 스킵 가능성
- 플레이어가 이미 설정한 경우 "다시 보지 않기" 옵션 필수
- 개발 중에는 첫 실행 초기화 치트키 유용: `PlayerPrefs.DeleteAll()`

### 4. 화면 전환 연출
- 각 화면 전환에 페이드 효과 필수 → `Fade_Transition_System.md` 참고
- 갑작스러운 화면 전환은 첫인상을 해침

---

## OnionCat 적용 포인트

### 필요한 첫 실행 화면 목록

| 화면 | 필요 여부 | 이유 |
|------|---------|------|
| 스플래시 로딩 | ✅ 필수 | 에셋 로딩 커버 + 브랜딩 |
| GRAC 등급 고지 | ✅ 필수 | 한국 출시 법적 요건 |
| 언어 선택 | ⏳ 나중에 | 한글만 지원하는 동안 불필요 |
| 접근성 퀵셋업 | ✅ 권장 | 화면 흔들림이 있어서 |
| 조작 안내 | ✅ 권장 | 비대칭 협동이 직관적이지 않음 |
| 메인 메뉴 | ✅ 필수 | - |

### 구현 우선순위
1. **스플래시 + 메인 메뉴** (MVP — 이미 존재 가능)
2. **GRAC 고지** (출시 필수)
3. **접근성 퀵셋업** (화면 흔들림 옵션)
4. 언어 선택 (영어 추가 시)

### OnionCat 고유: 비대칭 협동 안내 화면
첫 실행 시 "이 게임은 고양이+양파 2명이 함께 하는 게임입니다" 한 화면 표시 권장.
- 패드 연결 화면 (고양이 패드 + 양파 키마) 시각적으로 보여주기
- "혼자 해도 되나요?" 질문에 대한 답변 (1인도 가능하지만 2인 최적화)
- `Hybrid_SplitInput_Onboarding_Screen.md`와 연결

---

## 참고 링크

- Unity Application.systemLanguage: https://docs.unity3d.com/ScriptReference/Application-systemLanguage.html
- GRAC 게임물 등급 분류: https://www.grac.or.kr
- Steam 첫 실행 UX 가이드 (Steam Partner): https://partner.steamgames.com/doc/store/applications
- 접근성 옵션 모범 사례 (Game Accessibility Guidelines): https://gameaccessibilityguidelines.com
- 인디 게임 첫 실행 UX 비교 (Gamasutra): https://www.gamedeveloper.com/design/first-time-user-experience-in-indie-games
