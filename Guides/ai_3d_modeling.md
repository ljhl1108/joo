# AI로 3D 모델 만들기 — 조사와 진행 방법

> 혼자 + AI로 OnionCat의 3D 모델을 만드는 방법. 무엇을 어떤 도구로 만들지, 순서, 비용, 피할 것.
> 기준 2026-12-28 · 관련 [STATUS](../STATUS.md) 줄기 B · [art_requests](art_requests.md) R12 · 이 분야는 몇 달마다 바뀐다 — 돈을 내기 전에 가격을 다시 볼 것

**믿을 수 있는 정도** — ✅ 공식 문서에서 확인 · 🔶 다른 사람의 글 (도구 회사·제휴 광고 포함) · ❓ 확인 못 함

---

## 1. 결론

| 만들 것 | 방법 | 까닭 |
|---|---|---|
| 담 · 건초 · 등불 · 건물 · 슬라임 · 버섯 · 까마귀 | **Claude가 코드로** (지금 시험 방 방식, 나중에 Blender) | 공짜 · 그림체가 고름 · 바로 고침 |
| **고양이 · 작물 · 보스** | **Tripo로 형태 → Blender에서 손질 → Unity** | 매력이 필요한 얼굴·털·표정은 도형으로 한계 |
| 움직임 | 시험 방의 **코드 움직임을 유지** + 필요한 것만 기성 동작 | 꼬리·바구니·작물 조준은 어느 도구도 자동으로 안 됨 |

**첫 실험은 뼈대를 심지 않는다.** 머리·몸통·팔·다리·꼬리를 따로 만들어 시험 방 고양이의 도형과 바꿔 낀다. 팔다리가 짧은 2등신이라 이음매가 잘 안 보이고, 지금의 달리기·할퀴기·대쉬가 그대로 돈다. 이음매가 거슬리면 그때 뼈대로 간다.

---

## 2. 단계별로 지금 어디까지 되나

| 단계 | 2026-12 상태 | 우리에게 |
|---|---|---|
| 그림 → 모델 | 잘 됨. 몇 분 | 고양이도 가능 |
| 면 줄이기 | 많이 좋아짐. 손·귀가 뭉개지는 사고는 남음 🔶 | 귀·손 확인 필요 |
| 사람형 뼈대 | 잘 됨. 어깨·엉덩이는 손질 🔶 | 두 발 고양이는 시도할 만함 |
| 사람 아닌 뼈대 | 네발·새·뱀 지원이 늘었으나 동작은 걷기 하나 정도 🔶 | 적은 코드 움직임이 나음 |
| 꼬리·귀·바구니 | 자동 지원을 적은 자료를 못 찾음 | 직접 붙인다 |
| 글로 동작 만들기 | 사람 체형 전용이 대부분 🔶 | 짧은 팔다리에 어색할 수 있음 |

---

## 3. 도구

### 모델 만들기

| 도구 | 좋은 점 | 값 | 걸리는 점 |
|---|---|---|---|
| **Tripo** (추천) | 게임용 저폴리곤(P2) · 부위 나눠 만들기 · 뼈대까지. 블라인드 투표 1위 🔶 (12-24, 제휴 광고 사이트가 인용) | API는 쓴 만큼 ✅ — H3.1 $0.10~0.20 · H3.5 $0.30~0.40 · 부위 나누기 +$0.30 · P2 $1.00~1.10 · 뼈대 $0.25 · 동작 하나 $0.10, 충전 $1부터. 구독은 월 $20 / 3,000크레딧 🔶 | 무료 요금제의 상업 이용 설명이 서로 다름 → **유료로 만든 것만 게임에** |
| Meshy 7.5 | 텍스처·뼈대·동작까지 한곳. 최신 12-04 ✅ | 프로 월 28,869원 / 1,000크레딧 ✅ (모델 20~30 · 뼈대 5 · 동작 3) | 무료 결과물은 CC BY 4.0 (출처 표시) ✅ |
| Rodin | 사실적인 세부 🔶 | 월 $30 ✅ | 우리 그림체와 덜 맞음 |
| Unity AI | CLI로 Tripo 등을 호출 ✅ | 크레딧 (모델 하나 38~194 ✅) | 유료 구독 필요 · 우리 CLI(beta.10)는 beta.15로 올려야 함 · 크레딧 값 ❓ |

