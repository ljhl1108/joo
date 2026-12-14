# Enemy Target Priority System (Multi-Player)

리서치 날짜: 2026-12-14

## 개요

2인 이상 플레이어가 있을 때 적이 "누구를 공격할지" 결정하는 시스템.
OnionCat에서는 고양이(근접 GamePad)와 양파(원거리 마우스)가 동일한 몸이지만 적의 입장에서는 하나의 공격 대상이다. 그러나 고양이와 양파 플레이어가 각각 체감하는 위협감이 달라야 하고, 보스나 특수 적은 "양파 사격수 먼저 처치" 같은 의도적 타겟팅 행동이 있어야 긴장감이 생긴다.

---

## 타겟 선택 패턴 종류

### 1. 거리 기반 (Nearest Target)
```csharp
Transform SelectNearest(List<Transform> candidates) {
    return candidates.OrderBy(t => Vector2.Distance(transform.position, t.position))
                     .FirstOrDefault();
}
```
- 가장 단순. 적이 항상 가까운 플레이어를 공격
- 문제: 한 플레이어가 항상 주목받아 다른 플레이어가 소외됨
- 사용 케이스: 슬라임 같은 단순 적

### 2. 위협도 기반 (Threat/Aggro)
```csharp
[System.Serializable]
public class AggroEntry {
    public Transform target;
    public float threat;
}

public class AggroSystem : MonoBehaviour {
    List<AggroEntry> entries = new();
    
    public void AddThreat(Transform attacker, float amount) {
        var entry = entries.FirstOrDefault(e => e.target == attacker);
        if (entry == null) {
            entry = new AggroEntry { target = attacker };
            entries.Add(entry);
        }
        entry.threat += amount;
    }
    
    public Transform GetCurrentTarget() =>
        entries.Count == 0 ? null :
        entries.OrderByDescending(e => e.threat).First().target;
    
    // 시간에 따라 위협도 감쇠
    void Update() {
        foreach (var e in entries)
            e.threat = Mathf.Max(0, e.threat - decayRate * Time.deltaTime);
    }
    
    [SerializeField] float decayRate = 2f;
}
```
- 피해를 많이 준 플레이어가 더 많이 타겟
- MMO 방식, 로그라이크에서도 유효

### 3. 역할 기반 (Role Priority)
- 적이 "원거리 딜러부터 처치" 같은 전략 보유
- 원거리 플레이어(양파) = 높은 기본 위협도
- 근접 플레이어(고양이) = 가까이 있을 때만 위협도 급상승
- 구현: 각 적 타입에 `roleWeights` 딕셔너리

```csharp
[SerializeField] 
SerializableDictionary<EnemyRole, float> roleWeights = new() {
    { EnemyRole.Ranged, 1.5f },   // 원거리를 1.5배로
    { EnemyRole.Melee, 1.0f },
};

float ScoreTarget(Transform t) {
    float distScore = 1f / (Vector2.Distance(transform.position, t.position) + 0.1f);
    float role = roleWeights.TryGetValue(GetRole(t), out var w) ? w : 1f;
    return distScore * role;
}
```

### 4. 랜덤 가중치 (Weighted Random)
- 완전 랜덤이 아닌, 가중치 기반 랜덤 → 예측 불가능하되 패턴 존재
- "70% 확률로 더 위협적인 플레이어, 30% 확률로 다른 플레이어"

```csharp
Transform SelectWeightedRandom(List<(Transform t, float weight)> candidates) {
    float total = candidates.Sum(c => c.weight);
    float roll = Random.Range(0f, total);
    foreach (var (t, w) in candidates) {
        roll -= w;
        if (roll <= 0) return t;
    }
    return candidates.Last().t;
}
```

### 5. 타겟 전환 쿨다운
- 한 번 타겟을 정하면 일정 시간 유지 (너무 빠른 타겟 전환은 혼란)
- 보스의 경우 명시적 "타겟 변경 페이즈"를 설계

```csharp
Transform currentTarget;
float targetSwitchCooldown = 2f;
float lastSwitchTime;

void UpdateTarget() {
    if (Time.time - lastSwitchTime < targetSwitchCooldown) return;
    var newTarget = SelectTarget();
    if (newTarget != currentTarget) {
        currentTarget = newTarget;
        lastSwitchTime = Time.time;
    }
}
```

