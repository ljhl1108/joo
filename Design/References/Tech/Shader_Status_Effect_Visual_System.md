# 쉐이더 기반 복합 상태이상 시각화 시스템

리서치 날짜: 2026-12-01

## 개요

적에게 여러 상태이상(불·얼음·기절·감속)이 동시에 걸릴 때, 각각을 시각적으로 구분하면서 겹쳐 보여야 한다. `Status_Effect_System.md`가 게임플레이 로직(데미지·지속시간)을 다루는 반면, 이 문서는 **스프라이트 위에 복수의 시각 상태를 합성하는 렌더링 계층**에 집중한다.

OnionCat 연관: `EnemyBase.Status.cs`, `ApplyBurn / ApplySlow / ApplyStun`, URP 2D SpriteRenderer

---

## 핵심 과제

1. **동시 다중 효과**: 불이 붙은 채로 감속되고, 그 상태에서 기절 → 세 가지를 한 스프라이트에 표현
2. **우선순위 가독성**: 가장 중요한 상태(기절 > 얼음 > 불 > 감속)가 명확히 보여야 함
3. **픽셀아트 호환**: 큼직한 색조 변화·굵은 아이콘으로 표현해야 소형 스프라이트에서도 읽힘
4. **성능**: 적이 많을 때 셰이더 오버드로 최소화

---

## Unity 구현 방법

### 방법 A: MaterialPropertyBlock 다중 파라미터 (권장)

**아이디어**: 하나의 커스텀 쉐이더에 상태이상 가중치(`_BurnWeight`, `_FreezeWeight`, `_StunWeight`, `_SlowWeight`)를 `MaterialPropertyBlock`으로 전달. 쉐이더 내부에서 가중치에 따라 색조·패턴을 블렌딩.

```csharp
// EnemyBase.cs - 상태이상 적용 시 호출
MaterialPropertyBlock _mpb = new MaterialPropertyBlock();
SpriteRenderer _sr;

void UpdateStatusVisuals()
{
    _sr.GetPropertyBlock(_mpb);
    _mpb.SetFloat("_BurnWeight",   _status.IsBurning  ? 1f : 0f);
    _mpb.SetFloat("_FreezeWeight", _status.IsFrozen   ? 1f : 0f);
    _mpb.SetFloat("_StunWeight",   _status.IsStunned  ? _stunVisualTimer : 0f);
    _mpb.SetFloat("_SlowWeight",   _status.IsSlowed   ? 0.5f : 0f);
    _sr.SetPropertyBlock(_mpb);
}
```

```hlsl
// StatusEffect.shader (URP 2D Sprite Unlit 베이스)
float4 _BurnColor = float4(1, 0.4, 0, 1);    // 주황
float4 _FreezeColor = float4(0.6, 0.85, 1, 1); // 하늘색
float4 _StunColor = float4(1, 1, 0.3, 1);    // 노랑
float4 _SlowColor = float4(0.6, 0.4, 0.9, 1); // 보라

float _BurnWeight, _FreezeWeight, _StunWeight, _SlowWeight;

// 가장 강한 상태이상이 색조를 주도 (우선순위 적용)
float4 dominantColor = lerp(original, _SlowColor, _SlowWeight * 0.4);
dominantColor = lerp(dominantColor, _BurnColor,  _BurnWeight * 0.6);
dominantColor = lerp(dominantColor, _FreezeColor, _FreezeWeight * 0.7);
dominantColor = lerp(dominantColor, _StunColor,  _StunWeight * 0.8);

// UV 흔들림 (기절 시 스프라이트가 떨림)
float2 uv = IN.uv + float2(sin(_Time.y * 20 + IN.uv.y * 50) * _StunWeight * 0.015, 0);
```

### 방법 B: 별도 오버레이 SpriteRenderer 계층

각 상태이상마다 SpriteRenderer를 자식에 추가하고 각자의 머티리얼로 렌더링.

```csharp
// 초기화 시 (필요할 때만 생성 또는 풀링)
void EnsureOverlay(ref SpriteRenderer overlay, string name, int sortingOffset)
{
    if (overlay != null) return;
    var go = new GameObject(name);
    go.transform.SetParent(transform, false);
    overlay = go.AddComponent<SpriteRenderer>();
    overlay.sprite = _sr.sprite;
    overlay.sortingLayerID = _sr.sortingLayerID;
    overlay.sortingOrder = _sr.sortingOrder + sortingOffset;
}
```

장점: 완전히 독립적인 애니메이션(불꽃 파티클, 얼음 결정 오버레이).  
단점: DrawCall 증가 — 적이 10명이면 오버레이만 40개.

### 권장 혼합 방식

- **색조 변화** → 방법 A (MaterialPropertyBlock, DrawCall 0 추가)
- **기절 별 스프라이트** → 방법 B (머리 위 작은 별 아이콘 1개)
- **파티클 이펙트** → 기존 `PoolManager.Spawn` (불꽃·얼음 조각)

### 애니메이션 처리

```csharp
// 기절 중 스프라이트 떨림 (Update에서)
if (_status.IsStunned)
{
    float shake = Mathf.Sin(Time.time * 25f) * 0.05f;
    transform.localPosition = _basePos + new Vector3(shake, 0, 0);
}
else transform.localPosition = _basePos;
```

---

## OnionCat 적용 포인트

### 현재 구조
- `EnemyBase.Status.cs`: `ApplyBurn`, `ApplySlow`, `ApplyStun` 존재
- `DirectionalSprite`: 4방향 스프라이트 렌더러, SortingGroup
- `Sprite_Hit_Flash_System.md`: 피격 순간 흰색 플래시 (이미 구현)

### 추가 작업
1. `EnemyBase`에 `SpriteRenderer _sr` + `MaterialPropertyBlock _mpb` 필드 추가
2. `StatusEffect.shader`(URP 2D Sprite 베이스) 작성 → `Assets/Art/Shaders/`
3. 상태이상 적용·해제 시 `_sr.SetPropertyBlock(_mpb)` 호출
4. 기절용 별 아이콘 소형 스프라이트 1장 → 머리 위 오버레이 풀링

### 시각 사양 (픽셀아트 기준)
| 상태이상 | 색조 | 추가 연출 |
|----------|------|-----------|
| 불 | 주황 틴트 60% | 불꽃 파티클 (기존 풀) |
| 얼음·감속 | 하늘색 틴트 70% + 반짝임 | 작은 얼음 조각 파티클 |
| 기절 | 노랑 플래시 + 흔들림 | 머리 위 별 아이콘 1개 |
| 감속 단독 | 보라 틴트 40% | 없음 |

---

## 참고 링크

- [Unity MaterialPropertyBlock Docs](https://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html)
- [URP 2D Shader Graph Custom Sprite](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@14.0/manual/ShaderGraph.html)
- [Catlike Coding - Color Adjustments Shader](https://catlikecoding.com/unity/tutorials/rendering/part-3/)
- [Unite 2019 - 2D Shader Effects](https://www.youtube.com/watch?v=mPXGHgqkppc)
