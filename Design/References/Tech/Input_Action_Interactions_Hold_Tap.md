# Input Action Interactions (Hold / Tap / MultiTap)

리서치 날짜: 2027-01-01

## 개요
New Input System의 **Interaction**은 같은 버튼으로 "탭=할퀴기, 길게=충전" 같은 구분을 코드 없이 InputAction에 붙이는 기능이다. 직접 타이머를 재면 패드/키보드마다 어긋나고, 일시정지 중 누적 버그가 생긴다. OnionCat의 특수 공격(Ctrl/Y)이나 양파 합동기(Space, 휠 클릭)의 "동시에 누르기" 판정에 쓸 수 있다.

## Unity 구현 방법
1. Input Actions 에셋에서 액션 → Interactions `+` → **Hold**(Hold Time, Press Point), **Tap**(Max Tap Duration), **MultiTap**(Tap Count/Delay), **SlowTap**.
2. 코드에서 콜백 3단계 사용:
```csharp
action.started   += ctx => { if (ctx.interaction is HoldInteraction) BeginCharge(); };
action.performed += ctx => { if (ctx.interaction is HoldInteraction) FullCharge();
                             else if (ctx.interaction is TapInteraction) QuickAttack(); };
action.canceled  += ctx => { CancelOrReleaseCharge(); };
```
3. 한 액션에 Tap과 Hold를 같이 붙일 때 순서 주의: 목록 위쪽이 먼저 평가됨. Tap → Hold 순으로 두고, Hold가 `started`에서 충전 게이지를 시작.
4. 충전 진행률은 `ctx.duration`이 아니라 `action.GetTimeoutCompletionPercentage()`로 읽으면 Hold 타임 대비 0~1을 줌 (게이지 UI에 바로 사용).
5. 리바인딩해도 Interaction은 액션에 붙어 있어 유지됨. 단 Composite(WASD) 바인딩에는 Hold를 직접 쓰지 말 것.
6. 일시정지: `GameManager.IsGameplayActive`가 false이면 콜백 초입에서 return하고, 재개 시 `action.Reset()`으로 눌림 상태 초기화.

## OnionCat 적용 포인트
- **합동기 동시 입력**: 양쪽이 각자 Hold(0.3초)로 준비 → 둘 다 `started` 상태일 때 발동. 한쪽만 누르면 게이지가 "기다리는 중" 표시 (코드: 두 bool과 공통 타임아웃 0.5초).
- **고양이 특수 공격**: 탭=기본 야성 공격, 길게=충전(야성 게이지 소모 증가) — `CatSpecial`에 Hold 분기 추가. 기존 `Player_Charge_Attack_HoldRelease_System.md`와 같이 보기.
- 양파 키보드 키는 독립 InputAction(`OnionInputKeys`)이라 Interaction을 붙여도 페어링에 영향 없음.
- 플레이 도중 코드에서 `InputAction.Enable/Disable` 대신 액션 맵 전환(`CoopInputLayout`)만 사용해 Interaction 상태가 꼬이지 않게.

## 참고 링크
- https://docs.unity3d.com/Packages/com.unity.inputsystem@1.11/manual/Interactions.html
- https://docs.unity3d.com/Packages/com.unity.inputsystem@1.11/manual/Actions.html
