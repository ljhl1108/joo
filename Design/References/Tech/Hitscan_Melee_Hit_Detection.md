# Hitscan 근접 타격 감지 시스템

리서치 날짜: 2026-12-15

## 개요

**Hitscan** 이란 발사 순간 즉시 명중 판정을 내리는 방식이다 — 물리 투사체(`Rigidbody2D`)를 날리는 것이 아니라, 공격 순간 충돌 영역을 쿼리해 그 안의 대상에게 바로 피해를 준다.

OnionCat에서 고양이의 할퀴기·특수 공격, 적의 근접 공격이 모두 이 방식을 쓰거나 써야 한다. 반면 양파의 씨앗 탄은 실제 투사체(`Rigidbody2D` + `Projectile` 컴포넌트)를 쓴다.

Hitscan의 장점:
- 반응이 즉각적 → 타격감에 유리
- 투사체 풀링 불필요 → 가볍다
- 디버그/시각화가 쉽다

## Unity 2D 구현 방법

### Physics2D 쿼리 기본 종류

```csharp
// 원형 영역 — 중심 + 반지름
Collider2D[] hits = Physics2D.OverlapCircleAll(origin, radius, enemyLayer);

// 박스 영역 — 중심, 크기, 각도
Collider2D[] hits = Physics2D.OverlapBoxAll(center, size, angle, enemyLayer);

// 캡슐 영역 — 중심, 크기, 방향
Collider2D[] hits = Physics2D.OverlapCapsuleAll(center, size, dir, angle, enemyLayer);

// 부채꼴 근사 — 원형 쿼리 후 각도 필터
Collider2D[] raw = Physics2D.OverlapCircleAll(origin, range, enemyLayer);
hits = raw.Where(c => {
    Vector2 toEnemy = (c.transform.position - origin).normalized;
    return Vector2.Angle(direction, toEnemy) <= halfAngle;
}).ToArray();
```

### Non-Alloc 버전 (GC 없는 고빈도 호출)

```csharp
// 배열을 미리 할당해두고 재사용
private Collider2D[] _hitBuffer = new Collider2D[16];

void DoSlashHit(Vector2 origin, float radius, LayerMask mask) {
    int count = Physics2D.OverlapCircleNonAlloc(origin, radius, _hitBuffer, mask);
    for (int i = 0; i < count; i++) {
        // _hitBuffer[i] 처리
    }
}
```

### OnionCat 고양이 할퀴기 구현 패턴

```csharp
// CatClawAttack.cs — AnimationEvent로 "OnClawHitFrame"에서 호출
public void OnClawHitFrame() {
    // 현재 朝向 방향으로 180° 부채꼴
    Vector2 origin = transform.position;
    Vector2 dir = GetFacingDirection();
    float radius = clawRange;    // 보통 1.5f
    float halfAngle = 90f;       // 180° 부채꼴

    int count = Physics2D.OverlapCircleNonAlloc(origin, radius, _hitBuffer, enemyLayer);
    for (int i = 0; i < count; i++) {
        Vector2 toTarget = (_hitBuffer[i].transform.position - (Vector3)origin).normalized;
        if (Vector2.Angle(dir, toTarget) > halfAngle) continue;

        if (_hitBuffer[i].TryGetComponent<EnemyBase>(out var enemy)) {
            enemy.TakeDamage(damage, Attacker.Cat, knockbackDir: dir);
        }
    }
}
```

### 중복 타격 방지 (한 번의 스윙에 적 한 번만 맞음)

```csharp
private HashSet<EnemyBase> _hitThisSwing = new HashSet<EnemyBase>();

public void OnSwingStart() => _hitThisSwing.Clear();

public void OnClawHitFrame() {
    // ... 쿼리 ...
    if (!_hitThisSwing.Contains(enemy)) {
        _hitThisSwing.Add(enemy);
        enemy.TakeDamage(damage, Attacker.Cat, dir);
    }
}
```

### 여러 프레임에 걸친 연타 공격 (특수 공격 "할퀴기 난무")

