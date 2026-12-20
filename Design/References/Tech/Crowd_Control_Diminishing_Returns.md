# 군중 제어 면역·감쇠 시스템 (CC Diminishing Returns)

리서치 날짜: 2026-12-20

## 개요
기절·둔화·넉백(`Launch`)을 연속으로 걸어 적을 "영원히 못 움직이게" 만드는 것을 막는 규칙. 두 사람이 번갈아 때리는 협동에서는 기절 연계가 쉬워서 필수에 가깝다. 보스·엘리트가 무너지지 않게 하면서 일반 적에게는 후한 보상을 유지한다.

## Unity 구현 방법
1. 적마다 상태이상 종류별 `ccStacks`(0~3)와 `lastCcTime`을 둔다.
2. 같은 종류를 걸 때 지속시간 배율: 1회 100% → 2회 50% → 3회 25% → 이후 면역 N초.
3. 마지막 CC 후 일정 시간(예: 4초)이 지나면 스택을 하나씩 감소 (`Time.time` 비교, Update 대신 새 CC를 걸 때 계산).
4. 보스·엘리트는 시작 배율을 낮춤 (데이터 열 `ccResist` 0~1).
5. 면역 중이면 머리 위에 작은 방패 아이콘/회색 "저항"을 띄워 "안 먹힌 이유"를 알려 줌 (피드백 없으면 버그로 보임).

```csharp
float ApplyCc(CcType t, float baseDur) {
    var s = ccState[t];
    if (Time.time - s.last > decayTime) s.stacks = Mathf.Max(0, s.stacks - 1);
    float mult = s.stacks switch { 0 => 1f, 1 => .5f, 2 => .25f, _ => 0f };
    s.stacks++; s.last = Time.time; ccState[t] = s;
    return baseDur * mult * (1f - ccResist);
}
```

## OnionCat 적용 포인트
- `EnemyBase.Status.cs`의 `ApplyStun / ApplySlow / Launch` 입구에서 `ApplyCc`로 지속시간을 보정.
- 협동 콤보 기절은 첫 번째 CC는 감쇠 없이(보상 느낌), 이후부터 감쇠.
- 날려보내기(`Launch`) 후 벽꽝 피해는 감쇠 대상이 아니라 CC 시간만 감쇠.
- 배율·감쇠 시간은 `HitFeelSettings` 또는 `EnemyBuilder` 표에 열로 추가 (`06_FeelParameters.md`에 한 줄).

## 참고 링크
- https://wowpedia.fandom.com/wiki/Diminishing_returns
- https://docs.unity3d.com/ScriptReference/Time-time.html