### 이 PC에서 공짜로 돌리기 — 추천하지 않음

- **TRELLIS.2** (MIT): GPU 메모리 24GB · Linux 필요 ✅ → 이 PC는 RTX 3080 **10GB**
- **Hunyuan3D 2.1**: 라이선스가 **한국을 제외** ✅, 결과물 사용까지 걸림 → **쓰지 말 것.** Blender MCP나 다른 서비스 안에서 Hunyuan이 기본으로 골라져 있으면 바꾼다 (유료 서비스판의 약관은 ❓)
- **UniRig** (뼈대 자동, MIT 표시): 8GB면 됨 ✅ → 나중에 이상한 체형의 적에 시도할 만함

### 손질 — Blender (무료)

- **공식 Blender MCP** (Blender Lab, 2026-04 공개 🔶, Blender 5.1 이상): Claude가 열려 있는 Blender를 조작. 그림 생성 기능은 없음
- **커뮤니티판** `mcp-for-blender` ✅ (구 blender-mcp): Tripo·Meshy 호출까지 됨. 통신에 비밀번호가 없어 내 PC 안에서만 쓸 것
- `blender-game-skills` ✅ (MIT): 컨셉 그림 → 게임용 모델을 단계별로 시키는 Claude Code 스킬
- MCP는 연결이 끊기는 일이 있다 🔶 → 반복 작업은 **Blender를 창 없이 돌리는 스크립트**가 더 튼튼함

### 움직임

- 1순위 지금의 **코드 움직임** · 2순위 **Tripo 기성 동작** (사람형: 서기·달리기·베기·맞음·점프 등 🔶, 대쉬 없음)
- 3순위 **Cascadeur** — 직접 자세를 잡으면 AI가 사이를 채움. 무료판은 상업 이용 불가, Indie 연 $96 (연 매출 10만 달러 미만) ✅

---

## 4. 진행 순서

### 1단계 · 기준 그림 (반나절) — 여기서 품질의 절반이 정해진다
- [ ] 👤 [art_requests](art_requests.md) **R12**를 아트 에이전트에게 → 고양이 앞·옆·뒤 그림 (바구니 없이) + 바구니 + 작물 따로
- 지금 있는 턴어라운드 그림은 비스듬한 방향 · 걷는 자세 · 바구니를 멘 모습이라 **그대로 넣으면 바구니와 몸이 한 덩어리로 나온다**

### 2단계 · 모델 뽑기 (1~2시간, 약 $5)
- [ ] 👤 Tripo 가입 → API 충전 $5~10 (키는 채팅에 붙이지 말고 환경 변수로)
- [ ] 🤖 H3.1로 3~4번 뽑아 비교 → 제일 닮은 것 고르기 → P2로 게임용(가벼운 것) 한 번
- 볼 것: 얼굴이 닮았나 · 귀와 손이 살아 있나 · 뒷모습 · 팔이 몸에 붙지 않았나

### 3단계 · 손질 (반나절~하루)
- [ ] 👤 Blender 설치 (5.1 이상) · 🤖 겹친 점 합치기 → 부위 나누기 → 잘린 자리를 둥글게 메우기 → 면 줄이기 → 크기·중심점 맞추기
- 목표: 고양이 5,000~10,000면 · 일반 적 1,000~3,000 · 보스 15,000까지 (화면에 작게 보여 이 정도면 충분 — 우리 추정치)

### 4단계 · 시험 방에 세우기 (반나절)
- [ ] 🤖 `Actor3D`의 도형을 모델 부위로 교체 → 툰 셰이더로 색 맞추기 → 달리기·할퀴기·대쉬 확인
- [ ] 👤 도형 고양이와 나란히 놓고 고르기