```csharp
// 8연타 특수 공격 — 프레임마다 판정, 단 쿨다운 0.1초 이하이면 같은 적 중복 타격 가능
private float _lastHitTime;
const float MIN_HIT_INTERVAL = 0.08f;

void SpecialAttackFrame() {
    if (Time.time - _lastHitTime < MIN_HIT_INTERVAL) return;
    _lastHitTime = Time.time;
    // ... 쿼리 및 타격 ...
}
```

### 에디터에서 히트박스 시각화 (Gizmos)

```csharp
#if UNITY_EDITOR
void OnDrawGizmosSelected() {
    Gizmos.color = new Color(1, 0, 0, 0.3f);
    Gizmos.DrawWireSphere(transform.position, clawRange);
    // 부채꼴 근사 (선 2개)
    Vector2 dir = Application.isPlaying ? GetFacingDirection() : Vector2.right;
    float angleRad = 90f * Mathf.Deg2Rad;
    Gizmos.DrawLine(transform.position,
        transform.position + (Vector3)(Quaternion.Euler(0, 0, angleRad) * dir) * clawRange);
    Gizmos.DrawLine(transform.position,
        transform.position + (Vector3)(Quaternion.Euler(0, 0, -angleRad) * dir) * clawRange);
}
#endif
```

### LayerMask 올바른 사용법

```csharp
// 레이어 이름으로 마스크 생성 (Awake에서 1회)
private LayerMask _enemyLayer;
void Awake() {
    _enemyLayer = LayerMask.GetMask("Enemy");
    // OnionCat 레이어: 12 Enemy
}

// 레이어 번호를 직접 하드코딩하지 말 것 — 이름으로 참조
```

### ContactFilter2D 고급 필터링

```csharp
// 트리거 포함 여부, 레이어, 깊이까지 한번에 필터
var filter = new ContactFilter2D();
filter.SetLayerMask(LayerMask.GetMask("Enemy"));
filter.useTriggers = true;   // trigger collider도 포함

List<Collider2D> results = new List<Collider2D>();
Physics2D.OverlapCircle(origin, radius, filter, results);
```

## OnionCat 적용 포인트

### 고양이 공격 타입별 쿼리 형태

| 공격 | 쿼리 형태 | 이유 |
|---|---|---|
| 기본 할퀴기 | `OverlapCircle` + 각도 필터 (부채꼴) | 180° 범위 |
| 연타 클로 스타일 | `OverlapBox` (앞쪽 얇은 직사각형) | 직선 방향 연타 |
| 도약 덮치기 | `OverlapCircle` (착지 순간, 큰 반지름) | 착지 충격파 |
| 세 갈래 찢기 | `OverlapBox` × 3 (120° 방향) | X자 패턴 |
| 특수 공격 회오리 | `OverlapCircle` (매 프레임, 중간 반지름) | 지속 범위 |

### AnimationEvent와의 연결

```csharp
// Aseprite 태그 'attack'의 특정 프레임에 AnimationEvent "OnHitFrame" 삽입
// (Unity Aseprite Importer → Edit Animation Events)
// → 애니메이션 프레임이 타격 프레임과 1:1 동기화
```

### 현재 코드 구조와의 통합

OnionCat의 `EnemyBase.TakeDamage(float, Attacker, Vector2)` 시그니처와 맞게 호출. `EnemyBase.Active` 리스트를 직접 순회하는 것보다 `Physics2D.OverlapCircleNonAlloc`이 성능에 유리하다 (공간 분할 BVH 활용).

## 참고 링크
- Unity Docs — Physics2D.OverlapCircleAll: https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCircleAll.html
- Unity Docs — Physics2D.OverlapBoxNonAlloc: https://docs.unity3d.com/ScriptReference/Physics2D.OverlapBoxNonAlloc.html
- Unity Docs — ContactFilter2D: https://docs.unity3d.com/ScriptReference/ContactFilter2D.html
- Game Maker's Toolkit — "How Games Feel" (히트박스 느낌 차이): https://www.youtube.com/c/MarkBrownGMT
- Catlike Coding 2D 물리 가이드: https://catlikecoding.com/unity/tutorials/
