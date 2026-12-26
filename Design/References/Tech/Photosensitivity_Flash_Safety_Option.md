# 광과민성 안전 옵션 (번쩍임·화면 흔들림 완화)

리서치 날짜: 2026-12-26

## 개요
타격 플래시, 화면 번쩍임, 빠른 점멸은 광과민성 발작을 유발할 수 있다. 일반 기준: **1초에 3회를 넘는 번쩍임(큰 면적, 밝기 변화 큼) 금지** (WCAG 2.3.1). 설정 메뉴에 "번쩍임 줄이기" 토글 하나로 `HitFeelSettings`의 플래시·흔들림·비네트 강도를 일괄 낮춘다. 카메라 멀미 옵션(`Motion_Sickness_Camera_Accessibility.md`)과 한 묶음의 "접근성" 탭으로 두면 좋다. 합동기·보스 연출·화면 가장자리 어둡게(분위기 후처리)가 위험 후보.

## Unity 구현 방법
1. `AccessibilitySettings` (JSON 저장): `reduceFlash(bool)`, `flashScale(0~1)`, `shakeScale(0~1)`.
2. 모든 풀스크린 플래시·히트 플래시는 한 곳(`FlashService.Request(color, intensity, duration)`)을 거치게 한다.
3. 서비스에서 ① `reduceFlash`면 intensity×0.3, 흰색→낮은 채도 ② 최근 1초 요청 횟수를 세어 3회 초과 시 무시(레이트 리미터):
```csharp
if (Time.unscaledTime - windowStart > 1f){ windowStart = Time.unscaledTime; count = 0; }
if (++count > 3) return;
```
4. 화면 흔들림은 `shakeScale`을 곱해서 적용. 히트스톱은 유지(점멸 아님).
5. 빠른 점멸 스프라이트(무적 깜빡임)는 `reduceFlash` 시 투명도 고정 감소 + 윤곽선 표시로 대체.
6. 첫 실행 화면에 "번쩍임이 있습니다" 안내 한 줄과 토글.

## OnionCat 적용 포인트
- `HitFeelSettings.asset`의 플래시·흔들림 값은 **원본을 바꾸지 말고** 사용 시 `AccessibilitySettings` 배율을 곱함 (플레이 중 조절 가능한 구조 유지).
- 합동기 풀스크린 연출, 보스 페이즈 전환 플래시, 번개/불 장판이 우선 점검 대상.
- 두 명이 한 화면을 공유하므로 한 사람만 민감해도 켤 수 있게 **프로필이 아닌 전역 설정**으로.
- 수치는 `06_FeelParameters.md`에 한 줄 추가 필요(채택 시).

## 참고 링크
- WCAG 2.3.1 Three Flashes: https://www.w3.org/WAI/WCAG21/Understanding/three-flashes-or-below-threshold.html
- Game Accessibility Guidelines: https://gameaccessibilityguidelines.com
- Unity Cinemachine Impulse: https://docs.unity3d.com/Packages/com.unity.cinemachine@3.0/manual/CinemachineImpulse.html