### 5단계 · 결정
| 결과 | 다음 |
|---|---|
| 닮았고 이음매도 괜찮음 | 이 방식을 표준으로 → 작물 3종 → 보스 하나 |
| 닮았지만 관절이 어색함 | Tripo 뼈대(사람형) + 꼬리 뼈만 직접 → 다시 비교 |
| 안 닮음 | 도형 고양이를 Blender에서 더 다듬는 쪽 · 또는 고양이만 외주 |

---

## 5. 해 본 사람들이 겪은 실패 (피할 것)

- 팔을 내린 자세로 만든 몸을 잘랐더니 손목·어깨에 구멍 → **팔을 벌린 자세로, 부위는 겹치게** 🔶
- 겉으론 멀쩡한데 이음매에 겹친 점 3,600여 개 → 갈라짐. 손질 첫 순서로 합칠 것 🔶
- 한 번에 통째로 면을 줄였더니 손가락과 귀가 녹음 → 얼굴·손은 따로 🔶
- 여러 방향 그림이 서로 조금씩 다르면 얼굴이 망가짐 → 앞 그림 하나로도 뽑아 비교 🔶
- 모델마다 그림체가 달라짐 → **텍스처를 믿지 말고 단색 + 우리 툰 셰이더로 통일**
- 100번 다시 뽑기 → **한 대상에 4번까지**, 안 되면 기준 그림을 고친다

---

## 6. 출시할 때

- Steam은 플레이어가 보는 AI 제작물(그림·소리·글)을 **설문에 적어야 한다** ✅. 코딩 보조처럼 효율을 위한 도구는 대상의 중심이 아님 ✅
- 만든 날짜 · 도구 · 요금제를 모델마다 기록해 둔다 (나중에 권리를 증명할 때)
- 남의 캐릭터 그림을 넣지 않는다 — 입력은 우리 컨셉 그림만

---

## 7. 출처

- 공식: [Tripo 개발자 가격](https://developers.tripo3d.ai/en/pricing) · [Meshy 가격](https://www.meshy.ai/pricing) · [Meshy API 비용](https://docs.meshy.ai/en/api/pricing) · [Rodin](https://hyper3d.ai/subscribe) · [Unity 생성 CLI](https://docs.unity.com/en-us/ai/generators-cli/about-generators-cli) · [Unity 크레딧](https://docs.unity.com/en-us/ai/credits/credits-about) · [Cascadeur](https://cascadeur.com/plans) · [TRELLIS.2](https://github.com/microsoft/TRELLIS.2) · [Hunyuan3D 2.1 라이선스](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1/blob/main/LICENSE) · [UniRig](https://github.com/VAST-AI-Research/UniRig) · [Steam 콘텐츠 설문](https://partner.steamgames.com/doc/gettingstarted/contentsurvey)
- Blender 연동: [커뮤니티 MCP](https://github.com/ahujasid/blender-mcp) · [blender-game-skills](https://github.com/majidmanzarpour/blender-game-skills) · [공식판과 비교](https://3dxdev.com/official-blender-mcp-vs-mcp-for-blender/)
- 직접 해 본 글: [Tripo 캐릭터 면 줄이기](https://terryl.in/en/blog/ai-3d-base-body-retopo) · [자동 뼈대 비교](https://www.strayspark.studio/blog/ai-auto-rigging-showdown-2026-tripo-meshy-cascadeur-mixamo)
- 참고 (문서 정리·광고 포함): [뼈대 방법 비교](https://vibegamer.io/blog/ai-auto-rigging-3d-characters) · [동물 뼈대](https://afk.ai/best-auto-riggers-for-animals) · [Tripo 요금 정리](https://voyager.so/blog/tripo-ai-review) · [순위 비교](https://aiverso.net/compare/best-ai-3d-model-generator) · [Tripo → Unity 과정](https://3dskillup.art/ai-game-character-workflow-tripo-blender-unity/) · [10단계 과정](https://www.top3d.ai/learn/ai-3d-character-pipeline-2026)
