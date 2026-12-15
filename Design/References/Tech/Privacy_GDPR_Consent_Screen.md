# 개인정보 동의 화면 및 GDPR/개인정보보호법 대응

리서치 날짜: 2026-12-15

## 개요

Steam에서 게임을 출시하거나 플레이 데이터를 수집할 때, 유럽(GDPR), 한국(개인정보보호법), 미국 캘리포니아(CCPA) 등 여러 나라의 개인정보 규제를 준수해야 한다. **게임 완성 기능** 측면에서 이것은 "첫 실행 시 동의 화면"과 "설정 메뉴 내 개인정보 옵션"을 구현하는 것으로 귀결된다.

OnionCat 입장에서 중요한 이유:
- Unity Analytics, 크래시 리포트 등 Unity 내장 분석 도구를 쓰면 자동으로 데이터 수집이 발생
- Steam에서 한국 · EU 유저에게 판매하려면 개인정보 처리방침 URL이 필요
- PC방(한국 게임 카페) 환경에서는 개인 계정 없이 플레이하는 경우가 있어 별도 고려 필요

## Unity 구현 방법

### 1. 첫 실행 시 동의 플로우

```csharp
// PrivacyConsentManager.cs
public class PrivacyConsentManager : MonoBehaviour
{
    const string CONSENT_KEY = "privacy_consent_v1";

    public static bool HasConsented =>
        PlayerPrefs.GetInt(CONSENT_KEY, 0) == 1;

    public static bool HasDeclined =>
        PlayerPrefs.GetInt(CONSENT_KEY, 0) == 2;

    public static bool NeedsConsent =>
        !PlayerPrefs.HasKey(CONSENT_KEY);

    public static void SetConsent(bool accepted) {
        PlayerPrefs.SetInt(CONSENT_KEY, accepted ? 1 : 2);
        PlayerPrefs.Save();
        // Unity Analytics 활성/비활성
        ApplyConsent(accepted);
    }

    static void ApplyConsent(bool accepted) {
#if UNITY_ANALYTICS
        if (accepted)
            Analytics.enabled = true;
        else
            Analytics.enabled = false;
#endif
    }
}
```

### 2. 첫 실행 화면 흐름 (Bootstrap Scene)

```csharp
// BootstrapFlow.cs — App 최초 진입점
IEnumerator Start() {
    yield return ShowSplashLogo();     // 개발사 로고 1~2초

    if (PrivacyConsentManager.NeedsConsent) {
        yield return ShowPrivacyConsentScreen();
    }

    SceneManager.LoadScene("MainMenu");
}

IEnumerator ShowPrivacyConsentScreen() {
    consentPanel.SetActive(true);
    // 한글 UI: "게임 개선을 위해 익명의 플레이 데이터를 수집합니다.
    //           동의하지 않아도 모든 기능을 이용할 수 있습니다."
    // 버튼: [동의] [거부]
    yield return new WaitUntil(() => consentAnswered);
    consentPanel.SetActive(false);
}
```

### 3. 설정 메뉴에서 나중에 변경 가능

```csharp
// SettingsMenu.cs 에 추가
[SerializeField] Toggle analyticsToggle;

void Start() {
    analyticsToggle.isOn = PrivacyConsentManager.HasConsented;
    analyticsToggle.onValueChanged.AddListener(v => {
        PrivacyConsentManager.SetConsent(v);
    });
}
```

### 4. 개인정보 처리방침 URL 열기 (Steam 필수)

```csharp
// 동의 화면 하단 "개인정보 처리방침 보기" 버튼
public void OpenPrivacyPolicy() {
    Application.OpenURL("https://[개발사도메인]/privacy");
    // 도메인이 없다면 GitHub Pages나 itch.io 페이지도 OK
}
```

### 5. Unity Analytics 완전 비활성화 (수집 안 하는 경우)

```csharp
// UnityAnalytics를 아예 쓰지 않는 경우 — Project Settings에서도 비활성화
// Window → Package Manager → Unity Analytics → Remove
// 그러면 위 consent 코드의 #if UNITY_ANALYTICS 블록이 없어도 됨
```

### PlayerPrefs 대신 더 안전한 저장 방법

```csharp
// PlayerPrefs는 레지스트리(Windows)에 평문 저장 — 민감한 동의 여부라면 OK
// 더 안전하게: Application.persistentDataPath에 JSON으로 저장
// OnionCat의 MetaProgress와 함께 저장 (meta.json에 "analyticsConsent": true/false)
```

## GDPR / 한국 개인정보보호법 최소 요건

| 항목 | 내용 |
|---|---|
| 수집 목적 고지 | "게임 개선용 익명 통계" 등 목적을 명시 |
| 동의 전 수집 금지 | 동의 전 Analytics.enabled = false 상태여야 함 |
| 거부해도 게임 가능 | 동의 거부자에게 기능 제한 불가 |
| 처리방침 링크 | 쉽게 볼 수 있는 위치에 URL |
| 나중에 철회 가능 | 설정 메뉴에서 언제든 꺼야 함 |
| 아동 대상 | 13세 이하 대상 게임은 별도 규정 (COPPA) |

Steam 출시 시 Steam 개발자 대시보드에서 개인정보 처리방침 URL을 등록해야 한다. 없으면 출시 심사 반려 가능.

## 한국 PC방(게임 카페) 특수 고려사항

PC방 환경:
- 같은 PC에서 여러 사람이 로그인해 플레이
- Steam Family Sharing이나 별도 계정으로 플레이
- PlayerPrefs는 Windows 레지스트리에 저장되어 PC마다 공유됨 — 동의 여부가 PC 단위로 저장됨

대응 방법:
```csharp
// Steam UserId 기반으로 동의 저장 (Steam SDK 사용 시)
// 혹은 Meta.json에 Steam UserId를 키로 저장
// OnionCat처럼 로컬 1~2인 플레이라면 PC 단위 동의(PlayerPrefs)로 충분
```

## OnionCat 적용 포인트

### 최소 구현 (Steam 출시용)
1. 게임 첫 실행 시 1회 동의 화면 (위 코드 2번)
2. Unity Analytics 미사용이면 화면 불필요, 처리방침 URL만 Steam에 등록
3. 처리방침은 무료 Privacy Policy Generator (예: https://www.privacypolicygenerator.info/) 사용 가능

### OnionCat 현재 상황
- Unity Analytics를 쓰지 않고 `Local_Game_Telemetry_System`(로컬 JSON)만 쓴다면 → 개인 데이터 외부 전송 없음 → GDPR 의무 없음
- 단, Steam 스토어 페이지에 "개인정보 처리방침 없음" 표시가 뜨므로 최소한의 URL 등록 권장

### 구현 우선순위
게임 완성 직전에 처리해도 늦지 않다. 이보다 먼저 할 일이 많으므로, **출시 체크리스트 항목**으로 `TODO.md`에 추가해 두는 것으로 충분.

## 참고 링크
- Unity Analytics 개인정보 가이드: https://docs.unity.com/analytics/en/manual/DataPrivacy
- Steamworks 개인정보 처리방침 등록: https://partner.steamgames.com/doc/store/privacy_policy
- GDPR 게임 개발자 가이드 (Game Dev Alliance): https://gamedevalliance.fr/gdpr-and-game-dev
- 한국 개인정보보호위원회 — 게임 분야 가이드: https://www.pipc.go.kr
- 무료 개인정보처리방침 생성기: https://www.privacypolicygenerator.info
