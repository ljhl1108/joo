# 2D 전투 데칼 / 흔적 마크 시스템

리서치 날짜: 2026-12-02

## 개요

전투 중 발생하는 타격·폭발·화염 등이 바닥·벽에 "자국"으로 남아 전투의 격렬함을 시각적으로 기록하는 시스템.
파티클(순간 사라짐)과 달리 **지속성**이 있으며, 맵을 "살아있는 전장"처럼 보이게 한다.

OnionCat에서: 고양이 할퀴기 자국, 슬라임 충돌 흔적, 불 번짐 흔적, 적 사망 시 보라색 먼지 잔재.

## Unity 구현 방법

### 1. 기본 구조: Decal Pool + Sprite

```csharp
[System.Serializable]
public class DecalSet {
    public Sprite[] sprites;        // 같은 종류 여러 변형
    public float lifetimeSeconds;   // 0 = 영구
    public float startAlpha = 0.7f;
    public int sortingOrder = -995; // 바닥 타일 위, 캐릭터 아래
}

public class DecalManager : MonoBehaviour {
    public static DecalManager Instance;
    [SerializeField] private int maxDecals = 50;
    [SerializeField] private DecalSet[] decalSets;

    private Queue<GameObject> _pool = new();
    private List<GameObject> _active = new();

    // 사용법: DecalManager.Instance.Place(DecalType.Slash, worldPos, rotation)
    public void Place(DecalType type, Vector2 pos, float zRot = 0f) {
        var go = GetFromPool();
        go.transform.position = pos;
        go.transform.rotation = Quaternion.Euler(0, 0, zRot);
        var sr = go.GetComponent<SpriteRenderer>();
        var set = decalSets[(int)type];
        sr.sprite = set.sprites[Random.Range(0, set.sprites.Length)];
        sr.color = new Color(1, 1, 1, set.startAlpha);
        sr.sortingOrder = set.sortingOrder;
        _active.Add(go);
        // 오래된 것 제거 (FIFO 풀링)
        if (_active.Count > maxDecals) RemoveOldest();
        if (set.lifetimeSeconds > 0)
            StartCoroutine(FadeOut(go, set.lifetimeSeconds));
    }
}
```

### 2. 오래된 데칼 순환 제거 (FIFO)

```csharp
private void RemoveOldest() {
    var oldest = _active[0];
    _active.RemoveAt(0);
    oldest.SetActive(false);
    _pool.Enqueue(oldest);
}
```

FIFO 방식을 쓰면 "가장 오래된 자국이 먼저 사라지는" 자연스러운 느낌이 난다.

### 3. 페이드 아웃

```csharp
private IEnumerator FadeOut(GameObject go, float duration) {
    var sr = go.GetComponent<SpriteRenderer>();
    float elapsed = 0f;
    float startAlpha = sr.color.a;
    while (elapsed < duration && go.activeSelf) {
        elapsed += Time.deltaTime;
        float a = Mathf.Lerp(startAlpha, 0f, elapsed / duration);
        sr.color = new Color(1, 1, 1, a);
        yield return null;
    }
    if (go.activeSelf) RemoveDecal(go);
}
```

### 4. 위치 결정: RaycastHit2D 활용

```csharp
// 타격 지점이 항상 바닥이 아닐 수 있으므로 아래 방향 레이캐스트로 바닥 확인
Vector2 GetFloorPos(Vector2 worldPos) {
    var hit = Physics2D.Raycast(worldPos + Vector2.up * 0.5f, Vector2.down,
                                 1f, LayerMask.GetMask("Floor"));
    return hit.collider != null ? hit.point : worldPos;
}
```

### 5. 종류별 데칼 타입

```csharp
public enum DecalType {
    SlashMark,      // 고양이 할퀴기 — 3갈래 선
    BurnMark,       // 화염 — 불규칙한 그을음 원
    IceShard,       // 빙결 파편 — 작은 얼음 조각 흩뿌림
    SlimeSplat,     // 슬라임 사망 — 초록 얼룩
    SeedCrater,     // 씨앗 충돌 — 작은 구멍 모양
    DustTrace,      // 대쉬 흔적 — 흐릿한 발자국 연속
}
```

### 6. 성능 고려사항

- **SpriteRenderer 대신 GPU Instancing 활용**: `MaterialPropertyBlock`으로 색/투명도 개별 설정, 같은 머티리얼이면 드로우콜 1개
- **Physics 레이캐스트 최소화**: 적 사망 등 이벤트 시에만 호출, Update 금지
- **그려진 방 전환 시 전부 풀로 반환**: `Room.ResetForReuse()`에 `DecalManager.Instance.ClearAll()` 추가

```csharp
// MaterialPropertyBlock 활용으로 드로우콜 절감
var block = new MaterialPropertyBlock();
sr.GetPropertyBlock(block);
block.SetFloat("_Alpha", alpha);
sr.SetPropertyBlock(block);
```

## OnionCat 적용 포인트

### A. 고양이 할퀴기 흔적
- `ClawAttack.OnHit()` → `DecalManager.Instance.Place(DecalType.SlashMark, hitPos, attackDirection)`
- 3갈래 선 스프라이트 3~4종 (회전 무작위), 정렬 순서 -995
- 평생: 방 전환까지 (영구, `ClearAll`로 제거)

### B. 슬라임 사망 얼룩
- `EnemyBase.OnDeath()` 훅에서 호출
- 슬라임(보통 체구)은 직경 약 32~48px 얼룩 스프라이트 사용
- 색은 슬라임 종류에 따라 (`MaterialPropertyBlock._Color` 설정)

### C. 화염 번짐 흔적
- `ApplyBurn` 호출 시 발 아래 그을음 (`DecalType.BurnMark`, 3~5초 페이드 아웃)
- 같은 위치에 중복 배치 방지: 반경 0.3유닛 내 같은 타입이 있으면 스킵

### D. 대쉬 발자국
- `Dash_Default.OnDash()` → 발 위치마다 (약 0.2초 간격) 작은 흔적
- 짧은 생명 (1초 페이드) + 매우 낮은 불투명도 (alpha 0.3)

### E. 그려진 방에서의 주의
- `PaintedRoomView.Apply()` 후 Back 레이어 위에 올라오도록 sortingOrder 확인
- 방 로드 시 `DecalManager.ClearAll()` 호출 위치: `DungeonManager.OnRoomEntered` 이전

## 참고 링크

- Unity 공식 — MaterialPropertyBlock: https://docs.unity3d.com/Manual/GPUInstancing.html
- Unity 2D Decal 대안 (URP Decal Projector, 3D 전용): https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@14.0/manual/renderer-feature-decal.html
  - ⚠️ URP Decal Projector는 3D 전용 — 2D에서는 직접 SpriteRenderer 방식이 적합
- 튜토리얼 참고 — Blood Decals in Unity 2D: https://www.youtube.com/results?search_query=unity+2d+decal+blood+splatter
- Object Pooling (UnityEngine.Pool): https://docs.unity3d.com/ScriptReference/Pool.ObjectPool_1.html
