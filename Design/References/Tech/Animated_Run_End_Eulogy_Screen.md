# 애니메이션 런 종료 추모 화면 (Animated Run End Eulogy Screen)

리서치 날짜: 2026-12-02

## 개요

단순 통계 나열 대신, 플레이어가 방금 겪은 런의 하이라이트·아이러니·극적인 순간을 **이야기처럼** 보여주는 런 종료 화면.
Hades의 "자네 오늘도 날 실망시키지 않는군" 셰이드 대사, Dead Cells의 "사망 원인 카드", FTL의 함선 항해 기록처럼 — 단순 숫자 화면보다 훨씬 강한 감정적 마무리를 제공한다.

OnionCat에서: 고양이와 양파가 쓰러진 뒤 `낡은 책`이 한 마디 하고, 이번 런의 하이라이트 카드 3~4장이 한 장씩 나타나는 형태.

## Unity 구현 방법

### 1. 런 데이터 수집 (런 중 실시간)

```csharp
// RunData에 추가할 "추모 소재" 집계
public class RunEulogyData {
    public int roomsCleared;
    public int enemiesKilled;
    public int coopComboMax;
    public int jointUltimates;
    public int nearDeaths;              // HP < 20% 순간 수
    public string killerEnemyName;      // 최후를 맞이한 적
    public string lastRoomName;
    public List<string> itemsObtained;
    public int seedsFired;
    public float runTimeSeconds;
    public GearItem mostUsedGear;       // 발동 횟수 최다 장비
}
```

`GameManager.OnStateChanged`에서 `Defeat`·`Victory` 전환 시 `RunEulogyData`를 완성.

### 2. 화면 구조

```
[ 페이드 인 ]
  ┌──────────────────────────────────┐
  │  낡은 책 말풍선                  │
  │  "오늘은 여기까지구나, 새벽아."  │
  └──────────────────────────────────┘
  
  [ 카드 1 슬라이드 인 ]  → [ 카드 2 ] → [ 카드 3 ] ...
  
  ┌──────────────────────────────────┐
  │   [ 다시 도전 ]   [ 메인 메뉴 ] │
  └──────────────────────────────────┘
```

### 3. 카드 콘텐츠 선택 알고리즘

```csharp
public class EulogyCardSelector {
    // 가장 "이야기가 되는" 카드 3~4장 선택
    public List<EulogyCard> SelectCards(RunEulogyData data) {
        var candidates = new List<EulogyCard>();

        // 항상 포함: 사망 원인 (있으면)
        if (data.killerEnemyName != null)
            candidates.Add(new EulogyCard(CardType.KilledBy, data));

        // 조건부: 협동 하이라이트
        if (data.coopComboMax >= 10)
            candidates.Add(new EulogyCard(CardType.CoopRecord, data));

        // 조건부: 아슬아슬한 생존
        if (data.nearDeaths >= 2)
            candidates.Add(new EulogyCard(CardType.SurvivedNearDeath, data));

        // 조건부: 획득 아이템 하이라이트 (장비 2개 이상일 때)
        if (data.itemsObtained.Count >= 2)
            candidates.Add(new EulogyCard(CardType.ItemHighlight, data));

        // 항상 포함: 총 처치 수 + 클리어 방 수
        candidates.Add(new EulogyCard(CardType.RunSummary, data));

        // 최대 4장
        return candidates.Take(4).ToList();
    }
}
```

### 4. 카드 애니메이션 (DOTween 활용)

```csharp
public class EulogyCardUI : MonoBehaviour {
    public void AnimateIn(float delay) {
        // 오른쪽에서 슬라이드 + 페이드 인
        var rt = GetComponent<RectTransform>();
        rt.anchoredPosition = new Vector2(300f, rt.anchoredPosition.y);
        var cg = GetComponent<CanvasGroup>();
        cg.alpha = 0f;

        DOTween.Sequence()
            .AppendInterval(delay)
            .Append(rt.DOAnchorPosX(0f, 0.4f).SetEase(Ease.OutBack))
            .Join(cg.DOFade(1f, 0.3f));
    }
}
```

