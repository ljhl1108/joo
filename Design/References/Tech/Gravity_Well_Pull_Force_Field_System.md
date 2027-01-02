# 중력장·끌어당김 장판 시스템

리서치 날짜: 2027-01-02

## 개요
범위 안의 적·투사체·씨앗을 중심으로 끌어당기거나 밀어내는 장판. 양파의 R 스킬(필드에 설치)이나 장비 효과로 쓰면 적을 모아 한 번에 맞히거나 벽꽝·구덩이 낙사로 이어 붙이기 좋다.

## Unity 구현 방법
- 장판은 Trigger `CircleCollider2D` + `EffectZone` 스타일 컴포넌트. 대상 목록은 `EnemyBase.Active`를 거리 제곱으로 거르기 (물리 쿼리 대신).
- `FixedUpdate`에서 `dir = (center - pos)`, `force = strength * (1 - dist/radius)` (가까울수록 약한 감쇠 곡선으로 중심에서 떨림 방지). 중심 근처 0.3유닛은 힘 0.
- 적은 `Rigidbody2D.AddForce(ForceMode2D.Force)`가 아니라 기존 `EnemyBase.Launch`/이동 보정 벡터로 합산 (AI 이동과 싸우지 않게).
- 보스·슈퍼아머는 `pullResist` 배수로 약화, 0이면 면역.
- 지속시간은 `PoolManager.Spawn/Despawn`, 상태 초기화는 `OnEnable`.

```csharp
void FixedUpdate(){
  foreach (var e in EnemyBase.Active){
    Vector2 d = (Vector2)transform.position - (Vector2)e.transform.position;
    float m = d.magnitude; if (m > radius || m < dead) continue;
    e.AddExternalVelocity(d / m * strength * (1f - m/radius) * e.PullResist);
  }
}
```

## OnionCat 적용 포인트
- 양파 R "끌어당기는 꽃": 모은 뒤 고양이 강타/특수 공격으로 쓸어냄 → 협동 콤보 강화.
- 끌려오는 적끼리 부딪히면 벽꽝처럼 `WallCrash` 계열 트리거 재사용 가능.
- 체력 기준선: 적 크기 4등급별로 `PullResist`(작음 1.0 · 보통 0.8 · 큼 0.5 · 보스 0.1).
- 수치는 `06_FeelParameters.md`에 기록할 것.

## 참고 링크
- https://docs.unity3d.com/ScriptReference/Rigidbody2D.AddForce.html
- https://docs.unity3d.com/ScriptReference/PointEffector2D.html (내장 대안: Point Effector 2D)
