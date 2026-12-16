# 로어 파편 수집 시스템 (Lore Fragment Collection)

리서치 날짜: 2026-12-16

## 개요

여러 판을 플레이하면서 이야기 조각을 하나씩 모아 세계관을 점진적으로 드러내는 시스템. Hades의 "대화 반복·조금씩 달라지는 NPC 대사", Hollow Knight의 "나르는 말들", Returnal의 "오디오 로그"가 대표적. 완성도 있는 싱글런 없이도 이야기를 충분히 전달할 수 있음.

## 왜 로그라이트에 맞는가

- 판마다 클리어를 못 해도 **이야기 발견의 성취감** 제공
- 같은 방·같은 적이 반복되도 "이번엔 뭔가 새 대사가 나올까?"로 재방문 동기 생성
- 스토리를 "한 번에 보여주는" 컷씬 없이도 풍부한 세계관 전달 가능

## 시스템 구성 요소

### 1. 파편 데이터 (`LoreFragment`)
```csharp
[CreateAssetMenu]
public class LoreFragment : ScriptableObject
{
    public string id;          // 고유 ID (예: "book_001")
    public string title;       // 갤러리에 표시될 제목
    [TextArea] public string text;   // 본문 (한글)
    public Sprite icon;        // 갤러리 아이콘
    public int chapterRequired; // 해금 조건: MetaProgress.Chapter >= n
    public LoreTag tag;        // Book / Enemy / Place / Secret
}

public enum LoreTag { Book, Enemy, Place, Item, Secret }
```

### 2. 수집 상태 (`MetaProgress` 연동)
```csharp
// MetaProgress.cs 내 추가
[Serializable]
public class LoreState
{
    public HashSet<string> collected = new();
    public bool Has(string id) => collected.Contains(id);
    public bool Collect(string id) {
        if (collected.Add(id)) { /* save */ return true; }
        return false; // 중복
    }
}
```

### 3. 발견 트리거 (`LoreTrigger` 컴포넌트)
```csharp
public class LoreTrigger : MonoBehaviour
{
    [SerializeField] LoreFragment fragment;
    [SerializeField] TriggerCondition condition; // OnRoomEnter / OnEnemyKill / OnInteract

    void OnTriggerEnter2D(Collider2D col) {
        if (!col.CompareTag("Player")) return;
        if (MetaProgress.Lore.Has(fragment.id)) return;
        if (MetaProgress.Lore.Collect(fragment.id))
            LoreUI.ShowUnlock(fragment);
    }
}
```

### 4. 발견 연출 (`LoreUI`)
- **짧은 토스트**: 화면 하단에 "파편 발견: 낡은 책 — {title}" 2초 표시
- **세계관 훼손 최소화**: 전투 중 발견 시 큐에 쌓았다가 방 클리어 후 표시
- **갤러리 뱃지**: 메인 메뉴 / 판 사이 화면에 미수집 파편 수 뱃지

### 5. 갤러리 화면 (`LoreGalleryScreen`)
```
[낡은 책] ████░░░░░  4 / 10
[적 로어]  ██░░░░░░░  2 / 8
[장소]     ███░░░░░░  3 / 6
[비밀]     ?????????  ? / ?
```
- 미수집은 아이콘 잠금 표시 (내용 없이 "???" 또는 흰 실루엣)
- 비밀 태그: 개수조차 모름 → 발견 전까지 "???"
- 클릭 시 본문 표시 + 발견 위치 힌트 (선택)

---

## Unity 구현 단계

1. `LoreFragment` ScriptableObject 에셋 생성 (`Assets/Data/Lore/`)
2. `MetaProgress`에 `LoreState` 필드 추가 + JSON 직렬화
3. `LoreTrigger` 컴포넌트를 방·보스·특수 오브젝트에 붙이기
4. `LoreUI` 토스트 UI (기존 `Dialogue` 말풍선 재활용 가능)
5. 갤러리 화면은 `GreenhouseScreen`과 같은 패턴으로 구현

---

## OnionCat 적용 포인트

### 콘텐츠 아이디어
| 태그 | 예시 파편 |
|------|----------|
| Book | "낡은 책이 그 시절을 회상한다 — 화분에 처음 양파를 심었던 봄." |
| Enemy | "슬라임은 원래 농장 길에서 버려진 씨앗이 굳어진 것이라는 소문이 있다." |
| Place | "등대탑 꼭대기에서는 작물의 빛이 모여 오로라처럼 보인다고 한다." |
| Item | "이 삼지창은 꽃집 주인이 만들었다. 이름이 뭔지는 모른다." |
| Secret | (그리모/마녀 반전 관련 — 발견 전까지 완전 잠금) |

### MetaProgress 연동
OnionCat의 `MetaProgress`는 이미 `fragmentsEarned` 필드가 있음:
- 이를 `LoreState.collected`와 별도 관리 (퀘스트 파편 ≠ 로어 파편)
- 로어 갤러리는 온실 화면 탭으로 추가 가능

### 발견 타이밍 설계
- 각 방 첫 방문 시 1개 (방 테마/용도 설명)
- 보스 처치 후 1개 (해당 보스의 출신/역할)
- 비밀 방 진입 시 1개
- 판 N회 플레이 후 (MetaProgress.Chapter 조건) 잠금 해제 파편

---

## 참고 링크
- Hades 대화 시스템 분석: 검색 "Hades 2018 narrative design Greg Kasavin GDC"
- Returnal 환경 스토리텔링: 검색 "Returnal environmental storytelling lore"
- Unity ScriptableObject for Lore: https://docs.unity3d.com/Manual/class-ScriptableObject.html
