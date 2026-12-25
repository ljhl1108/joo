# 코요테 타임·입력 관용 시스템 (대쉬·구덩이·벽 모서리)

리서치 날짜: 2026-12-25

## 개요
"판정을 플레이어 편으로 살짝 기울이는" 기법 모음. 플랫포머의 코요테 타임(발판을 벗어난 뒤 짧게 점프 허용)이 어원이며, 탑다운에서는 ① 구덩이 가장자리 낙사 유예 ② 대쉬 직후 피격 무시 여유 ③ 모서리 보정(벽 코너에 걸릴 때 살짝 밀어줌) ④ 패리·방어 입력 선행 허용에 쓰인다. 이미 `Input_Buffer_Combo_System`(입력 선행 저장)이 있으므로 여기서는 "후행 유예"와 "위치 보정"에 집중한다. 기둥 "실수는 너그럽게"의 가장 싼 구현.

## Unity 구현 방법
1. **타이머 패턴**: `float graceUntil` 하나로 처리. 조건이 참인 동안 `graceUntil = Time.time + grace`, 판정 시 `Time.time <= graceUntil`이면 허용. (`Time.timeScale` 영향을 받으니 히트스톱 중엔 `unscaledTime` 쓰지 말고 게임 시간 그대로 두어 일관 유지)
2. **구덩이 낙사 유예**: 고양이 발 콜라이더가 구덩이 위일 때 즉시 낙사시키지 말고 중심점이 `0.08s` 이상 구덩이 안에 있을 때만 낙사. 대쉬 중이면 통과.
3. **모서리 보정(Corner Nudge)**: 이동 중 `Rigidbody2D.Cast`로 막혔을 때, 진행 방향 수직으로 ±0.15유닛 오프셋 캐스트가 통과 가능하면 그만큼 밀어줌.
```csharp
bool TryNudge(Vector2 dir, float maxNudge = 0.15f) {
    Vector2 side = new Vector2(-dir.y, dir.x);
    foreach (float s in new[]{ maxNudge, -maxNudge }) {
        if (rb.Cast(dir, filter, hits, 0.1f, true) == 0) return false; // 이미 자유
        rb.position += side * Mathf.Sign(s) * 0.05f; // 한 프레임에 조금씩
    }
    return true;
}
```
4. **피격 유예(Hurt Grace)**: 공격이 맞는 순간 대쉬 시작이 `0.06s` 이내였으면 회피 인정 → 공격 판정 시 `lastDashStart` 비교.
5. **디버그**: 유예 구간은 `OnDrawGizmos`로 색을 달리 그려 튜닝.

## OnionCat 적용 포인트
- 수치는 `HitFeelSettings.asset`에 `dashGrace`, `pitGrace`, `cornerNudge` 추가 → `06_FeelParameters.md` 한 줄씩.
- 고양이 충돌체가 몸/발 둘이므로 모서리 보정은 **발 콜라이더**만 대상.
- 날려보낸 적의 낙사에는 유예를 주지 않는다(적에겐 관대할 이유 없음) — `Pit` 스크립트에서 대상별 분기.
- 양파의 방패 패리도 "누른 직후 0.1s 후행 인정"을 넣으면 초보 협동 체감이 크게 개선됨. 정확 패리 보너스는 그대로 유지.
- 협동 합동기: 두 플레이어의 입력 시간차 허용(0.25s)을 같은 패턴으로 — 먼저 누른 쪽 표시 UI 추가.

## 참고 링크
- Celeste 이동 해설(코요테·모서리 보정): https://maddythorson.medium.com/celeste-and-towerfall-physics-d24bd2ae0fc5
- GDC "Math for Game Programmers: Building a Better Jump": https://www.youtube.com/watch?v=hG9SzQxaCm8
- Unity Rigidbody2D.Cast: https://docs.unity3d.com/ScriptReference/Rigidbody2D.Cast.html
- 코요테 타임 개요: https://en.wikipedia.org/wiki/Coyote_time
