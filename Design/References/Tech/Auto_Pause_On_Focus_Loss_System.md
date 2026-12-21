# 포커스 잃으면 자동 일시정지

리서치 날짜: 2026-12-21

## 개요
Alt+Tab, 패드 연결 끊김, 창 최소화 시 게임이 계속 돌면 플레이어가 죽는다. 출시 전 필수 완성 기능. 2인 협동은 한 명이 창을 벗어나도 둘 다 불리해지므로 더 중요.

## Unity 구현 방법
1. `OnApplicationFocus(bool hasFocus)` / `OnApplicationPause`에서 `!hasFocus`면 일시정지 요청.
2. 일시정지는 반드시 `GameManager.Instance.ChangeState(Paused)`로만 (`Time.timeScale` 직접 변경 금지 — 프로젝트 규칙).
3. 이미 일시정지/보상/지도 상태면 건드리지 않기 (이전 상태 복귀가 깨짐). 플래그 `pausedByFocus`를 두고, 돌아와도 **자동 재개하지 말고** 일시정지 화면을 보여 줌(카운트다운 3초 선택).
4. `Application.runInBackground`: 출시 빌드는 false(기본)로 두되 포커스 콜백은 이 값과 무관하게 호출되는지 에디터·빌드에서 각각 확인. 개발 중 에디터 테스트는 true로 켜져 있음(CLAUDE.md) → 에디터에서는 자동 정지를 끄는 `#if UNITY_EDITOR` 가드.
5. 패드 분리: `InputSystem.onDeviceChange`의 `Removed`에서도 같은 경로로 정지 (Controller_Hotplug_Reconnect_Screen 문서 참고).
6. 오디오: 정지 시 `AudioListener.pause` 대신 BGM만 감쇠(`Music`)로 조용히.

## OnionCat 적용 포인트
- `GameManager`에 `RequestPause(reason)` 한 줄 래퍼를 두고 Esc·포커스·패드 분리가 같이 사용.
- 풀스크린 전환/해상도 변경 직후 포커스 깜빡임이 오는 경우가 있어 0.3초 무시 시간 필요.
- 마우스 커서 잠금(양파 조준)은 복귀 시 다시 잠그기 — `Cursor_Lock_Visibility_System.md` 참고.

## 참고 링크
- MonoBehaviour.OnApplicationFocus: https://docs.unity3d.com/ScriptReference/MonoBehaviour.OnApplicationFocus.html
- Application.runInBackground: https://docs.unity3d.com/ScriptReference/Application-runInBackground.html
- InputSystem.onDeviceChange: https://docs.unity3d.com/Packages/com.unity.inputsystem@latest
