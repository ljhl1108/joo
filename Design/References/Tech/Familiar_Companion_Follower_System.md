# 동료·패밀리어 따라다니기 시스템

리서치 날짜: 2026-12-31

## 개요
플레이어 뒤를 따라다니며 자동 공격·보조를 하는 소형 동료 (Binding of Isaac 패밀리어, Hades 동행 계열). OnionCat에서는 "장비 효과로 생기는 작은 씨앗 정령"처럼 쓸 수 있다. 핵심은 ① 부드럽게 따라가기 ② 벽에 끼지 않기 ③ 수가 늘어도 가볍기.

## Unity 구현 방법
- **꼬리 따라가기(트레일 방식)**: 플레이어 위치를 `Queue<Vector2>`에 일정 간격으로 기록하고, 동료 N번째는 N×k 프레임 전 위치로 이동. 줄 서서 따라오는 모양이 자연스럽고 경로 탐색이 필요 없다.
- **궤도 방식**: `angle += speed*dt; pos = owner + (cos,sin)*r`. 여러 마리면 `360/n`씩 나눠 배치.
- **부드러운 이동**: `Vector2.SmoothDamp(pos, target, ref vel, 0.15f)`.
- **벽 처리**: 동료는 Trigger 콜라이더(Wall 충돌 없음) 또는 따라가는 위치가 벽 안이면 `Physics2D.Raycast`로 마지막 안전점에 고정.
- **자동 공격**: `EnemyBase.Active` 목록에서 가장 가까운 적 탐색 (FindObjects 금지), 쿨다운은 `Cooldown_Timer_System`.
- **풀링**: `PoolManager.Spawn`, `OnEnable`에서 기록 큐 초기화.
- 방 전환 시 플레이어 근처로 즉시 이동(`WalkIn` 끝난 뒤).
```csharp
void LateUpdate(){
  history.Enqueue(owner.position);
  if(history.Count > delayFrames) target = history.Dequeue();
  transform.position = Vector2.SmoothDamp(transform.position, target, ref vel, 0.12f);
}
```

## OnionCat 적용 포인트
- 장비 효과 `GearEffect`(발동 → 행동 → 대상)에 행동 `SpawnFamiliar`를 추가. 장비를 벗거나 같은 효과 중복 시 수 조절.
- 공격자 표기: 동료가 준 피해는 `Attacker.Onion` (양파의 씨앗 정령) 또는 고양이(털뭉치) 중 소유 장비 쪽을 따름 → 협동 콤보 기준 유지.
- 고양이 충돌체가 둘(몸·발)이므로 따라갈 기준점은 **발 콜라이더** 위치.
- 그림 정렬: 서 있는 물체 구간(-100~99, `YSort`), `BlobShadow.Ensure` 적용.
- 적에게 표적이 되지 않게 하고(무적), 상한 3마리 정도로 시작.

## 참고 링크
- https://docs.unity3d.com/ScriptReference/Vector2.SmoothDamp.html
- https://docs.unity3d.com/ScriptReference/Physics2D.Raycast.html
- https://bindingofisaacrebirth.fandom.com/wiki/Familiars
