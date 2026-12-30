# 시한 폭탄·연쇄 폭발 시스템

리서치 날짜: 2026-12-30

## 개요
설치형 "퓨즈 후 폭발" 오브젝트와 연쇄 기폭. Bomberman식. OnionCat의 양파 R(필드 설치)·날려보낸 적 벽꽝과 잘 맞고, 예고(노랑/빨강) 규칙을 그대로 쓴다.

## Unity 구현 방법
- `FuseBomb : MonoBehaviour` (PoolManager.Spawn). `OnEnable`에서 남은 시간 초기화, `Update`에서 감소, 0이면 `Explode()`.
- 폭발 판정: `Physics2D.OverlapCircleNonAlloc(pos, radius, buffer, mask)` (GC 없음). 버퍼는 필드에 캐시.
- 연쇄: 폭발 범위 안의 다른 `FuseBomb`를 찾아 `remaining = Mathf.Min(remaining, 0.1f)` — 즉시가 아니라 짧은 지연으로 파문처럼 번지게(코루틴·프레임 스택오버플로 방지).
- 재귀 금지: 폭발 요청을 정적 `Queue<FuseBomb>`에 넣고 한 프레임에 N개만 처리.
- 예고: 바닥 링 스프라이트가 `fuse` 비율로 줄어듦 (Shader 불필요, localScale).
- 밀기: `Rigidbody2D.AddForce` + 감속; 벽에 닿으면 정지.
```csharp
void Explode(){
  int n=Physics2D.OverlapCircleNonAlloc(transform.position,radius,buf,mask);
  for(int i=0;i<n;i++){
    if(buf[i].TryGetComponent(out EnemyBase e)) e.TakeDamage(dmg,Attacker.Onion);
    else if(buf[i].TryGetComponent(out FuseBomb b) && b!=this) b.Shorten(0.1f);
  }
  PoolManager.Despawn(gameObject);
}
```
## OnionCat 적용 포인트
- 양파 R "씨앗 폭탄": 피해자는 `Attacker.Onion`, 고양이가 밀어서 터뜨리면 협동 콤보 판정.
- 아군 피해는 없음(고양이 면역) — 예고색으로 "안전 파랑"만 구분.
- 쿨다운은 `Cooldown_Timer_System`, 장비 효과는 `EffectTrigger`에 `BombDetonate` 추가 검토.
## 참고 링크
- https://docs.unity3d.com/ScriptReference/Physics2D.OverlapCircleNonAlloc.html
- https://docs.unity3d.com/ScriptReference/Pool.ObjectPool_1.html
