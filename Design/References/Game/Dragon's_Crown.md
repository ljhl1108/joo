# Dragon's Crown

리서치 날짜: 2026-12-01

## 기본 정보

- **개발/퍼블리셔**: Vanillaware / Atlus (2013, PS3·PS Vita → PS4 2017)
- **공식 사이트**: https://www.atlus.com/dragonscrown/
- **Steam**: 미출시 (콘솔 독점 → PS Store)
- **장르**: 2D 사이드스크롤 Beat-em-up / 액션 RPG
- **플레이어**: 최대 4인 온·오프라인 협동

---

## 핵심 메카닉

### 6개 캐릭터 클래스
| 클래스 | 역할 | 특징 |
|--------|------|------|
| Fighter | 근접 탱크 | 방패 막기, 무기 다양성 |
| Dwarf | 근접 돌격 | 잡기/던지기, 엄청난 힘 |
| Amazon | 근접 DPS | 도끼 연타, 가장 빠른 근접 |
| Elf | 원거리 | 활·함정 설치, 하이 스킬캡 |
| Sorceress | 마법 | 소환·변신, 이동 불편 |
| Wizard | 마법 | 광역 폭발, 이동 불편 |

### 루트 시스템 (Diablo-like)
- 무기·방어구에 **랜덤 접두사·접미사** (`Flaming Sword of Defense` 등)
- 같은 슬롯도 종류가 수백 개 → 최고 조합 추구
- 마법사 가방(`Bag`)에 들고 다니는 임시 아이템 / 정식 장비는 마을에서 감정·강화
- **Blacksmith**: 아이템 강화·해체 (해체 시 소재)
- **Church**: 함께 죽은 뼈다귀 → NPC로 부활 (일종의 허용 사망 시스템)

### 던전 구조
- 9개 던전 → 각각 Normal·Hard·Inferno 세 단계
- 한 회차 = 한 던전 클리어 (런이 아니라 선택형 반복)
- 던전 안에 **숨은 길·함정·비밀 방** — 탐험 보상
- 클리어 후 마을 귀환 → 쇼핑·강화·다음 선택

### 협동 디자인
- 역할 분담이 자연스럽게 발생 (탱크-딜러-서포터 조합)
- **공유 음식 아이템**: 필드에 나온 먹이를 한 명이 먹으면 전체 HP 회복
- 화면 안에 함께 있어야 진행 (너무 멀리 가면 다른 플레이어가 끌려감)
- 부활: 죽어서 뼈 상태 → 다른 플레이어가 부활 버튼 → 체력 소량으로 재참전

### 기타 시스템
- **룬 시스템**: 던전에서 모은 룬 조각 → 주문 조합 (Sorceress·Wizard 전용)
- **스킬 포인트**: 레벨업 시 소비 → 패시브·액티브 강화
- **NPC 뼈**: 필드에서 발견한 뼈를 세이프티로 가져가면 교회에서 조각상 부활 → 임시 AI 파티원

---

## OnionCat 적용 포인트

### 1. 루트 접두사·접미사 시스템
Dragon's Crown은 "Flaming Shield of Aegis"처럼 무작위 접두사·접미사로 아이템 조합 수를 폭발적으로 늘린다. OnionCat은 현재 고정 효과 1개짜리 `GearItem` 163종 → **여기에 접두 보너스(stat modifier) + 접미 효과(gear effect)를 조합**하면 적은 에셋으로 체감 다양성을 10배로 늘릴 수 있다.  
구현: `GearItem`에 `GearPrefix`·`GearSuffix` ScriptableObject 필드 추가, `RunData.RecomputeGear`에서 반영.

### 2. 역할 분담에서 오는 자연스러운 협동
고양이(근접)와 작물(원거리)의 역할이 이미 나뉘어 있지만, Dragon's Crown처럼 **각 역할이 상대방 없이는 취약한 상황**을 더 명시적으로 만들면 협동 의존도가 오른다. 예: 근접전 중 고양이가 쓰러지면 작물은 무방비 → 역할 의존 체감 강화.

### 3. 비밀 방·숨은 길 → 탐험 보상
Dragon's Crown 던전 안의 숨은 루트는 선택적 탐험 욕구를 만든다. OnionCat의 그려진 방(`PaintedRoom`)에 **배경에 숨겨진 상호작용 지점**(벽 균열, 어두운 통로)을 만들어 보너스 씨앗/장비를 숨기면 방 구석구석을 살피는 재미가 생긴다.

### 4. 공유 소모품 풀
Dragon's Crown의 "음식을 먹으면 전체 회복" 패턴은 **공유 체력 게임에서 아이템 소비를 협의하게 만드는** 간단하고 효과적인 디자인. OnionCat 가방 아이템에도 적용 가능 (지금은 HP 회복 가방이 있지만 "누가 쓸지" 대화 유도는 미약).

### 5. 마을 허브 → 보급 루프
런 사이 마을(언덕 위 농장·등대 입구 등)에 Dragon's Crown의 Blacksmith·Church처럼 역할이 다른 NPC를 두면 허브 체류 이유가 다양해진다. 현재 `Spot(role)` 시스템에 "불꽃 대장장이" (장비 소량 강화) 같은 슬롯을 추가하는 것도 고려할 만하다.

---

## 참고 링크

- [Fandom Wiki](https://dragonscrown.fandom.com/wiki/Dragon%27s_Crown_Wiki)
- [Metacritic (PS3)](https://www.metacritic.com/game/dragonscrown/)
- [GameFAQs Character Guide](https://gamefaqs.gamespot.com/ps3/176263-dragons-crown)
- [Vanillaware 공식 페이지](http://www.vanillaware.co.jp/games/dragonscrown/index_e.html)
