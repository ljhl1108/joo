# 원거리 적 거리 유지(카이팅·후퇴) AI

리서치 날짜: 2026-12-24

## 개요
원거리 적이 고양이에게 달라붙어 쏘기만 하면 "읽기 쉬운 도전"이 깨진다. 적정 거리 밴드(너무 가까우면 물러나고, 너무 멀면 다가오고, 사이에선 옆걸음)를 두면 사격이 예측 가능하고 고양이의 근접 추격과 양파의 조준이 모두 의미를 가진다. 단, 벽에 몰려 도망 못 하는 적이 얼어붙는 문제를 반드시 처리해야 한다.

## Unity 구현 방법
1. **거리 밴드 3구간**: `d < retreatDist` → 반대 방향 이동, `retreatDist ≤ d ≤ approachDist` → 원 궤도 이동(strafe) 또는 정지·사격, `d > approachDist` → 접근.
2. **히스테리시스**: 경계에서 떨림 방지를 위해 구간 진입/이탈 거리를 다르게(예: 후퇴 시작 3.0, 후퇴 종료 4.0).
3. **벽 대응**: 후퇴 방향으로 `Physics2D.CircleCast`(Wall 레이어)를 쏴 막혔으면 좌/우 90° 방향 후보를 시험해 가장 열린 쪽 선택. 모두 막히면 "궁지" 상태 → 근접 반격(짧은 돌진)이나 사격 쿨 단축.
4. **후퇴 지속 제한**: 후퇴는 최대 N초, 이후 쿨다운. 끝없이 도망만 치는 적 방지.
5. **조향 합성**: 후퇴 벡터 + 벽 회피 벡터 + 같은 편 분리 벡터를 가중합 후 정규화 (`AI_Steering_Behaviors.md`).
6. **텔레그래프 유지**: 후퇴 직후 사격은 짧은 사전동작(노랑/빨강 예고)을 반드시 거친다.
7. **이동 처리**: `Rigidbody2D.MovePosition`을 FixedUpdate에서. 판정은 `EnemyBase.Active` 목록으로 이웃 조회(FindObjects 금지).

```csharp
Vector2 Decide(Vector2 toTarget) {
    float d = toTarget.magnitude;
    Vector2 dir = toTarget / Mathf.Max(d, 0.001f);
    if (retreating ? d < retreatExit : d < retreatEnter) { retreating = true; return -dir; }
    retreating = false;
    if (d > approachDist) return dir;
    return Vector2.Perpendicular(dir) * strafeSign; // 사이 구간: 옆걸음
}
```

## OnionCat 적용 포인트
- `ModularEnemy`의 "움직임" 조각에 `Kite` 한 종류 추가 (조합형 표에 한 줄). 공격 조각(원거리)과 독립 조합.
- 거리 수치는 `EnemyBuilder` 표 열로 두고 세트·테마별 변주(거리가 더 먼 "저격형", 가까운 "견제형").
- 고양이 쪽 보완: 대쉬(충전식)·특수 공격으로 거리를 좁히는 보상. 후퇴하는 적을 **벽꽝·구덩이로 몰아넣는** 플레이가 가능 (후퇴 시 벽에 몰림 → 날려보내기 보너스).
- 양파 조준 연습: 후퇴 직선 이동은 예측 샷이 쉬워 초보 친화.
- 방패병·분열 등 기존 적과 섞일 때 같은 편 분리 벡터로 겹침 방지.

## 참고 링크
- https://docs.unity3d.com/ScriptReference/Physics2D.CircleCast.html
- https://docs.unity3d.com/ScriptReference/Rigidbody2D.MovePosition.html
- https://www.red3d.com/cwr/steer/ (Craig Reynolds, Steering Behaviors)
- https://gamedevelopment.tutsplus.com/understanding-steering-behaviors-seek--gamedev-849
