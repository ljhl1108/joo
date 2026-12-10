# Multi-Frame Hit Window System

리서치 날짜: 2026-12-10

## 개요

근접 공격 한 번에는 여러 프레임 동안 활성 판정이 있다 (Shovel Knight은 3~5프레임, Dead Cells는 4~8프레임). 이 "활성 프레임 구간" 동안 같은 적이 여러 번 피해를 받거나, 반대로 활성 구간이 너무 짧아 판정이 어긋나면 "분명히 맞았는데 안 맞음" 불만이 생긴다.

OnionCat에서 이 문제가 발생하는 상황:
- 고양이 할퀴기가 활성 프레임 중 같은 적에게 2회 피해를 주는 버그
- 협동 콤보: "고양이 → 작물 → 고양이" 순서 판정이 같은 프레임에 겹칠 때 카운팅 오류
- 넓은 적(보스)에게 근접 공격이 "닿는 거리인데 판정이 없음"

---

## Unity 구현 방법

### 1. 공격 단계 열거

```csharp
public enum AttackPhase { Startup, Active, Recovery }
```

- **Startup**: 공격 모션 시작 ~ 판정 나오기 전 (이 프레임에 취소 불가)
- **Active**: 히트박스가 켜진 구간 (보통 2~6프레임)
- **Recovery**: 판정 끔 ~ 다음 행동 가능 (이 프레임 중 맞으면 큰 경직)

### 2. 한 번만 맞히기 — 피격 추적 Set

```csharp
public class SlashAttack : MonoBehaviour
{
    private HashSet<Collider2D> hitThisSwing = new();

    void OnTriggerStay2D(Collider2D other)
    {
        if (!hitThisSwing.Add(other)) return;   // 이미 맞힌 적은 무시
        if (other.TryGetComponent<EnemyBase>(out var enemy))
            enemy.TakeDamage(damage, Attacker.Cat);
    }

    public void OnAttackEnd() => hitThisSwing.Clear();
}
```

- `HashSet.Add`는 중복이면 false 반환 → 단 한 줄로 "한 번만" 보장
- `OnAttackEnd()`는 애니메이션 이벤트나 AttackPhase → Recovery 전환 시 호출

### 3. 활성 구간 조절 — 애니메이션 이벤트 방식

```csharp
// Animator에서 이벤트 설정 (Active 프레임 시작/끝에 각각 연결)
public void OnHitboxStart() => hitCollider.enabled = true;
public void OnHitboxEnd()
{
    hitCollider.enabled = false;
    hitThisSwing.Clear();
}
```

장점: Unity Animator에서 프레임 단위로 조절 가능, 코드 변경 없이 기획자가 조정.

### 4. 협동 콤보를 위한 프레임 버퍼

협동 콤보는 "고양이 마지막 타격 후 N프레임 내에 작물이 타격하면 연결"로 판정한다.
"같은 프레임에 동시 타격"도 콤보로 인정해야 한다.

```csharp
public class CombatCoordinator : MonoBehaviour
{
    // 마지막 타격자와 그 타격 프레임
    private Attacker lastHitBy = Attacker.None;
    private int lastHitFrame = -99;
    private const int COMBO_WINDOW_FRAMES = 10;

    public void RegisterHit(Attacker attacker)
    {
        int frame = Time.frameCount;
        bool comboValid = (attacker != lastHitBy)
                       && (frame - lastHitFrame <= COMBO_WINDOW_FRAMES);
        if (comboValid) OnComboHit();
        lastHitBy = attacker;
        lastHitFrame = frame;
    }
}
```

`Time.frameCount`를 쓰면 deltaTime 누적 오차 없이 정확한 프레임 단위 비교가 가능.

### 5. 너그러운 히트박스 (Generous Hit Detection)

활성 구간이 짧아서 아슬아슬하게 어긋나는 문제를 "판정 확장"으로 해결:

```csharp
// 실제 콜라이더보다 10~15% 큰 오버랩 체크를 별도로
private void DoOverlapCheck()
{
    var hit = Physics2D.OverlapBox(
        transform.position + offset,
        size * 1.12f,            // 12% 여유
        0f,
        LayerMask.GetMask("Enemy"));
    if (hit != null && hitThisSwing.Add(hit))
        hit.GetComponent<EnemyBase>()?.TakeDamage(damage, Attacker.Cat);
}
```

단, 시각적 히트박스(흰 번쩍임 위치)는 실제 콜라이더 크기로 — 판정만 여유를 주되 보여주는 것은 정직하게.

### 6. 리커버리 프레임 중 피격 패널티

```csharp
if (currentPhase == AttackPhase.Recovery && isDamaged)
{
    // 경직 시간 평소의 2배
    StartHitStun(normalHitStunDuration * 2f);
}
```

"공격 후 취소 불가 구간에 맞으면 더 아프다"는 패턴이 적 AI 텔레그래프와 연결됨.

---

## OnionCat 적용 포인트

- **할퀴기 ClawStyle**: `hitThisSwing` Set을 `ClawAttack` 컴포넌트에 넣으면 한 번 휘두를 때 같은 적이 두 번 맞는 버그 제거. 단, 다단 히트 클로 스타일은 `Clear()` 타이밍을 각 단 사이로 조절
- **협동 콤보 카운팅**: 현재 `Attacker.Cat/Onion`을 넘기고 있으므로 `CombatCoordinator.RegisterHit` 패턴을 적용하면 "같은 프레임 동시 타격도 콤보" 문제 해결
- **그림자 마녀 멀티페이즈**: 보스가 여러 판정 오브젝트를 가질 때 `hitThisSwing`을 보스 단위로 (오브젝트별 X) 공유해야 "한 프레임에 날개+몸통 동시 타격"으로 2배 피해 주는 버그 방지
- **활성 프레임 조절**: 애니메이션 이벤트로 넣으면 플레이테스트에서 "판정 너무 짧음" 피드백을 에디터에서 즉시 조절 가능 (코드 빌드 없이)

---

## 참고 링크

- Unity 공식 — Physics2D.OverlapBox: https://docs.unity3d.com/ScriptReference/Physics2D.OverlapBox.html
- HashSet 성능 (O(1) 삽입·조회): https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.hashset-1
- Frame Data 개념 (Fighting Game Glossary): https://glossary.infil.net/?t=Frame%20Data
- Celeste 판정 시스템 분석 (너그러운 히트박스 설명): https://maddythorson.medium.com/celeste-and-towerfall-physics-d24a2106e622
