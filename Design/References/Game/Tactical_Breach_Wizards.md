# Tactical Breach Wizards

리서치 날짜: 2026-12-02

## 기본 정보

- **개발사**: Suspicious Developments (Tom Francis — Gunpoint, Heat Signature 제작자)
- **출시**: 2024년 8월
- **플랫폼**: PC (Steam)
- **장르**: 턴제 전술 / 스토리 중심 어드벤처
- **Steam**: https://store.steampowered.com/app/1043810/Tactical_Breach_Wizards/
- **공식 사이트**: https://www.suspiciousdevelopments.com/tbw

## 핵심 메카닉

### 1. 캐릭터별 완전 비대칭 능력
- 4명의 캐릭터가 각자 완전히 다른 행동 집합을 가짐
  - **닌자**: 적을 창문으로 밀어 떨어뜨리기, 창문 너머로 텔레포트
  - **마법사**: 넓은 범위 화염 / 얼음 조합 폭발
  - **신부**: 아군 치유, 적을 "회심"시켜 아군으로 전환
  - **로미**: 방패 + 근접 추진력
- 모든 캐릭터가 무한 되감기(`Rewind`)를 보유 — 실수를 두려워하지 않고 시험해볼 수 있음

### 2. "If-Then" 명시적 적 의도 시스템
- 적이 HP, 위치, 행동에 따른 조건부 의도를 **항상 화면에 표시**
  - 예: "내 사거리 안에 있으면 → 쏜다", "공격받으면 → 도망간다"
- 플레이어는 적이 무엇을 할지 항상 알 수 있음 — 불확실성이 없음
- 퍼즐처럼 "최선의 순서"를 찾는 경험

### 3. 밀기/던지기 연쇄 (Push Chain)
- 적을 창문 밖으로 밀거나, 벽에 부딪히게 하거나, 다른 적에게 충돌시키기
- 환경적 처치가 주요 전략 — 단순 HP 삭감보다 훨씬 효율적
- 연쇄 반응: 한 적을 다른 적에게 밀면 양쪽 피해

### 4. 무한 되감기 (Rewind)
- 모든 행동을 되감을 수 있어 실험을 적극 장려
- 패배가 없는 대신 "최소 행동 수"·"부상 없이" 같은 조건이 도전
- 초보자도 복잡한 전술을 시도할 수 있게 함

### 5. 이야기 중심 구조
- 미션 사이에 긴 스토리 대화
- 캐릭터 개성이 뚜렷하고 웃음 코드가 많음
- 전술 게임이지만 스토리 RPG처럼 느껴짐

## 플레이어들이 좋아하는 것

- **"최고의 ONE MORE TURN 게임"**: 짧고 명확한 미션 구조
- **되감기 덕분에 좌절감 없음**: 시행착오가 성장으로 직결
- **캐릭터 개성**: 대사·성격·능력이 삼위일체
- **명확한 정보 제공**: "적이 왜 나를 죽였는지" 항상 명확함
- **Tom Francis 특유의 위트**: Gunpoint·Heat Signature와 같은 감성

## OnionCat 적용 포인트

### A. 적 의도 시각화 — 텔레그래프 강화
TBW의 "If-Then" 표시는 OnionCat의 노란색(막기 가능)·빨간색(회피) 텔레그래프와 같은 철학.
**적용안**: 엘리트 적이나 보스에게 "다음 행동 아이콘"을 머리 위에 표시 (보스 HP 50% 이하일 때 더 많은 패턴을 미리 보여줌)

```csharp
// EnemyBase에 "예고 아이콘" 표시 슬롯 추가
[SerializeField] private SpriteRenderer _intentIcon;
public void ShowIntent(IntentType intent) {
    _intentIcon.sprite = IntentIconSet.Get(intent);
    _intentIcon.gameObject.SetActive(true);
}
```

### B. 밀기 연쇄 → 벽꽝 시스템 확장
TBW는 "밀기 → 창문 낙사"가 핵심 전략.
OnionCat의 `EnemyBase.Launch` + `EffectTrigger.WallCrash`는 이미 이 구조.
**확장안**: 적이 다른 적에게 충돌할 때 양쪽 피해 (`WallCrash` → `EnemyCrash` 버전 추가)

### C. 되감기 철학 → 용서하는 디자인
TBW: 무한 되감기. OnionCat의 "실수가 용서되는" 디자인 필러와 완전히 맞음.
**적용안**: 첫 플레이 시 고양이가 1회에 한해 "생존 본능" 발동 (HP 1에서 0.5초 무적 → 튜토리얼 역할)

### D. 비대칭 캐릭터 능력 설계 참고
TBW는 캐릭터마다 "이 캐릭터만 할 수 있는 것"이 명확.
OnionCat의 고양이(근접/이동)와 작물(원거리/마법)도 이 방향.
**확장안**: 각 작물 종류마다 "이 작물만 할 수 있는 1가지 행동" 명확화
  - 양파: 씨앗이 반사됨 (원벽 반사)
  - 해바라기: 씨앗이 성장하면 작은 해바라기 소환
  - 버섯: 독 포자 범위

### E. 짧은 미션 구조 → 방 설계 참고
TBW의 "한 미션 = 짧고 명확한 목표"는 OnionCat 방 설계와 같음.
한 전투방 = 1~2분, 명확한 클리어 조건, 과도한 적 수 없음.

## 참고 링크

- Steam 스토어: https://store.steampowered.com/app/1043810/Tactical_Breach_Wizards/
- Tom Francis 블로그: https://www.pentadact.com/
- 리뷰 (PC Gamer): https://www.pcgamer.com/games/strategy/tactical-breach-wizards-review/
- 메타크리틱: https://www.metacritic.com/game/tactical-breach-wizards/