각 카드가 0.5초 간격으로 순서대로 등장.

### 5. 낡은 책 대사 선택

```csharp
// StoryLines.cs에 추가
public static string GetEulogyLine(RunEulogyData data) {
    if (data.roomsCleared == 0)
        return "첫 걸음도 쉽지 않구나. 처음부터 그러려니.";
    if (data.killerEnemyName == "Shadow Witch Boss")
        return "그 아이를 아직 이해하지 못했군. 다음엔 조금 더 귀를 기울여 보거라.";
    if (data.nearDeaths >= 3)
        return "몇 번이나 아슬아슬했군. 그만큼 버텼다는 뜻이기도 하지.";
    if (data.coopComboMax >= 15)
        return "둘이서 꽤 잘 맞았는데... 아쉽게도 여기서 끝이구나.";
    if (data.roomsCleared >= 10)
        return "멀리까지 갔다. 이 길이 익숙해질 때쯤엔 끝이 보이겠지.";
    return "오늘은 여기까지구나, 새벽아."; // 기본값
}
```

### 6. 승리 vs 패배 분기

```csharp
public class RunEndPresenter : MonoBehaviour {
    public void Present(RunEulogyData data, bool isVictory) {
        if (isVictory) {
            // 승리: 더 밝은 조명, "축하" 카드 먼저
            SetAtmosphere(Color.white, 1.2f);
            ShowVictoryHeader();
        } else {
            // 패배: 어두운 조명, 책이 먼저 말함
            SetAtmosphere(Color.gray * 0.7f, 0.8f);
            ShowBookDialogue(GetEulogyLine(data));
        }
        StartCoroutine(ShowCardsSequentially(eulogyCards));
    }
}
```

### 7. 입력 처리: 스킵 가능하게

```csharp
private IEnumerator ShowCardsSequentially(List<EulogyCardUI> cards) {
    foreach (var card in cards) {
        card.AnimateIn(_cardDelay);
        _cardDelay += 0.5f;
        // 클릭/버튼 으로 나머지 즉시 표시
        yield return new WaitUntil(() => _cardDelay > 0 || _skipRequested);
        if (_skipRequested) { ShowAllCardsInstant(cards); break; }
    }
    ShowButtons();
}
```

## OnionCat 적용 포인트

### A. 최소 구현 버전 (1일 작업)
1. `GameManager`에 `EulogyData` 필드 추가 — 런 중 집계
2. `GameOver_Screen`에 카드 3장 슬라이드 인 (DOTween)
3. 책 대사 5~6줄 (상황별)
4. "다시 도전" / "메인 메뉴" 버튼

### B. 협동 하이라이트 카드
"이번 런 최장 협동 콤보: 18연타" — 두 플레이어 모두에게 성취감 제공.
`RunData.coopComboMax`는 `CoopCombo.cs`에서 집계 중이므로 연결만 하면 됨.

### C. 그림 카드 vs 텍스트 카드
- 텍스트 카드: 빠르고 구현 간단 (MVP)
- 나중에: 카드에 작은 픽셀아트 일러스트 (사망한 적 스프라이트 등) 추가

### D. MetaProgress와 연결
특별히 좋은 기록 (최장 콤보, 처음 클리어 등)은 `MetaProgress`에 저장.
런 종료 화면에서 "신기록!" 배지 표시 가능.

### E. 첫 클리어 연출
3장 보스(`ShadowWitch`) 첫 처치 후 → 반전 장면 대사로 직접 연결.
이 경우 일반 추모 화면 없이 `StoryLines`의 반전 대사 시퀀스로 대체.

## 참고 링크

- Hades Run End Presentation 분석: https://www.youtube.com/watch?v=reXlzHKvLFY
- DOTween 공식: http://dotween.demigiant.com/documentation.php
- Unity CanvasGroup 애니메이션: https://docs.unity3d.com/ScriptReference/CanvasGroup.html
- Dead Cells 사망 화면 디자인 분석: https://www.gamedeveloper.com/design/the-art-of-dying-in-dead-cells
- FTL 항해 기록 UI 사례: https://ftlgame.com/
