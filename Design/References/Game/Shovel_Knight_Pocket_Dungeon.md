# Shovel Knight Pocket Dungeon

리서치 날짜: 2026-12-11

## 기본 정보

- 개발사: Vine + Yacht Club Games (Shovel Knight 원작)
- 출시: 2021-12-13 (PC/Switch/PS4)
- 장르: 퍼즐 로그라이트 / 액션 퍼즐
- 공식 사이트: https://yachtclubgames.com/games/shovel-knight-pocket-dungeon/
- Steam: https://store.steampowered.com/app/1557740/Shovel_Knight_Pocket_Dungeon/
- 위키: https://shovelknight.fandom.com/wiki/Shovel_Knight:_Pocket_Dungeon

## 핵심 메카닉

### 퍼즐 로그라이트 하이브리드
- 테트리스처럼 위에서 떨어지는 적들 — 직접 건드려서 처치
- 같은 적끼리 인접하면 연쇄 반응(더 큰 피해) → 콤보 퍼즐
- 이동과 전투가 동시: 적에게 부딪히면 양쪽 모두 피해
- 보스마다 고유한 패턴과 퍼즐 역학

### 장비와 아이템 시너지
- 다양한 렐릭(장비): 쇼벨 블레이드, 방패, 묘약 등 20+종
- 아이템끼리 시너지: "매 5타마다 체력 회복" + "콤보 시 추가 피해" 조합
- 무기 종류마다 공격 범위·속도가 다름 → 플레이스타일 결정

### 멀티 캐릭터 플레이
- Shovel Knight 외 10+ 캐릭터 플레이 가능 (Black Knight, King Knight 등)
- 각 캐릭터 능력이 완전히 다름 → 같은 맵도 전혀 다른 경험
- 캐릭터마다 고유한 아이템 세트가 드롭

### 메타 진행
- 로그라이트 허브: NPC와 대화, 영구 업그레이드 구매
- 보석으로 새 렐릭·캐릭터 해금
- 뉴게임 플러스(어려운 변종 모드)

### 로컬 2인 협동 (Versus)
- 두 플레이어가 나란히 각자 화면에서 경쟁 (VS 모드)
- 한 쪽의 처치 콤보가 상대방 화면에 쓰레기 적 추가 — 간접 방해
- 협동 모드에서는 한 화면에서 같이 싸움

## 플레이어가 사랑하는 점

1. **다양한 캐릭터** — 한 캐릭터 마스터하면 다음 캐릭터가 완전히 새 게임
2. **짧고 빠른 런** — 한 판 15~20분, 가볍게 즐길 수 있음
3. **퍼즐+액션 융합** — 단순 퍼즐 게임의 진입 장벽 없이 액션의 긴장감
4. **시각적 명확성** — 화면이 복잡해도 각 요소가 색·형태로 명확히 구분
5. **콤보 쾌감** — 연쇄 처치 시 화면 가득한 이펙트와 사운드

## OnionCat 적용 포인트

### 1. 아이템 시너지 명확한 설계 패턴
- "어떤 아이템이 무엇과 잘 맞는가"를 텍스트가 아닌 플레이로 가르침
- 렐릭 UI가 발동 조건을 아이콘으로 명시 (예: 콤보 카운터 아이콘)
- **OnionCat 적용**: `GearEffect` 발동 조건을 HUD에 아이콘으로 표시 (공격 카운터, 협동 콤보 여부 등)
- **구현 힌트**: `GearItem.tooltip`에 발동 조건 아이콘 ID 필드 추가 → `UpgradeSelectUI`에서 렌더

### 2. 캐릭터별 완전히 다른 렐릭 풀 → 작물별 장비 풀
- Shovel Knight는 삽 위주, King Knight는 화려한 기술 위주
- **OnionCat 적용**: 작물 종류에 따라 장비 드롭 가중치 조정 가능
- 양파 = 직접 타격 위주 장비 가중치 up / 해바라기 = 범위·지속 효과 위주
- **구현 힌트**: `RewardTable.catGear/cropGear`에 `CropType` 가중치 오버라이드 필드

### 3. 짧은 런 디자인 → 단일 세션 경험
- 15~20분 런은 "오늘 하루 조금씩" 플레이 가능
- 판 중간에 저장 불필요 (너무 짧아서)
- **OnionCat 현황**: 1시간 런은 긴 편 — 중간 저장(`MidRun_Save_Resume_UX`) 구현이 중요
- 선택지: 스테이지 완료 시 자동 저장 (현재 계획) ← Pocket Dungeon도 층 완료 시 저장

### 4. 2인 협동에서의 화면 분할 없는 공유
- Pocket Dungeon은 한 화면 공유하되 역할 분담 가능 (한 명이 왼쪽, 다른 명이 오른쪽 적 담당)
- **OnionCat 현황**: 한 화면 공유가 이미 핵심 — 공간 역할 분담 아이디어 가능
- 보스전에서 "고양이는 보스 발 쪽, 작물은 멀리서 조명탄" 같은 암묵적 역할

### 5. 콤보 기반 메카닉의 명확한 피드백
- 연쇄 처치 카운터가 화면에 크게 표시 → 보람
- **OnionCat 적용**: 협동 콤보 카운터를 `CoreHUD`에서 양쪽 플레이어가 모두 볼 수 있게
- 콤보 시 사운드 피치 올라가는 패턴 (`Sfx.Play(SfxId.X)` + pitch 조절)

## 참고 링크

- 공식 트레일러: https://youtu.be/4U3r0JjU5MU
- Waypoint 리뷰: https://www.vice.com/en/article/shovel-knight-pocket-dungeon-review
- 메카닉 분석 (GameMaker's Toolkit 유사 채널): https://www.youtube.com/@GMTK
- Yacht Club Games 개발 노트: https://yachtclubgames.com/blog/
