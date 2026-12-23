# Unity Jobs·Burst 대량 업데이트

리서치 날짜: 2026-12-23

## 개요
적·투사체가 수백 개가 되면 MonoBehaviour `Update()` 호출 비용이 병목이 된다. Job System + Burst + `NativeArray`로 "이동·거리 계산" 같은 단순 수학만 한꺼번에 처리할 수 있다. OnionCat은 보통 적 수십 마리라 **지금은 필요 없음** — 프로파일러에서 CPU가 문제일 때(뱀서류 군집 모드 등) 꺼내는 카드다. 초보자는 먼저 풀링·`EnemyBase.Active` 순회 최적화를 하고, 그다음에 고려한다.

## Unity 구현 방법
1. 패키지: Burst, Collections, Mathematics (Package Manager).
2. 데이터를 구조체로 분리:
```csharp
struct EnemyData { public float2 pos; public float2 vel; public float speed; }
NativeArray<EnemyData> data; // Allocator.Persistent, OnDestroy에서 Dispose
```
3. Job 작성:
```csharp
[BurstCompile]
struct ChaseJob : IJobParallelFor {
    public NativeArray<EnemyData> data; public float2 target; public float dt;
    public void Execute(int i) {
        var e = data[i];
        e.vel = math.normalizesafe(target - e.pos) * e.speed;
        e.pos += e.vel * dt; data[i] = e;
    }
}
```
4. 매 프레임 `new ChaseJob{...}.Schedule(count, 64).Complete()` 후 결과를 Transform에 반영(`TransformAccessArray`로 이것도 병렬화 가능).
5. 물리 충돌·상태이상 같은 복잡한 로직은 메인 스레드에 남김. Job에서는 UnityEngine 객체 접근 불가.
6. 프로파일러(Deep Profile 끔)로 전/후 비교. Burst Inspector로 컴파일 확인.

## OnionCat 적용 포인트
- 대상: 슬라임 떼·분열체처럼 **단순 추적만 하는 적**을 "군집 모드"에서 Job으로. `ModularEnemy`(조합형)은 그대로 두고 Movement 부분만 교체 가능하게 `IMovementBulk` 같은 분기.
- 두 플레이어 타깃이 하나(공유 몸)라 `target` 하나만 넘기면 돼서 단순.
- 풀링(`PoolManager`)과 함께: 활성 인덱스 배열을 swap-remove로 유지.
- 위험: 디버깅 난이도, `Dispose` 누수. 먼저 `EnemyBase.Active` 캐싱·거리 제곱 비교로 해결되는지 확인.

## 참고 링크
- https://docs.unity3d.com/Manual/JobSystem.html
- https://docs.unity3d.com/Packages/com.unity.burst@latest
- https://docs.unity3d.com/Packages/com.unity.mathematics@latest