---

## OnionCat 적용 포인트

### OnionCat의 특수 상황
OnionCat에서 "고양이"와 "양파"는 하나의 `PlayerHealth`를 공유한다.
따라서 보통 적은 **단일 Transform** (고양이 오브젝트)를 타겟으로 충분하다.

그러나 다음 시나리오에서 타겟 선택이 의미 있다:

1. **보스 패턴**: "양파 사격수를 겨냥하는 미사일" — 양파의 Transform을 타겟
2. **마법사 적**: 원거리 플레이어(양파)에게 먼저 접근 시도
3. **방패 적**: 근접 공격자(고양이)에게 방패를 향하고, 양파를 향해 원거리 반격

### 구현 권장 구조

```csharp
// PlayerRegistry — 싱글톤 혹은 GameManager 내부
public class PlayerRegistry {
    public static Transform CatTransform { get; set; }
    public static Transform OnionTransform { get; set; }
    
    // 적이 타겟을 고를 때 사용
    public static Transform GetTarget(EnemyTargetPreference pref, Transform self) {
        return pref switch {
            EnemyTargetPreference.Nearest => GetNearest(self),
            EnemyTargetPreference.PrioritizeRanged => OnionTransform ?? CatTransform,
            EnemyTargetPreference.PrioritizeMelee => CatTransform ?? OnionTransform,
            EnemyTargetPreference.Random => Random.value > 0.5f ? CatTransform : OnionTransform,
            _ => CatTransform,
        };
    }
    
    static Transform GetNearest(Transform self) {
        float dCat = Vector2.Distance(self.position, CatTransform.position);
        float dOnion = Vector2.Distance(self.position, OnionTransform.position);
        return dCat < dOnion ? CatTransform : OnionTransform;
    }
}

public enum EnemyTargetPreference {
    Nearest,
    PrioritizeRanged,  // 양파 우선
    PrioritizeMelee,   // 고양이 우선
    Random,
}
```

### 적 타입별 타겟 선호 설계 제안

| 적 타입 | 타겟 선호 | 이유 |
|--------|-----------|------|
| 슬라임 (기본) | Nearest | 단순한 적 |
| 원거리 적 | PrioritizeRanged (양파) | 사격수 vs 사격수 대결 |
| 방패 적 | PrioritizeMelee (고양이) | 근접 대응 특화 |
| 보스 1페이즈 | Nearest | 단순 |
| 보스 2페이즈 | PrioritizeRanged 60% + Random 40% | 압박감 증가 |
| 소환수 | 항상 양파 | "취약한 사격수 보호" 플레이 유도 |

### 위협 표시 UI 연동
- 보스가 타겟을 양파로 전환 시: 양파 HUD에 "표적됨!" 경고 표시
- `OnionTransform` 머리 위에 작은 빨간 화살표 (혹은 아이콘) 0.5초 표시
- 플레이어가 대응 행동을 취할 시간 제공

---

## 주의 사항

- **OnionCat은 SharedBody** → 모든 피해는 `PlayerHealth` 하나로 감. 타겟이 양파이든 고양이이든 HP는 같이 줄어든다. 타겟 선택의 의미는 "어느 쪽을 향해 이동/공격하는가"
- `EnemyBase.target` 필드 하나로 현재 타겟 Transform을 보관, `EnemyBase.SetTarget()`으로만 변경
- `FindObjectsByType<Player>()` 사용 금지 → `PlayerRegistry.GetTarget()`으로 통일
- 양파가 화면 밖에 있거나 null일 경우 항상 고양이로 폴백

---

## 참고 링크

- Unity - Multiple target selection patterns: https://docs.unity3d.com/Manual/index.html
- Gamasutra - Threat and Aggro Systems: https://www.gamedeveloper.com/design/the-basics-of-threat-and-aggro
- YouTube - Enemy AI Target Selection (Game Maker's Toolkit): https://www.youtube.com/c/GameMakersToolkit
- Reddit r/gamedev - Multiple player targeting: https://www.reddit.com/r/gamedev/
