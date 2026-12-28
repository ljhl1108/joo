# AnimationCurve 기반 수치 곡선 튜닝

리서치 날짜: 2026-12-28

## 개요
`AnimationCurve`는 인스펙터에서 그래프로 편집되는 값 → 값 함수. 코드의 `if/else`나 수식 대신 **곡선 하나**로 대쉬 가속, 넉백 감쇠, 스테이지별 난이도 배율, 히트스톱 세기, 보상 확률 변화를 조절한다. 초보 개발자도 플레이 중에 곡선을 끌어 즉시 결과를 보므로 감(感) 튜닝에 적합. OnionCat은 `HitFeelSettings.asset`, `RunTuning.asset`이 이미 있어 곡선 필드만 추가하면 된다.

## Unity 구현 방법
```csharp
[CreateAssetMenu] public class DashSettings : ScriptableObject {
    public float duration = 0.18f, distance = 3f;
    public AnimationCurve speedOverTime = AnimationCurve.EaseInOut(0,1,1,0.2f); // x:0~1 진행도
}
// 사용: 진행도 t(0~1)에 따른 속도
float t = elapsed / s.duration;
float v = s.distance / s.duration * s.speedOverTime.Evaluate(t);
rb.linearVelocity = dir * v;
```
- x축을 항상 **0~1로 정규화**하면 지속시간을 바꿔도 곡선 모양 유지.
- 난이도: `float mult = curve.Evaluate(roomIndex / (float)totalRooms);`
- 적분이 1이 아니면 이동 거리가 달라지므로, 총 거리가 중요하면 곡선 평균으로 나눠 보정(또는 `distance`를 곡선 적분으로 계산해 캐시).
- 매 프레임 `Evaluate`는 가볍지만, 자주 쓰는 곡선은 `float[]` 룩업 테이블(예: 64칸)로 미리 구워 두면 GC·분기 걱정 없음.
- 색 변화에는 `Gradient`가 같은 방식.
- 곡선 편집 팁: 키프레임 접선을 `Linear`/`Constant`로 바꾸면 단계형 값도 표현 가능. 코드로 만들 땐 `AnimationCurve.Linear`, `EaseInOut` 사용.

## OnionCat 적용 포인트
- **대쉬 충전식(`Dash_Default`)**: 이동 속도를 곡선으로 → 시작 폭발·끝 감속, 무적 구간은 곡선 진행도 구간으로 지정.
- **`EnemyBase.Launch` 날려보내기**: 감속 곡선으로 벽꽝 직전 속도를 안정적으로 읽어 `WallCrash` 피해를 속도 비례로.
- **히트스톱·화면 흔들림**: `HitFeelSettings`에 "피해량→정지 시간" 곡선 하나로 약타·강타 일괄 조절 (`06_FeelParameters.md`에 한 줄 추가 필수).
- **스테이지 난이도**: `RunTuning`의 방 인덱스 → 적 체력·수 배율 곡선.
- **야성 게이지 보상 곡선**: 게이지 비율 → 특수 공격 위력.
- 주의: 기본값을 코드에서 바꿔도 저장된 에셋 값이 우선 — 곡선도 에셋을 직접 수정.

## 참고 링크
- AnimationCurve 매뉴얼: https://docs.unity3d.com/ScriptReference/AnimationCurve.html
- Gradient: https://docs.unity3d.com/ScriptReference/Gradient.html
- Easing 곡선 모음: https://easings.net/
