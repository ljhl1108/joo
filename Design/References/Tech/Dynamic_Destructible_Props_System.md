# Dynamic Destructible Props System

리서치 날짜: 2026-12-08

## 개요

방 안에 있는 오브젝트(통, 항아리, 나무 상자, 떠 있는 돌 등)가 플레이어의 공격·날려보내기·폭발에 반응해 부서지거나 날아가는 시스템. OnionCat에서는 고양이의 할퀴기·특수 공격 충격파, 작물의 씨앗 탄, 적이 Launch되어 충돌하는 상황 모두에서 활용된다.

## Unity 구현 방법

### 1. DestructibleProp 컴포넌트

```csharp
public class DestructibleProp : MonoBehaviour
{
    [SerializeField] private int hp = 1;
    [SerializeField] private GameObject brokenVFX;
    [SerializeField] private ItemDrop[] possibleDrops;    // 아이템 드롭 (옵션)
    [SerializeField] private AudioClip breakSound;

    private bool _broken;

    public void TakeDamage(int dmg, Vector2 hitDirection)
    {
        if (_broken) return;
        hp -= dmg;
        if (hp <= 0) Break(hitDirection);
    }

    private void Break(Vector2 dir)
    {
        _broken = true;
        // VFX: 부서진 파편 스프라이트들을 Rigidbody2D로 튕겨내기
        SpawnShards(dir);
        // 소리
        Sfx.Play(breakSound);
        // 아이템 드롭
        TryDropItem();
        // 오브젝트 비활성화 (풀링 시 Despawn)
        gameObject.SetActive(false);
    }
}
```

### 2. 파편 스프라이트 튕겨내기

```csharp
private void SpawnShards(Vector2 impactDir)
{
    foreach (var shard in shardPrefabs)
    {
        var go = PoolManager.Spawn(shard, transform.position);
        var rb = go.GetComponent<Rigidbody2D>();
        // impactDir 기준 ±45° 무작위 각도로 흩뿌리기
        float angle = Mathf.Atan2(impactDir.y, impactDir.x)
                    + Random.Range(-0.8f, 0.8f);
        Vector2 force = new Vector2(Mathf.Cos(angle), Mathf.Sin(angle))
                      * Random.Range(2f, 5f);
        rb.AddForce(force, ForceMode2D.Impulse);
        rb.AddTorque(Random.Range(-10f, 10f));
        // 일정 시간 후 자동 Despawn
        StartCoroutine(DespawnAfter(go, 1.5f));
    }
}
```

### 3. 충돌 감지 계층화

| 상황 | 처리 방법 |
|------|-----------|
| 고양이 할퀴기 | Hitbox Trigger가 OnTriggerEnter2D → TakeDamage |
| 씨앗 탄 | Projectile.OnCollisionEnter2D → TakeDamage → 탄 소멸 |
| 적 Launch 충돌 | EnemyBase.Launch() 착지 시 Physics2D.OverlapCircleAll로 주변 DestructibleProp 모두 TakeDamage |
| 폭발(AoE) | AoE 범위 안의 모든 DestructibleProp에 TakeDamage |

### 4. 레이어 설정
- DestructibleProp은 `Props` 레이어 (14) → 고양이 몸 충돌체는 Props를 무시하고 발 충돌체만 막힘
- 탄은 `PlayerProjectile` / `EnemyProjectile` 레이어 → Physics2D 행렬에서 Props와 충돌하도록 설정

### 5. 풀링 연동
```csharp
// OnEnable에서 상태 초기화 (PoolManager.Spawn 직후 불림)
private void OnEnable()
{
    _broken = false;
    hp = maxHp; // SerializeField 초기값
    GetComponent<SpriteRenderer>().enabled = true;
    GetComponent<Collider2D>().enabled = true;
}
```

### 6. 방 초기화 처리
- `Room.ResetForReuse()`에서 현재 방의 모든 DestructibleProp을 `PoolManager.Despawn` 후 재배치
- 방 레이아웃 데이터(글자 지도 `# c b t p` → PROP 1~5)에서 오브젝트 위치 읽기

## OnionCat 적용 포인트

### 현재 아키텍처와의 연결
- `EnemyBase.Launch` 충돌 → 벽꽝(`EffectTrigger.WallCrash`) 이미 구현 → 여기에 "통 충돌"을 Wall 대신 DestructibleProp으로 처리하는 분기 추가
- `Projectile_Seed` 충돌 처리 코드에 `TryGetComponent<DestructibleProp>` 체크 한 줄로 연결 가능
- `PoolManager.Spawn/Despawn` 패턴 그대로 사용 (Instantiate 금지 — 기존 규칙 준수)

### 연출 가치
- 고양이가 할퀴기로 통을 깨면서 적에게 돌진하는 장면 → 타격감·공간 활용감 동시 증가
- 적을 Launch해서 통 더미로 날려보내면 "벽꽝 + 통 폭발" 연출 → 협동 콤보 보상 감각 강화
- 작물 씨앗 탄이 항아리를 깨며 적에게 맞으면 "탄+파편" 화면 가득 → 오버킬 쾌감

### 구현 우선순위
1. **DestructibleProp 단일 HP 버전** (hp=1, 한 번이면 부서짐) — 2시간
2. **파편 VFX** (스프라이트 2~3장 튕기기) — 1시간
3. **아이템 드롭** (씨앗 1~3개) — 1시간
4. **런치 충돌 연동** (EnemyBase.Launch에 OverlapCircle 추가) — 30분

## 참고 링크
- Unity 2D Rigidbody AddForce: https://docs.unity3d.com/ScriptReference/Rigidbody2D.AddForce.html
- Physics2D.OverlapCircleAll: https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCircleAll.html
- Unity Object Pool API: `Design/References/Tech/Unity_Object_Pool_API.md`
