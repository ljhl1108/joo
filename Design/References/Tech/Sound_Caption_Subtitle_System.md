# 효과음 자막(사운드 캡션) 시스템

리서치 날짜: 2026-12-29

## 개요
청각이 불편한 플레이어나 소리를 끄고 하는 플레이어를 위해 중요한 소리("[원거리 적 발사]", "[보스 포효]")를 화면에 글자로 보여 주는 접근성 기능. 이 게임은 공격 예고가 시각 중심이라 큰 작업이 아니고, 대사 자막(말풍선)은 이미 있으므로 효과음 쪽만 추가하면 된다. 출시 완성도 점검 항목에서 자주 빠지는 부분.

## Unity 구현 방법
1. `SfxId`마다 캡션 키를 가진 표를 만든다 (모든 소리가 아니라 위험·정보 소리만; 나머지는 비움).
2. `Sfx.Play(SfxId)` 안에서 한 줄 훅: 설정이 켜져 있고 캡션이 있으면 `CaptionUI.Show(key, worldPos)`.
3. 같은 캡션 연속 중복은 `Time.unscaledTime`으로 0.8초 쿨다운, 동시 표시 최대 3줄 (큐 + 오래된 것 제거).
4. 방향 표시: 소리 월드 좌표가 화면 밖이면 가장자리에 "◀ [원거리 적]" 처럼 화살표 (`Offscreen_Enemy_Indicator` 재사용).
5. 설정 메뉴에 켜기/끄기 + 글자 크기 2단계, 값은 PlayerPrefs.
6. 문자열은 로컬라이제이션 표에서 (한글 기본, Galmuri11).

## OnionCat 적용 포인트
- 설정 메뉴(음량·화면 흔들림)에 "소리 자막" 토글 한 줄 추가.
- 자막 대상 후보: 보스 예고음, 고양이 체력 낮음 경고, 합동 게이지 충전 완료, 문 열림, 원거리 적 발사.
- 위치는 HUD 가운데 아래 스킬 바 위로 피해서 화면 중앙 하단 위쪽.
- 게임 일시정지 중에는 숨김 (`GameManager.OnStateChanged` 구독).

## 참고 링크
- Game Accessibility Guidelines (자막): https://gameaccessibilityguidelines.com/provide-subtitles-for-all-important-speech-and-write-them-clearly/
- Unity PlayerPrefs: https://docs.unity3d.com/ScriptReference/PlayerPrefs.html
- Unity Time.unscaledTime: https://docs.unity3d.com/ScriptReference/Time-unscaledTime.html
