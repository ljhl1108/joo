# Steam Input 게임패드 지원

리서치 날짜: 2026-12-23

## 개요
Steam에서는 Steam Input이 모든 패드를 XInput 계열처럼 보이게 하거나 사용자 배치를 덮어쓴다. New Input System만으로도 대부분 동작하지만, PS/Switch 패드·Steam Deck에서 입력이 이중으로 오거나 버튼 아이콘이 틀리는 문제가 생길 수 있다. OnionCat은 고양이가 패드, 양파가 마우스라 "패드 하나만 연결" 케이스가 핵심이다.

## Unity 구현 방법
1. 기본은 **Steam Input 사용 + New Input System 그대로**. 스팀 라이브러리 → 컨트롤러 설정에서 "게임 기본 배치"를 올리면 충분.
2. Steamworks 대시보드 → 'Steam Input' 항목에서 지원 패드 종류 선언(Xbox/PS/Switch Pro/Steam Deck).
3. 이중 입력 방지: `InputSystem`이 같은 패드를 XInput과 HID로 두 번 잡는 경우 `Gamepad.all`을 `deviceId` 기준 중복 제거.
4. 아이콘: `Gamepad.current` 타입(`DualShockGamepad`, `XInputController`)으로 글리프 세트 선택 (`Controller_Prompt_Icon_System.md` 참고).
5. 배치 파일(.vdf)은 선택 사항 — 초보 단계에선 만들지 않고 Steam Deck "검증" 목표 때 추가.
6. 테스트: Steam 실행 상태 / 미실행 상태 둘 다, Xbox·PS 패드 각각, Deck에서 확인.

## OnionCat 적용 포인트
- `CoopInputLayout`이 패드 연결 여부로 배치를 자동 전환 → Steam Input이 가상 패드를 추가해도 "패드 모드"가 잘못 켜지지 않게, 연결 판정에 중복 제거 적용.
- 키보드/마우스 전용 플레이(양파)는 Steam Input의 "마우스" 가상화에 영향 안 받게 컨트롤 스킴 `Onion` 유지.
- Steam Deck: 내장 패드 = 고양이, 터치/트랙패드 = 양파로 쓰는 옵션을 후속 과제로.

## 참고 링크
- https://partner.steamgames.com/doc/features/steam_controller
- https://docs.unity3d.com/Packages/com.unity.inputsystem@1.8/manual/Gamepad.html
- https://partner.steamgames.com/doc/features/steam_controller/getting_started_for_devs
