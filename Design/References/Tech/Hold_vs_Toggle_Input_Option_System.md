# 누르고 있기 vs 토글 입력 옵션

리서치 날짜: 2027-01-02

## 개요
방패(양파 우클릭)·충전 공격처럼 버튼을 계속 눌러야 하는 동작을 "토글"로도 고르게 하는 접근성 옵션. 손이 아픈 플레이어·한 손 플레이를 돕고, 협동에서 상대가 대신 조작하는 상황에도 유용.

## Unity 구현 방법
1. 설정 데이터 `InputOptions { bool shieldToggle; bool chargeToggle; }` → 설정 메뉴 저장 파일(JSON)에 포함.
2. 입력 래퍼 `HeldAction`: `InputAction`의 `started/canceled` 콜백을 구독 (`OnEnable/OnDisable`에서 해제).
   - Hold 모드: `IsHeld = started ~ canceled`.
   - Toggle 모드: `started`마다 `IsHeld = !IsHeld`, `canceled`는 무시.
3. 토글 상태는 게임 상태가 바뀌면(일시정지·방 전환·피격 스턴) 안전하게 풀기: `GameManager.OnStateChanged`에서 리셋.
4. 토글 중임을 HUD에 작은 표시로 (방패 아이콘 강조).

```csharp
public class HeldAction {
  public bool IsHeld { get; private set; }
  public bool Toggle;
  public void Bind(InputAction a){ a.started += _=> IsHeld = Toggle ? !IsHeld : true;
    a.canceled += _=> { if(!Toggle) IsHeld = false; }; }
  public void Reset()=> IsHeld = false;
}
```

## OnionCat 적용 포인트
- 대상: 양파 방패·패링, 고양이 특수 공격 충전(Ctrl/Y), 합동기 동시 누르기.
- 패드 모드/키보드 모드 양쪽 바인딩에 동일 래퍼 사용 (`CoopInputLayout` 전환 시 `Reset`).
- 기본은 Hold, 옵션에서 Toggle. 리바인딩 UI와 같은 설정 화면에 배치.

## 참고 링크
- https://docs.unity3d.com/Packages/com.unity.inputsystem@1.8/manual/Interactions.html
- https://gameaccessibilityguidelines.com/ (Avoid / allow toggling holding buttons 항목)
