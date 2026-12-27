# 디졸브 사망·소환 셰이더 효과

리서치 날짜: 2026-12-27

## 개요
스프라이트가 노이즈 패턴에 따라 사라지거나 나타나는 효과. 적 사망, 보스 소환, 장비 해체, 문 열림에 쓴다. 한 장의 노이즈 텍스처와 임계값 하나(0→1)로 구현되고 코드는 값만 움직이면 된다. OnionCat은 URP 2D + 픽셀아트라 Shader Graph로 간단히 만들 수 있다.

## Unity 구현 방법
1. Shader Graph(Sprite Lit/Unlit) 생성. 프로퍼티: `_Dissolve`(0~1), `_Noise`(Texture2D, Point 필터), `_EdgeColor`, `_EdgeWidth`.
2. 노이즈 샘플 값 `n`을 `_Dissolve`와 비교: `alpha = step(_Dissolve, n)` (Alpha Clip). 가장자리: `edge = step(_Dissolve, n) - step(_Dissolve + _EdgeWidth, n)` → `_EdgeColor`를 Emission에 더함.
3. 픽셀아트는 노이즈를 스프라이트 PPU에 맞춰 도트 단위로 샘플(UV를 스프라이트 크기로 floor).
4. 코드: `MaterialPropertyBlock`으로 인스턴스별 `_Dissolve`만 바꾼다 (머티리얼 복제 금지 — 배칭 유지, GC 방지).
```csharp
static readonly int Dis = Shader.PropertyToID("_Dissolve");
MaterialPropertyBlock mpb;
IEnumerator Dissolve(SpriteRenderer sr, float t){
  mpb ??= new MaterialPropertyBlock();
  for(float e=0;e<t;e+=Time.unscaledDeltaTime){
    sr.GetPropertyBlock(mpb); mpb.SetFloat(Dis,e/t); sr.SetPropertyBlock(mpb); yield return null; }
  PoolManager.Despawn(sr.gameObject);
}
```
5. 풀링 재사용 시 `OnEnable`에서 `_Dissolve=0`으로 초기화.

## OnionCat 적용 포인트
- `DirectionalSprite` 적: 사망 시 `_Dissolve` 0→1 (0.3초), 가장자리 색 = 속성(불=주황, 독=초록). 기존 사망 연출 훅(`OnDamaged`/사망 처리)에 코루틴 한 줄.
- 날려보낸 적의 벽꽝 사망은 짧게(0.15초) — 타격감 우선, 히트스톱 중에도 `unscaledDeltaTime`로.
- 보스 등장: 역방향(1→0)으로 소환. 그림자 마녀의 `Subdued`는 사망 대신 은은한 디졸브 일부(0.6)에서 멈추는 연출 가능.
- 다중 파츠 고양이(`CatArtRenderer`)는 파츠 모두에 같은 값 적용 필요 → 지금은 적에만.
- 성능: 동시 사망 수십 마리여도 MPB만 쓰면 부담 적음. `Reduce Flash` 접근성 옵션 시 즉시 소멸로 대체.

## 참고 링크
- Shader Graph: https://docs.unity3d.com/Packages/com.unity.shadergraph@latest
- MaterialPropertyBlock: https://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html
- Sprite Lit Shader Graph: https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@latest
