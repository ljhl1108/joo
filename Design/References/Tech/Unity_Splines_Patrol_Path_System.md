# Unity Splines Package — 순찰 경로 & 이동 경로 시스템

리서치 날짜: 2026-12-13

## 개요

Unity 공식 Splines 패키지(`com.unity.splines`, Unity 2022.2+, Unity 6 호환)를 써서  
**적 순찰 경로·보스 이동 패턴·투사체 호 궤적·카메라 경로**를 커브 경로로 정의하는 시스템.

Waypoint 배열보다 훨씬 부드럽고 직관적이며, 에디터에서 핸들을 드래그해 바로 조정 가능.  
OnionCat에서는 **보스 패턴 경로, 원거리 적 순찰, 씨앗 호 탄 궤적, 마을 카메라 패닝**에 쓸 수 있다.

---

## Unity 구현 방법

### 1. 패키지 설치

```
Window → Package Manager → Unity Registry → "Splines" → Install
패키지 ID: com.unity.splines (버전 2.8.x, Unity 6 기준)
```

### 2. 기본 컴포넌트

| 컴포넌트 | 역할 |
|----------|------|
| `SplineContainer` | 스플라인 데이터를 보유하는 오브젝트 (경로 에디터에서 직접 편집) |
| `SplineAnimate` | 오브젝트를 스플라인을 따라 자동 이동시키는 컴포넌트 |
| `SplineInstantiate` | 스플라인을 따라 프리팹을 등간격으로 배치 (울타리, 담, 장식에 유용) |
| `SplineExtrude` | 스플라인을 따라 메시를 돌출시켜 경로 메시 생성 |

### 3. SplineAnimate로 적 순찰 경로

```csharp
using Unity.Mathematics;
using UnityEngine.Splines;

[RequireComponent(typeof(SplineAnimate))]
public class SplinePatrol : MonoBehaviour
{
    [SerializeField] SplineAnimate splineAnimate;
    [SerializeField] float speed = 3f;
    [SerializeField] bool pingPong = true;

    void OnEnable()
    {
        splineAnimate.PlaybackMode = pingPong
            ? SplineAnimate.LoopMode.PingPong
            : SplineAnimate.LoopMode.Loop;
        splineAnimate.Duration = CalculateDuration();
        splineAnimate.Play();
    }

    float CalculateDuration()
    {
        // SplineContainer.CalculateLength()로 실제 경로 길이 → 속도로 나눔
        float length = splineAnimate.Container.CalculateLength();
        return length / speed;
    }

    public void Pause() => splineAnimate.Pause();
    public void Resume() => splineAnimate.Play();
}
```

### 4. 코드로 경로 위 위치 직접 계산

SplineAnimate 대신 원하는 타이밍에 직접 위치를 구할 때:

```csharp
using Unity.Mathematics;
using UnityEngine.Splines;

public class SplineFollower : MonoBehaviour
{
    [SerializeField] SplineContainer path;
    float t = 0f; // 0~1: 경로 상 비율

    void Update()
    {
        t += Time.deltaTime * speed / path.CalculateLength();
        t = Mathf.Repeat(t, 1f); // 루프

        // 경로 위 위치·방향 계산
        path.Evaluate(t, out float3 pos, out float3 tangent, out float3 up);
        transform.position = pos;

        // 2D 탑다운에서는 tangent.xy로 朝向 설정
        if (tangent.sqrMagnitude > 0.001f)
            transform.right = new Vector2(tangent.x, tangent.y);
    }
}
```

### 5. 스플라인 Knot 종류 (에디터)

| 종류 | 특성 |
|------|------|
| Broken (Bézier) | 양쪽 핸들 독립 조절 — 가장 자유로움 |
| Mirrored | 양쪽 핸들이 대칭 — 자연스러운 S곡선 |
| Continuous | 방향만 맞춤, 길이 독립 |
| Linear | 꺾인 직선 경로 |

### 6. 런타임에 Knot 동적 추가

```csharp
var spline = splineContainer.Spline;
spline.Add(new BezierKnot(new float3(x, y, 0)), TangentMode.AutoSmooth);
```

---

## OnionCat 적용 포인트

### A. 원거리 적 순찰 경로

현재 원거리 적은 단순 위치 추적 AI.  
특정 방 테마(마을·등대 복도)에서 **정해진 경로를 왔다 갔다 하는 순찰 적**을 만들 때:

```
방 씬에 SplineContainer "EnemyPatrolPath" 배치
→ 원거리 적 프리팹에 SplinePatrol 컴포넌트 연결
→ 플레이어 발견 시 Pause() → 추적 AI로 전환 → 복귀 시 Resume()
```

### B. 보스 이동 패턴 경로

`ShadowWitch` 보스의 2페이즈 이동을 직선이 아닌 호/나선으로:

```
씬에 패턴용 SplineContainer 여러 개 (Phase1Path, Phase2Path)
→ 페이즈 전환 시 SplineFollower.path를 교체
→ 텔레그래프(노란 궤적 선) = SplineInstantiate로 경고 선 프리팹 순간 배치 → 1초 뒤 제거
```

### C. 씨앗 탄 호 궤적 (Arc Projectile)

현재 `Arc_Trajectory_Projectile_System.md`가 베지어 직접 계산을 사용하지만,  
씬 에디터에서 조정하기 어려움. 대안:

```
탄 발사 시 런타임으로 SplineContainer 생성
→ 시작점, 중간 꼭짓점(포물선 고점), 끝점으로 3-knot 스플라인
→ SplineFollower로 이동 → 목표 도달 시 Destroy
```

### D. 카메라 마을 패닝

마을 진입 연출에서 카메라가 특정 경로를 한 번 훑고 고정되는 효과:

```
CinemachineSplineCart + SplineAnimate (Once 모드)
→ PlayOnce 후 자동으로 멈춤 → Cinemachine 일반 Follow로 복귀
```

### E. RoomShapeBuilder 연동

현재 곡선 외곽 방의 외곽선 계산이 자체 커브 로직.  
장기적으로 SplineContainer로 방 외곽선을 정의하면  
에디터에서 작가가 직관적으로 방 모양 조정 가능.

---

## 참고 링크

- [Unity 공식 Splines 문서](https://docs.unity3d.com/Packages/com.unity.splines@2.8/manual/index.html)
- [Unity 블로그: Building better paths with Splines in 2022.2](https://unity.com/en/blog/engine-platform/building-better-paths-with-splines-in-2022-2)
- [Unity Learn: Create dynamic enemies](https://learn.unity.com/tutorial/create-dynamic-enemies)
- [Asset Store: Swarm Move with Splines](https://assetstore.unity.com/packages/tools/behavior-ai/swarm-move-with-splines-304746)
