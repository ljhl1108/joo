# 비대칭 협동의 공유 자원 경제 설계

리서치 날짜: 2026-12-16

## 개요

두 플레이어가 서로 다른 역할을 맡으면서 하나의 자원 풀을 공유할 때 발생하는 설계 문제들. OnionCat에서 씨앗(Seeds)은 고양이의 던지기 탄약이자 양파의 필드 배치 소모품 — 두 플레이어가 경쟁하고 협력하는 핵심 경제 단위다.

## 핵심 문제들

### 1. 비대칭 소비 불균형
역할이 다르면 자연히 소비 패턴이 다름:
- 한 플레이어가 더 자주, 더 많이 쓰는 경향 → 상대가 "자원 고갈"에 답답함
- "내가 왜 아껴야 해?" vs "더 써서 도움 될 텐데" 충돌

### 2. 무임승차(Free Rider) 현상
협동 게임에서 한 플레이어가 더 많이 획득·관리하면 다른 플레이어는 수동적이 됨.

### 3. 커뮤니케이션 비용
"씨앗 얼마 남았어?"를 매번 말해야 하면 협동의 흐름이 끊김.

---

## 설계 원칙

### 원칙 1: 역할 소비 차이를 용인하되, 보완 메커니즘 추가
"양파가 더 많이 쓰면 고양이가 보충해 주는" 순환 구조:
```
고양이 근접 처치 → 씨앗 드롭
양파 필드 배치 → 씨앗 소비
고양이 던지기 → 씨앗 소비
양파 패링 성공 → 씨앗 소량 회복 (보상)
```
서로의 플레이가 서로의 자원을 보충하는 구조 → "우리가 같이해야 돌아간다" 체감

### 원칙 2: 풀 크기는 넉넉하게, 위기 순간을 명확하게
```
정상 상태: 씨앗 20~40개 → 여유로운 플레이
위기 상태: 씨앗 5개 이하 → HUD 경고 + 사운드 큐
고갈 상태: 씨앗 0 → 양파 주요 스킬 불가, 고양이 던지기 불가
```
위기를 경험으로 만들되, 고갈이 "불가능한 상황"으로 가지 않게.

### 원칙 3: 획득·소비를 양쪽 플레이어 모두 볼 수 있게
단일 HUD에 씨앗 수 항상 표시. 소비 시 아이콘 소진 애니메이션.

### 원칙 4: 소비 단위를 확실하게 차별화
```
고양이 던지기: 씨앗 1개 (빠른 소비, 작은 단위)
양파 필드 배치: 씨앗 2~3개 (큰 단위, 전략적)
```
두 소비 패턴이 충돌하지 않는 구간을 설계에서 미리 계산.

---

## Unity 구현 방법

### SharedResource ScriptableObject
```csharp
[CreateAssetMenu]
public class SharedResource : ScriptableObject
{
    public int current;
    public int max;
    public UnityEvent<int> OnChanged; // HUD 갱신용

    public bool TrySpend(int amount)
    {
        if (current < amount) return false;
        current -= amount;
        OnChanged?.Invoke(current);
        return true;
    }

    public void Add(int amount)
    {
        current = Mathf.Min(current + amount, max);
        OnChanged?.Invoke(current);
    }
}
```

### RunData 연동 (OnionCat 현재 구조)
```csharp
// RunData.cs 내
public int Seeds => seeds;
private int seeds;

public bool SpendSeed(int n) {
    if (seeds < n) return false;
    seeds -= n;
    GameEvents.SeedsChanged.Invoke(seeds);
    return true;
}
public void AddSeed(int n) {
    seeds += n;
    GameEvents.SeedsChanged.Invoke(seeds);
}
```

### HUD 연동
- `GameEvents.SeedsChanged` 구독 → `SeedCounter` UI 업데이트
- 5개 이하: 텍스트 색상 → 빨강 + 깜빡임 코루틴
- 소비 시: 짧은 −N 플로팅 텍스트

### 경제 수치 가이드라인 (밸런싱 출발점)
| 항목 | 초기값 |
|------|--------|
| 방 시작 보유량 | 20 |
| 최대 보유량 | 40 |
| 적 처치 드롭 | 1~2 (보통), 3~5 (엘리트) |
| 고양이 던지기 소비 | 1 |
| 양파 씨앗 발사 | 0 (무제한, 메인 공격) |
| 양파 필드 소품 배치 | 2~3 |
| 패링 성공 보상 | 1 |

> 양파 씨앗 발사 자체는 무제한으로 두는 것이 좋음 — 이미 조준·타이밍 비용이 있으므로 추가 소비는 과부하.

---

## OnionCat 적용 포인트

### 현재 씨앗 경제 확인
CLAUDE.md: `RunData.Seeds` 가 공유 자원. `SpendSeed` 패턴은 이미 구현됨.

### 추가 적용 제안
1. **씨앗 드롭 비주얼**: 적 처치 시 씨앗이 고양이 쪽으로 살짝 날아가는 애니메이션 (자기력 흡수처럼)
2. **획득 큐**: 씨앗 획득 시 HUD에 "+2" 플로팅 (고갈 경고보다 획득 피드백이 더 중요)
3. **방 클리어 보너스**: 적 전멸 → 보너스 씨앗 드롭 (파이트 완료 느낌)
4. **긴급 충전**: 아이템 중 "씨앗 보충 아이템" 1~2종 추가 (특수 상황 대비)

---

## 참고 링크
- Hades 자원 경제 분석: 검색 "Hades darkness obols economy design"
- "Economy Design in Action Games" GDC 발표 검색
- Unity ScriptableObject Event Architecture: https://unity.com/how-to/architect-game-code-scriptable-objects
