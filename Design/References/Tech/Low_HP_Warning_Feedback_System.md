# 낮은 체력 경고 피드백 시스템

리서치 날짜: 2026-12-21

## 개요
체력이 낮을 때 화면 가장자리 붉은 맥박, 심장 소리, HUD 깜빡임으로 위험을 알린다. OnionCat은 두 사람이 **HP 하나**를 공유하므로, 양파 쪽 플레이어(화면 아래 HUD를 덜 봄)도 즉시 위험을 느껴야 한다. 짜증나지 않게 "임계값 + 히스테리시스 + 강도 상한"이 핵심.

## Unity 구현 방법
- 체력 비율 `ratio = hp / maxHp`를 한 곳(`PlayerHealth` 이벤트)에서 구독.
- 상태 2단계: `Warn`(ratio<0.35) / `Critical`(ratio<0.15). 진입 임계값과 해제 임계값을 다르게(예: 진입 0.35, 해제 0.42) 두어 경계에서 깜빡이지 않게.
- URP 볼륨 `Vignette` 강도·색을 코드로 조절: 
```csharp
float pulse = 0.5f + 0.5f * Mathf.Sin(Time.unscaledTime * speed);
vignette.intensity.value = Mathf.Lerp(0f, maxIntensity, strength) * (0.6f + 0.4f * pulse);
```
- 소리: 낮은 심장 박동 루프를 `Sfx`로, Critical에서만 볼륨 ↑. 일정 시간(예: 20초) 뒤 자동 감쇠로 피로 방지.
- 접근성: 설정에 "경고 효과 강도 0~100%"와 깜빡임 끄기 (광과민성). 이미 있는 화면 흔들림 슬라이더 옆에 추가.
- 일시정지·보상 선택 중에는 숨김 (`GameManager.OnStateChanged` 구독).

## OnionCat 적용 포인트
- `AtmosphereSettings.asset`의 후처리 가장자리 어둡게 값을 재사용 → 새 볼륨을 만들지 말고 Vignette 색만 붉게 보간.
- 샘물(+40 HP)·휴식 정원 회복 시 부드럽게 페이드아웃.
- "누가 위험을 만들었나" 표시는 쓰지 말 것 — 커플 협동 분위기를 해침. 대신 회복 소리·양파의 응원 대사(말풍선) 한 줄.
- 수치는 `HitFeelSettings` 옆에 두고 `06_FeelParameters.md`에도 등록.

## 참고 링크
- URP Volume 오버라이드 스크립팅: https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@latest
- Vignette 문서: https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@latest/manual/post-processing-vignette.html
- Game Accessibility Guidelines (깜빡임·강도 옵션): https://gameaccessibilityguidelines.com/
