# 환경 스토리텔링 — 비주얼 내러티브 설계

리서치 날짜: 2026-11-29

## 개요

환경 스토리텔링(Environmental Storytelling)은 대사나 컷씬 없이 **공간, 오브젝트, 조명, 적 배치** 만으로 이야기를 전달하는 기법이다.

OnionCat 맥락: "그려진 방(Painted Rooms)" 으로 전환하면서 각 스테이지 테마가 단순한 배경이 아니라 세계관을 말해주는 무대가 될 수 있다. 텍스트 없이도 "왜 이 고양이와 양파가 여기 있는지"가 느껴지게 하는 것이 목표.

## 핵심 기법

### 1. 소품 계층화 (Prop Layering)

장소가 "쓰였던 흔적"을 만든다.

```
신선한 흔적     → 살아있는 장소 느낌  (불이 켜진 등불, 반쯤 먹은 음식)
낡은 흔적       → 과거 사건 암시       (뒤집힌 의자, 깨진 창문)
모순된 조합     → 긴장감·수수께끼      (어린이 장난감 옆 무기)
```

OnionCat 적용: 밀밭 방에 "뽑히다 만 작물", "도망간 발자국 타일" → 적이 이미 황폐화한 흔적을 그림에 담으면 대사 없이 긴박감 전달.

### 2. 카메라 프레이밍 (Framing)

플레이어가 먼저 볼 것을 디자인이 유도한다.

- **진입점 뒤 열린 공간**: 문을 통과하는 순간 큰 위협이 보이도록 적 배치
- **높낮이 대비**: 먼 배경(하늘, 성벽)이 보이도록 → 세계가 크다는 느낌
- **밝은 오브젝트 먼저**: 조명이 목표물 쪽을 비추면 플레이어는 자연스럽게 그쪽으로 이동

OnionCat 적용: `PaintedRoomView.WalkIn` 입구 걸어 들어오기 → 처음 화면에 보이는 것이 그 방의 "첫 인상". 중요한 적이나 보물을 입구 반대쪽 조명 아래 배치.

### 3. 반복과 위반 (Pattern and Break)

규칙을 세우고 깨뜨려 의미를 만든다.

```
① 1~3방: 초록 슬라임이 항상 왼쪽에서 등장 → 패턴 학습
② 4방: 오른쪽에서 등장 → 긴장, "뭔가 달라"
③ 보스방: 사방에서 → 위기감 최고조
```

OnionCat 적용: 스테이지 초반 방들에 작은 반복 요소(같은 소품, 같은 적 배치)를 넣고, 보스방 전 방에서 그 패턴을 의도적으로 깨면 말없이 "무언가 달라졌다"는 신호가 된다.

### 4. 로그라이크에서의 환경 스토리텔링

로그라이크는 반복 플레이가 전제이므로 고정된 비주얼 단서는 "이미 알아" 무감각해진다.

**해결책:**
- **스테이지 단위 고정** + **방 단위 무작위**: 스테이지 테마(밀밭, 등대)의 큰 이야기는 고정, 개별 방의 소품 배치·적 조합은 매판 다르게
- **진행 반영**: `MetaProgress.Chapter`가 올라가면 같은 밀밭이지만 소품이 더 황폐해지는 비주얼 변화
- **플레이어가 채우는 여백**: 애매한 단서(부서진 화분 → "누가 화분을 깼나?")는 플레이어가 직접 의미를 부여하게 → Hades, Returnal이 쓰는 방법

### 5. 색·조명으로 이야기하기

| 색 | 감정/의미 | OnionCat 사용 예 |
|---|---|---|
| 따뜻한 노랑 | 안전, 집, 출발점 | 농장(시작 마을) 전역 조명 |
| 차가운 파랑 | 위험, 미지, 깊음 | 등대탑 스테이지 |
| 붉은 오렌지 | 긴장, 전투, 위협 | 보스 직전 방 조명 살짝 붉게 |
| 보라·어두운 초록 | 부패, 비밀, 마법 | 그림자 마녀 도메인 |

`AtmosphereSettings.asset` 스테이지별 전역 조명 색이 이미 이 역할을 한다.

## Unity 구현 방법

```csharp
// 방 입장 시 환경 단서 소품 무작위 선택 (기존 RoomDecor와 결합)
public class EnvironmentNarrative : MonoBehaviour
{
    [SerializeField] StoryPropSet[] storyProps; // 스테이지별 단서 세트
    
    public void Apply(StageTheme theme, int chapter)
    {
        // 챕터에 따라 "황폐도" 증가
        float decay = Mathf.Clamp01(chapter / 4f);
        var set = storyProps[(int)theme];
        
        // 소품 배치: RoomDecor.Scatter와 같은 패턴, 충돌체 피함
        foreach (var slot in set.slots)
        {
            var prop = decay > 0.5f ? slot.decayedVersion : slot.freshVersion;
            if (prop != null)
                Instantiate(prop, slot.position, Quaternion.identity);
        }
    }
}
```

**실용 접근 (그려진 방):** 그려진 방의 `room.json`에 소품 배치를 고정으로 담아두는 것이 가장 단순하고 아티스트가 직접 이야기를 넣을 수 있다. 코드보다 그림으로 환경 이야기를 전달하는 것이 픽셀아트 게임에 더 자연스럽다.

## OnionCat 적용 포인트

1. **그려진 방 아트 요청 체크리스트 추가**: `Guides/art_requests.md`의 R번호 요청에 "이 방이 말해줄 한 가지 환경 단서" 항목을 넣어 아티스트가 의식적으로 이야기를 그림에 담도록
2. **챕터별 스테이지 비주얼 변화**: `MetaProgress.Chapter` 1→4에 따라 같은 밀밭 스테이지의 조명 색이나 소품 버전이 달라지면 "세계가 나빠지고 있다"를 말 없이 전달
3. **보스방 입구 구분**: 보스방 직전 방의 소품을 "경고 단서"로 — 뼈, 발톱 자국, 꺼진 등불. `PaintedRoom`의 `isBoss` 플래그 활용
4. **등대탑 반전 복선**: 반전 전 그림자 마녀 도메인 방에 "부서진 화분"이나 "작물 씨앗" 같은 단서를 미리 심어두면 반전 후 재플레이 시 "아, 그게 복선이었구나" 체험

## 참고 링크

- [Game Developer — 환경 스토리텔링 쓰기](https://gamedeveloper.com/design/writings-on-the-wall-sharing-accessible-narratives-through-environmental-design)
- [GameDesignSkills — 환경 스토리텔링 개요](https://gamedesignskills.com/game-design/environmental-storytelling/)
- [Game Developer — 아트 주도 스토리 (Absolum)](https://www.gamedeveloper.com/design/what-happens-when-story-serves-art-direction-in-absolum---narrative-notebook-2)
- [Kill Screen — 로그라이크 스토리텔링의 매력](https://www.killscreen.com/irresistible-appeal-roguelike-storytelling/)
- [GamesRadar — 환경 스토리텔링 잘된 예/잘못된 예](https://www.gamesradar.com/uk/dishonored-got-it-right-order-got-it-wrong-best-and-worst-environmental-storytelling)
