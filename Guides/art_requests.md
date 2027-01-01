# 아트 요청 프롬프트

> 그림은 다른 AI 에이전트가 그린다. 여기의 프롬프트를 **통째로 복사해서** 전달한다.
> 요청 목록과 진행 상태는 [TODO_Art](../TODO_Art.md) "아트 요청 목록" — 그림이 도착하면 거기서 체크.
> 그림이 오면 게임 세션이 합격 기준을 재 보고 → 게임에 연결 → 이 문서의 해당 프롬프트를 "끝난 요청"으로 옮긴다.

---

## R13. 3D 고양이 색 바꾸기 — 치즈 고양이 (제미나이 웹 채팅용)

샴 모델을 찍은 사진의 **털색만** 바꿔 받아서 🤖가 모델에 되붙인다. 사진은 `Art/3D/Siam/recolor_input/` (앞·옆·뒤·위를 같은 배율로 찍음, 카메라 값 `cameras.json`, 스크립트 `Tools/siam/6_views.py`).

**결과 (01-01) — 첫 판에 성공, 연결됨** (`df9d27b`). 받은 그림 `recolor_input/cheese_sheet_v1.png.png`, 윤곽이 원본과 96~97% 일치. `Tools/siam/8_recolor.py`가 사진에서 주황 · 줄무늬 · 크림을 읽어 평평한 색으로 칠함 → `cheese_color.png` · `cheese_props.png`(꼬리 줄무늬). 팔에 가린 옆구리 줄무늬는 새로 그림. 다른 털색도 같은 방법으로.

**쓰는 법**
- 새 채팅에 **두 장을 순서대로** 첨부한다: ① `siam_sheet.png` (칠할 모델) ② `cheese_ref.png` (털 무늬 참고 — 예전에 뽑은 치즈 그림 앞·옆·뒤를 한 장으로 정리한 것, `Tools/siam/7_cheese_ref.py`). 네 방향을 한 번에 칠해야 줄무늬가 서로 맞는다.
- 원본 크기로 내려받아 `Art/3D/Nanobanana3/recolor/cheese_sheet_v1.png`로 저장.
- ⚠ 모델의 **형태를 고칠 생각이면 그것부터.** 형태가 바뀌면 사진을 다시 찍고 색도 다시 받아야 한다.

```text
Two images are attached.
- IMAGE 1 is the picture to edit. It shows ONE 3D cat character in four views: top-left = front, top-right = side, bottom-left = back, bottom-right = seen from directly above.
- IMAGE 2 is ONLY a reference for fur color and pattern: an orange tabby cat from the front, side and back.

Edit IMAGE 1: repaint its fur with the colors and markings of the cat in IMAGE 2. The result must be IMAGE 1 with new fur, not a new drawing of the cat in IMAGE 2.

TAKE FROM IMAGE 2
- The orange base color, the darker orange stripe color and the cream white.
- Where the markings are: three stripes on the forehead, two stripes on each cheek, the stripes on the back, sides, arms and legs, the cream white face, belly and paws.
- Keep the stripes wide, simple and few.

DO NOT TAKE FROM IMAGE 2
- Its body shape, head shape, pose, eyes, nose, mouth, layout, black outlines, toe lines or flat cartoon drawing style.

KEEP FROM IMAGE 1, EXACTLY
- The outline, pose, proportions, size and position of all four views. Each view must line up exactly with the original when placed on top of it.
- The four-view layout in a square image, and the plain background.
- The eyes: same size, shape, pupils and white highlights. Only change the blue iris to warm amber.
- The pink nose, the mouth line, the pink inside of the ears, and the soft 3D look.

ALL FOUR VIEWS ARE THE SAME CAT
- Every stripe must continue from one view to the next at the same height and with the same width and color.
- The left and right halves of the body have mirrored patterns.
- View from above: continue the forehead stripes over the top of the head; the backs of the ears are orange.

Remove all the dark brown Siamese coloring from the face, ears, arms and legs.
Do not add a tail, whiskers, outlines, fur strands, clothes, text, labels or shadows.
Smooth, clean colors with very even light and no strong shading.
```

**고칠 때** (같은 채팅에서 한 줄씩)

| 이런 문제 | 붙여 넣을 말 |
|---|---|
| 자세 · 크기 · 자리가 바뀜 | 고치지 말고 **새 채팅에서 다시** |
| 2번 그림의 고양이를 새로 그려 버림 | 고치지 말고 **새 채팅에서 다시** — 첨부 순서 확인. 두 번 그러면 `cheese_ref.png`를 빼고 1번만 첨부한 뒤 무늬를 글로 적는다 |
| 줄무늬가 너무 많거나 가늘음 | `Keep everything else identical. Use fewer, wider stripes with soft edges.` |
| 방향마다 무늬가 다름 | `Keep everything else identical. Make the stripes in the side, back and top views match each other in height, width and color.` |
| 귀 · 손발에 갈색이 남음 | `Keep everything else identical. Replace all remaining dark brown fur with the orange tabby colors.` |
| 털 결 · 외곽선이 생김 | `Keep everything else identical. Remove fur strands and outlines; use smooth flat colors.` |

**다른 고양이로**: 2번 그림을 그 고양이 그림으로 바꾸고, `TAKE FROM IMAGE 2` 칸 · 눈 색 · `orange`라고 쓴 곳을 고친다. 참고 그림은 그림자와 배경이 단순하고 앞 · 옆 · 뒤가 다 보이는 것이 좋다.

**사람이 볼 것**: 원본과 윤곽이 같은가 · 옆과 뒤의 줄무늬 높이가 비슷한가 · 눈이 그대로인가. 조금 어긋나는 것은 🤖가 맞춘다.

**🤖가 할 것**: 원본과 윤곽 겹쳐 보기 → 네 방향을 모델에 되붙이고 이음매 섞기 (반대쪽 옆은 뒤집어 씀) → 안 찍힌 곳(턱 밑 · 팔 안쪽 · 발바닥) 채우기 → 눈은 원래 것에 홍채 색만 → 꼬리 색 → 시험 방에서 확인.

---

## R12. 3D로 만들 고양이의 기준 그림 — 앞 · 옆 · 뒤 (`Model_Sheets_v1/CAT1`)

AI 3D 도구에 넣을 그림. 바구니를 멘 채로 넣으면 몸과 한 덩어리가 되므로 **몸 · 바구니 · 작물을 따로** 그린다. 쓰는 법은 [ai_3d_modeling](ai_3d_modeling.md).
**12-30 샴고양이로 결정** — 샴에 맞춘 것은 R12-C뿐이다. 바로 아래 프롬프트와 R12-B는 주황 고양이 때의 것이라 고양이 부분은 쓰지 않는다.
어느 것을 쓰나: **제미나이 웹 채팅이면 R12-C** (한 장씩) · 폴더를 읽고 파일을 저장하는 아트 에이전트면 바로 아래 프롬프트 · 첨부할 그림 없이 글만으로면 R12-B.

```text
# 요청: 3D 모델을 만들기 위한 기준 그림(모델 시트) — 고양이 CAT1 · 바구니 · 양파

## 배경
이 그림은 게임에 직접 쓰지 않는다. AI 3D 도구에 넣어 입체 모델을 뽑는 **설계도**다.
그래서 멋진 자세보다 "모든 방향이 서로 정확히 맞는 것"이 중요하다.
픽셀아트가 아닌 일반 그림이다 (Art\ART_STANDARDS.md의 픽셀 규칙은 적용하지 않는다).

## 먼저 볼 것
C:\workspace\claude\Game_Develop\OnionCat\Art\Reference\Concepts\Party_Cat_Turnarounds_v1\
  CAT1_CR7_4dir.png  ← 고양이의 얼굴 · 털 무늬 · 체형 · 바구니의 기준
  CAT8_CR1_4dir.png  ← 양파의 색 · 모양의 기준 (연보라. 이 그림에는 얼굴이 없다 — 얼굴은 새로 넣는다)

## 그릴 것 (각각 따로 된 PNG, 2048×2048)
1. CAT1_Front / CAT1_Side / CAT1_Back — 고양이 몸만. **꼬리** · 바구니 · 어깨끈 · 작물 없음
   - 자세: 두 발로 똑바로 서서 **팔을 옆으로 45도 벌림**. 다리는 어깨너비로 벌려 두 다리 사이가 보이게.
   - 정면 · 정확한 옆(오른쪽을 봄) · 정확한 뒤. 비스듬한 방향 금지. 원근 없이
   - 입은 다물고, 눈은 뜬 채, 평온한 얼굴
2. BASKET_Front / BASKET_Side — 빈 짚 바구니. 끈 없이
3. ONION_Front / ONION_Side / ONION_Back — 얼굴(까만 점 눈 둘 + 작은 미소) 있는 양파 + 잎 4 ~ 5가닥 (잎은 굵고 덩어리지게, 서로 떨어지게)
4. TAIL_Side — 꼬리만 따로. 거의 곧게 눕히고 끝만 살짝 위로. 뿌리 쪽 끝은 평평하게

## 규칙
- 세 방향의 **키 · 귀 끝 · 눈 · 손 · 발바닥 높이가 같은 줄**에 있을 것 (높이 차이 10px 이하)
- 무늬(주황 얼룩 · 줄무늬)는 방향끼리 이어질 것
- 색은 평평하게. **빛 · 그림자 · 하이라이트를 그리지 않는다** (그림자가 텍스처에 박힌다)
- 배경은 고른 연회색(#D8D8D8). 바닥 그림자 · 글자 · 화살표 없음
- 털은 한 올씩 그리지 말고 큰 덩어리로. 수염은 빼고, 손가락은 벙어리장갑처럼
- 외곽선은 가늘게 (4px 이하) — 굵은 선은 게임이 그린다

## 추가로 하나
CAT1_Check.png — 세 방향을 나란히 놓고 귀 끝 · 눈 · 손 · 발바닥 높이에 가로줄을 그은 확인용 그림

## 파일
작업은 Art\Work 규칙대로, 최종 승인 후 Art\Final\Model_Sheets_v1\CAT1\ 에

## 합격 기준
- [ ] PNG 9장(고양이 3 · 바구니 2 · 양파 3 · 꼬리 1) + Check, 2048×2048
- [ ] 세 방향의 귀 끝 · 발바닥 높이 차이 10px 이하
- [ ] 팔과 몸통 사이 · 두 다리 사이로 배경이 보임 (앞 · 뒤)
- [ ] 고양이 그림에 꼬리 · 바구니 · 끈 · 작물이 없음
- [ ] 같은 재질 안에 명암이 없음
```

### R12-C. 제미나이(나노바나나) 웹 채팅용 — 한 번에 한 장씩

웹 채팅은 한 번에 한 장만 그리므로 R12를 **7장으로 나눈 것**. 저장 경로 · 크기 맞추기 · 확인용 가로줄은 제미나이에게 시키지 않는다 — 받은 뒤 🤖가 한다.

**쓰는 법**
- **번호마다 새 채팅**을 연다 (틀린 그림이 있는 채팅에서 이어 하면 그 그림을 따라간다). 고칠 때만 같은 채팅에서.
- 첨부는 **적힌 순서대로** 올린다 — 프롬프트가 "첫 번째 그림 · 두 번째 그림"으로 부른다.
- **1번이 마음에 들기 전에는 2 · 3번으로 가지 않는다.** 2 · 3번은 1번 결과를 첨부한다.
- 받은 그림은 `Art/3D/Nanobanana3/3D model sheet/`에 아래 이름으로. 원본 크기로 내려받을 것 (화면 캡처 ✗).

**샴고양이로 결정 (12-30).** 생김새의 기준은 `샴_v1.png` (통통한 몸 · 크고 둥근 파란 눈 · 눈까지 덮은 짙은 얼굴 무늬). 주황 · 새벽하늘색 프롬프트는 지웠다 (git 기록에 있음).

**결과 (12-31) — 7장 도착.** 원본은 `3D model sheet/`(`샴_…_v1` · `Pot_v1` · `Onion_…_v1`), 3D에 넣을 사본은 `Art/3D/Nanobanana3/샴_3D_input/`.
- 비율: 머리 : 몸이 세 방향 모두 같음 (키의 약 40%) → 사본에서 귀 끝 · 발바닥 높이를 맞춤
- 사본에서 고친 것: 수염 · 옆모습의 반대쪽 귀와 다리 · 제미나이 표시 지움, 배경 통일, 양파 뒷모습은 좌우를 뒤집고 앞에 없는 잎을 지움
- 그대로 둔 것: 갈색 경계의 번짐 · 발가락 선 · 옅은 명암 (모델의 색을 입힐 때 정리), 꼬리가 발보다 진한 갈색이고 뿌리가 흰색 (꼬리는 단색으로 칠함)
- 양파가 연보라가 아니라 **크림색**으로 나옴 → 사본은 `cream` · `lilac` 두 가지 → **일단 크림색**으로 결정 (12-31)
- 3D 도구에 넣을 때: `샴_side`는 코가 오른쪽 = 고양이의 **오른쪽 옆모습**

**첨부할 그림** — 두 번째는 언제나 `CAT1_CR7_4dir.png`(주황 고양이, 그림체 참고용)

| 번호 | 저장할 이름 | 첫 번째 (그릴 것) | 두 번째 (그림체) |
|---|---|---|---|
| 1 | 샴_front | `샴_v1.png` | `CAT1_CR7_4dir.png` |
| 2 | 샴_side | **1번 결과** | `CAT1_CR7_4dir.png` |
| 3 | 샴_back | **1번 결과** | `CAT1_CR7_4dir.png` |
| 4 | 샴_tail | `CAT8_CR1_4dir.png` | `CAT1_CR7_4dir.png` |
| 5 | basket_front | `CAT8_CR1_4dir.png` | `CAT1_CR7_4dir.png` |
| 6 | onion_front | `CAT8_CR1_4dir.png` | `CAT1_CR7_4dir.png` |
| 7 | onion_back | **6번 결과** | `CAT1_CR7_4dir.png` |

`샴_v1.png`는 `Art/3D/Nanobanana3/3D model sheet/`, `CAT…4dir.png`는 `Art/Reference/Concepts/Party_Cat_Turnarounds_v1/`에 있다.
바구니 옆 · 양파 옆은 뺐다 — 둥근 물건이라 앞모습과 거의 같다.

**써 보고 알게 된 것 (12-29)** — 새 프롬프트를 쓸 때도 이 틀을 따른다
- ✅ **두 장 첨부 + 역할 나누기**: 첫 장 = 그릴 것, 둘째 장 = 그림체 참고만. 그리고 "첨부한 그림은 이런 자세인데, **대신 새 자세로** 그려라"를 글로 쓴다
- ❌ 한 장만 첨부하고 "그대로 유지"라고 쓰면 → 자세와 작물까지 그대로 다시 나온다
- ❌ 원하는 자세로 완성된 그림을 첨부하면 → 그 그림의 체형 · 그림체까지 베낀다

**1. 샴고양이 앞모습**

```text
Generate one single square image containing one character, once.

The first attached image is the character to draw: the Siamese kitten. It is a sheet with three views and labels. Keep the kitten's face, big round blue eyes, colors, markings and soft chubby body shape, using the LEFT figure as the main guide.
The second attached image is only a reference for a clean outline and flat colors. Do not draw anything from it.

The first image is a labeled sheet with three small figures. Draw a new picture instead: only one large Siamese kitten in the center, standing still and facing the viewer directly, perfectly symmetrical. It stands upright on two short legs set apart, with both arms held out to the sides and slightly down. The background is visible between each arm and the body, and between the legs.

Proportions: a large round head, wide cheeks, two big ears, a plump pear-shaped body, short thick arms and legs, the same as the LEFT figure.
Face: large round sky-blue eyes with big dark pupils and one small white dot each, tiny nose, small closed smiling mouth clearly readable on the dark fur. No whiskers. One small chunky tuft of cream fur on top of the head.
Markings: the head, body, upper arms and upper legs are warm light cream, and the belly is a slightly lighter cream oval. One symmetrical dark brown patch covers the center of the face, including the area around both eyes, the nose and the mouth. The ears are dark brown with pink insides. The lower arms with paws and the lower legs with feet are dark brown. The border between brown and cream is one clean smooth line, not fuzzy. Paws are smooth round mittens with no finger or toe lines.

Style: clean 2D cartoon with a dark brown outline and flat solid colors, no shading, gradients or fur texture. Plain solid light gray background #D8D8D8. The whole body is visible with an empty margin around it. No tail, clothes, text, labels, lines, floor shadow or extra views.
```

**2. 샴고양이 옆모습 (오른쪽을 봄)**

```text
Generate one single square image containing one character, once.

The first attached image is the character to draw: the Siamese kitten standing and facing the viewer. Keep its colors, markings, head size, chubby proportions and outline.
The second attached image is only a reference for a clean outline and flat colors. Do not draw anything from it.

The first image shows the kitten from the front. Draw a new view instead: the same kitten turned to face the right edge of the image, seen exactly from its side. This is a true 90-degree profile, like a side silhouette. Exactly one ear, one eye, one arm and one leg are visible. The far ear, far arm and far leg are completely hidden behind the near ones, so nothing sticks out behind the near ear or behind the near leg. The nose is the point furthest to the right on the face.

It stands still and upright. The near arm hangs straight down against the side of the body. The back is smooth and round, with nothing attached to it.
Proportions: the same large round head, plump body and short thick limbs, and the same total height as in the first image.
Markings: the dark brown face patch covers only the front part of the head: the muzzle, nose, mouth and the area around the eye. The cheek, the side and the back of the head are cream. The near ear is dark brown with a pink inside. The body is cream, with the lighter belly oval just visible along the front edge. The lower arm with the paw and the lower leg with the foot are dark brown. The border between brown and cream is one clean smooth line. The paw and foot are smooth round mittens with no finger or toe lines.

Style: clean 2D cartoon with a dark brown outline and flat solid colors, no shading, gradients or fur texture. Plain solid light gray background #D8D8D8. The whole body is visible with an empty margin around it. No tail, whiskers, clothes, text, lines, floor shadow or extra views.
```

**3. 샴고양이 뒷모습**

```text
Generate one single square image containing one character, once.

The first attached image is the character to draw: the Siamese kitten standing and facing the viewer. Keep its colors, head size, chubby proportions and outline.
The second attached image is only a reference for a clean outline and flat colors. Do not draw anything from it.

The first image shows the kitten from the front. Draw a new view instead: the same kitten seen from directly behind, facing away from the viewer, perfectly symmetrical. We see only the back of the head, the backs of the ears, the back, and the backs of the arms and legs. The face, the dark face patch, the lighter belly and the pink inner ears are not visible.

It stands still and upright on two short legs set apart, with both arms held out to the sides and slightly down, and the same total height as in the first image. The background is visible between each arm and the body, and between the legs.
Colors: the back of the head and the whole back are plain warm light cream with no patches. The backs of the ears are solid dark brown. The lower arms with paws and the lower legs with feet are dark brown, starting at the same height as in the front view. The border between brown and cream is one clean smooth line. Paws are smooth round mittens with no finger or toe lines.

Style: clean 2D cartoon with a dark brown outline and flat solid colors, no shading, gradients or fur texture. Plain solid light gray background #D8D8D8. The whole body is visible with an empty margin around it. The lower back is smooth, with no tail and no mark where a tail would be. No whiskers, clothes, text, lines, floor shadow or extra views.
```

**4. 꼬리**

```text
Generate one single square image containing one object, once.

The first attached image shows a Siamese kitten with a dark brown tail. The only thing to draw is that tail, as a separate object. Leave out the kitten, hat, spear, basket and onion.
The second attached image is only a reference for a clean outline and flat colors. Do not draw anything from it.

The attached tail is curved and joined to the body. Draw it in a new pose instead: lying almost straight and horizontal, seen from the side, with only the tip curving slightly upward. It is a thick, soft, rounded tube of even thickness with a round tip. The left end is flat, where it was joined to the body.
Color: solid dark brown all over, with no rings or stripes.

Style: clean 2D cartoon with a darker brown outline and flat solid colors, no shading, gradients or fur texture. Plain solid light gray background #D8D8D8. The whole object is visible with an empty margin around it. No animal, text, lines, floor shadow or extra views.
```

**5. 바구니**

```text
Generate one single square image containing one object, once.

The first attached image shows a kitten carrying a woven basket. The only thing to draw is that basket, as a separate empty object. Leave out the kitten, hat, spear, straps, onion and soil.
The second attached image is only a reference for a clean outline and flat colors. Do not draw anything from it.

The attached basket is partly hidden and seen at an angle. Draw it in a new view instead: complete, seen straight from the front at eye level, perfectly symmetrical. It is a round basket, slightly wider at the top than at the bottom, with a thick rounded rim and about five rows of large chunky woven blocks. Warm golden brown with a lighter rim.

Style: clean 2D cartoon with a dark brown outline and flat solid colors, no shading, gradients or fine straw texture. Plain solid light gray background #D8D8D8. The whole object is visible with an empty margin around it. No animal, handles, plant, text, lines, floor shadow or extra views.
```

**6. 양파 앞모습**

```text
Generate one single square image containing one character, once.

The first attached image shows a cat carrying a lilac onion in a basket. The only thing to draw is that onion, as a separate character. Leave out the cat, hat, spear and basket.
The second attached image is only a reference for the shared art style and for the simple smiling face on the sunflower. Do not draw the kitten or the sunflower.

The attached onion is partly hidden in the basket. Draw it in a new view instead: complete, seen straight from the front, with the whole round bulb visible down to its rounded bottom.
The bulb is lilac, paler at the top, with a few broad vertical bands. Four thick, chunky, rounded green leaves grow from the top, spread apart so the background is visible between them. In the middle of the bulb is a simple face: two small black oval eyes and a tiny smile.

Style: clean 2D cartoon with a dark brown outline and flat solid colors, no shading, gradients or shiny highlights. Plain solid light gray background #D8D8D8. The whole character is visible with an empty margin around it. No roots, soil, arms, legs, text, lines, floor shadow or extra views.
```

**7. 양파 뒷모습**

```text
Generate one single square image containing one character, once.

The first attached image is the character to draw: the lilac onion facing the viewer. Keep its shape, size, colors, vertical bands and outline.
The second attached image is only a reference for the shared art style of this game. Do not draw anything from it.

The first image shows the onion from the front. Draw a new view instead: the same onion seen from directly behind. There is no face on this side, only the plain bulb with its vertical bands. The leaves are the same leaves mirrored left to right.

Style: clean 2D cartoon with a dark brown outline and flat solid colors, no shading or gradients. Plain solid light gray background #D8D8D8. The whole character is visible with an empty margin around it. No text, lines, floor shadow or extra views.
```

**틀렸을 때 — 같은 채팅에 한 줄만** (한 번에 하나씩. 두 번 고쳐도 안 되면 새 채팅에서 처음부터)

| 틀린 것 | 보낼 문장 |
|---|---|
| 갈색과 크림색 경계가 번짐 | `Keep everything else identical. Make every border between brown and cream one clean smooth line, with no fuzzy fur edge.` |
| 짙은 얼굴에서 입 · 코가 안 보임 | `Keep everything else identical. Make the dark face patch slightly lighter so the nose and mouth are clearly readable.` |
| 수염이 남음 | `Keep everything else identical. Remove all whiskers.` |
| 옆모습이 비스듬함 | `Keep everything else identical. Turn the character to a true 90-degree profile: hide the far ear, far arm and far leg completely.` |
| 손가락 · 발가락 선 | `Keep everything else identical. Remove all finger and toe lines so the paws are smooth mittens.` |
| 첨부한 그림의 자세가 그대로 나옴 | 고치지 말고 **새 채팅에서 다시** — 두 장을 순서대로 첨부했는지 확인 |
| 꼬리나 끈이 붙음 | `Keep everything else identical. Remove the tail and straps completely.` |
| 명암이 들어감 | `Keep everything else identical. Replace all shading with flat solid colors.` |
| 글자 · 선이 들어감 | `Keep everything else identical. Remove all text and lines from the image.` |

**사람이 볼 것**: 얼굴이 `샴_v1`의 그 고양이인가 · 옆모습에 눈 · 귀 · 팔 · 다리가 **하나씩만** 보이나 · 팔 밑과 다리 사이가 뚫렸나 · 세 방향의 무늬가 같은가. 키가 조금씩 다른 것은 🤖가 맞추니 다시 뽑지 않아도 된다.

**🤖가 할 것**: 고양이만 잘라 내기 (구석의 제미나이 표시는 여백과 함께 빠진다) → 2048×2048 · 배경색 통일 → 세 방향의 귀 끝 · 발바닥 높이 맞추기 → 가로줄 확인 그림.

### R12-B. 레퍼런스 이미지 없이 쓰는 프롬프트

그림을 첨부하지 않고 글만으로 요청할 때. 이미지 생성 AI는 영어를 더 정확히 따르므로 영어로 쓴다. 한 칸이 요청 하나.
**순서**: ① 앞모습을 마음에 들 때까지 → ② 그 앞모습을 첨부해 옆·뒤 (우리 레퍼런스는 필요 없고, 방금 만든 그림만 쓴다) → ③ 나머지는 따로. 첨부가 아예 안 되는 도구면 ①② 대신 ④.
글만으로는 새벽이와 똑같이 나오지 않는다 — **비슷한 새 고양이**가 나온다. 새벽이 그대로여야 하면 위의 R12를 쓴다.

**① 고양이 앞모습**

```text
Orthographic FRONT view model reference of one cute chibi kitten standing upright on two legs. Full body, centered, square image.

Character: small orange tabby kitten. Big round head about half of the total height, wide soft cheeks, two rounded triangular ears with pink insides. A cream-white blaze runs from the forehead between the eyes down to the muzzle and widens over the whole lower face. Two short darker-orange stripes on each cheek. Large black oval eyes set wide apart, tiny black nose, small gentle "w"-shaped closed mouth. Compact rounded body, cream chest and belly, orange back and sides. Short stubby arms and legs, orange with cream mitten-like paws, no separate fingers.

Pose: neutral symmetrical A-pose, arms held 45 degrees away from the body, legs apart so the background is clearly visible between the arms and torso and between the legs. Calm expression, eyes open, mouth closed.

Style: clean 2D cartoon illustration, flat solid colors, one color per area, very thin dark outline. Fur shown only as simple large shapes.

Background: plain uniform light gray #D8D8D8.

Do not include: tail, basket, backpack, straps, clothes, collar, plant, weapon, whiskers, fur strands, shading, highlights, gradients, cast shadow, floor, text, labels, arrows, multiple views, perspective.
```

**② 옆모습 · 뒷모습** — ①에서 고른 그림을 첨부하고 한 번에 하나씩

```text
Using the attached front view as the exact same character, draw the orthographic RIGHT SIDE view (facing right, true 90-degree profile). Same A-pose, same flat colors, same thin outline, same light gray background #D8D8D8, same image size. Ear tips, eyes, paws and soles must stay at exactly the same heights as in the attached image. No tail. No shading, shadow, text or perspective.
```

```text
Using the attached front view as the exact same character, draw the orthographic BACK view (true 180 degrees). Show only the back of the head and ears, orange fur, a few simple darker-orange stripes on the back; no face visible. Same A-pose, same flat colors, same thin outline, same light gray background #D8D8D8, same image size. Ear tips, paws and soles must stay at exactly the same heights as in the attached image. No tail. No shading, shadow, text or perspective.
```

**③ 따로 만들 것** — 꼬리 · 바구니 · 양파

```text
One isolated cartoon cat tail, no animal. Thick soft tube, side view, almost straight and horizontal, tip curving slightly upward. Alternating orange and cream rings, cream rounded tip, the base end is flat and orange. Flat solid colors, very thin dark outline, plain light gray background #D8D8D8. No shading, shadow, text.
```

```text
One empty round wicker basket planter for a small backpack, orthographic front view. Slightly wider at the top than at the bottom, thick rounded rim, broad simple woven bands in warm brown, dark soil just below the rim. Chunky toy-like shape. Flat solid colors, very thin dark outline, plain light gray background #D8D8D8. No straps, plant, animal, shading, shadow, text.
```

```text
One cute onion character, orthographic front view. Round pearl-lilac bulb with a soft pink-purple tint and a few broad vertical bands, small friendly face with two black dot eyes and a tiny smile, four thick chunky green sprout leaves growing from the top and clearly separated from each other. Flat solid colors, very thin dark outline, plain light gray background #D8D8D8. No pot, soil, arms, legs, shading, shadow, text.
```

**④ 첨부가 안 되는 도구** — 세 방향을 한 장에 (크기가 서로 맞기 쉽다. 받은 뒤 🤖가 세 장으로 자른다)

```text
Character model sheet, exactly three orthographic full-body views of the SAME character side by side with wide gaps between them: FRONT, RIGHT SIDE profile, BACK. All three have identical height; ear tips, eyes, paws and soles line up horizontally.

Character: cute chibi orange tabby kitten standing upright on two legs. Big round head about half of the total height, rounded triangular ears with pink insides, cream-white blaze from forehead to muzzle and cream lower face, two short darker-orange stripes on each cheek, large black oval eyes set wide apart, tiny black nose, small closed "w"-shaped mouth. Compact body, cream chest and belly, orange back, short stubby limbs with cream mitten-like paws.

Pose: symmetrical A-pose, arms 45 degrees away from the body, legs apart. Style: clean 2D cartoon, flat solid colors, very thin dark outline, plain light gray background #D8D8D8. Wide landscape image.

Do not include: tail, basket, straps, clothes, plant, weapon, whiskers, shading, highlights, cast shadow, floor, text, labels, arrows, perspective, extra views.
```

**⑤ 그림을 건너뛰고 3D 도구에 바로** — Tripo · Meshy의 "글 → 3D" 칸에. 가장 빠르지만 얼굴을 고르기 어렵다 (느낌 확인용)

```text
Cute chibi orange tabby kitten standing upright on two short legs, symmetrical A-pose with arms away from the body, big round head half of total height, rounded ears, cream-white blaze and muzzle, large black oval eyes, cream belly, cream mitten paws, smooth simple toy-like shapes, stylized low-poly game character, flat hand-painted colors, no tail, no clothes, no accessories, no base
```

**고를 때 보는 것** — 팔 밑과 다리 사이가 뚫려 있나 · 꼬리나 바구니가 몰래 붙지 않았나 · 정면이 정말 정면인가 (두 눈 크기가 같은가) · 그림자가 없나. 하나라도 어긋나면 그 문장만 고쳐 다시 뽑는다.

**오면 게임 세션이 할 일**: Tripo로 뽑아 비교 (안내서 4장) → Blender에서 부위 나누고 손질 → 3D 시험 방의 도형 고양이와 교체 → 나란히 비교.

---

## R11. 일반 그림 + 뼈대 방식 시험 한 벌 — 고양이 · 적 2종 · 밀밭 방 하나 (`Illust_Test_v1`)

픽셀아트를 내려놓고 **일반 그림(선 + 평평한 색) + 파츠를 나눠 움직이는 방식**으로 갈 수 있는지 확인하는 시험.
확인할 것은 셋 — ① 전투 중에 캐릭터가 잘 읽히나 ② 파츠로 만든 움직임이 어색하지 않나 ③ 한 종을 만드는 데 얼마나 드나.
참고: 캐릭터 읽힘 = Cult of the Lamb · 공간 분위기 = Death's Door · 색감 = 우리 컨셉 그림. 결과가 좋으면 이 형식이 새 표준이 된다.

```text
# 요청: 일반 그림 + 파츠(뼈대) 방식 시험 한 벌 — 고양이 CAT1 · 슬라임 · 허수아비 · 밀밭 방 하나

## 배경
2인 협동 탑다운 액션 게임 OnionCat. 고양이가 등에 작물을 심은 바구니를 메고 다닌다 (고양이 = 1P, 작물 = 2P, 한 몸).
지금까지 픽셀아트로 만들어 왔는데, 방향을 바꿔 볼지 **시험**한다:
  - 픽셀아트가 아니라 **일반 그림** (굵은 외곽선 + 평평한 색, 가장자리는 부드럽게)
  - 프레임을 한 장씩 그리지 않고 **캐릭터를 파츠로 나눠** 게임에서 관절을 돌려 움직인다 (종이 인형 방식)
  - 방향은 **앞 보기 · 뒤 보기 두 개만** 그리고, 왼쪽은 게임이 좌우로 뒤집는다
이 시험은 지금까지의 픽셀 규격(Art\ART_STANDARDS.md의 1픽셀 외곽선 · 반투명 금지 · 도트 계단)을 **따르지 않는다.**
Art\Work의 v3 픽셀 작업(CAT1_4Dir · Enemies · Rooms\ST1_R01)은 건드리지 말고 그대로 둔다 — 이 시험의 결과를 보고 방향을 정한다.

## 목표로 삼는 느낌
- **캐릭터가 한눈에 읽힌다** (참고: Cult of the Lamb) — 굵고 어두운 외곽선, 평평한 색 2~3단계, 큰 머리와 큰 눈, 단순한 실루엣. 배경보다 밝고 선명하다.
- **공간에 분위기가 있다** (참고: Death's Door) — 채도를 누른 바탕, 한 방향에서 오는 뚜렷한 빛과 길고 부드러운 그림자, 등불 둘레의 빛 웅덩이, 먼 곳은 옅은 안개, 화면 가장자리는 어둡게.
- **색감은 우리 컨셉 그림 그대로** — 해 질 녘의 주황·보라, 따뜻한 등불.

## 먼저 볼 것
C:\workspace\claude\Game_Develop\OnionCat\Art\Reference\Concepts\
  Party_Cat_Turnarounds_v1\CAT1_CR7_4dir.png   ← **캐릭터 그림체의 기준.** 선 굵기 · 평평한 색 · 체형(통통한 2등신 + 등 바구니 + 어깨끈 + 줄무늬 꼬리). 위 두 컷 = 앞 보기, 아래 두 컷 = 뒤 보기
  Party_Cat_Turnarounds_v1\CAT8_CR1_4dir.png   ← 양파(CR1)가 바구니에 심긴 모습
  Asset_Reference_Library_v1\Crops\CR1*.png · Enemies\C01*.png   ← 양파 · 슬라임 원화
  Stage_Boss_Explorations_v1\ST1_Stage.png     ← **색감 · 장면 구성의 기준** (밀밭 · 돌담 · 풍차 · 헛간 · 등불). 허수아비(왼쪽 위 — 어두운 얼굴에 노랗게 빛나는 눈)와 슬라임도 여기 모습대로
  Stage_Boss_Explorations_v1\README.md         ← 장면 설명
지난번 그려진 방(R8)의 파일 형식 — Back · Front · Mask · Objects · Door_Closed · room.json · Preview — 은 Art\README.md의 폴더 지도에서 보관 위치를 찾아 그대로 따른다 (ST1-R01이 기준).

## 공통 그림 규칙 (캐릭터 3종)
- **원본은 게임 화면(1920×1080)에 보이는 크기의 4배**로 그린다. 게임이 줄여서 쓴다. 아래 표의 크기는 모두 원본(4배) 기준 px.
- **외곽선**: 실루엣 바깥 테두리 두께 **10 ~ 14px** (화면에서 약 3px). 색은 순검정이 아니라 어두운 갈보라 (`#2A1A2E` 근처, 밝기 20% 이하). 안쪽 구조선(팔과 몸의 경계 · 바구니 결)은 6 ~ 8px로 더 가늘게.
- **색**: 면마다 기본색 + 그림자색 1단계 (+ 작은 밝은 면 하나까지). 그러데이션 · 붓 자국 · 질감 노이즈 없음. 빛은 왼쪽 위에서.
- **가장자리**: 부드럽게 (안티앨리어싱 O). 파츠 안쪽에 반투명한 면은 없게 — 반투명은 가장자리 1 ~ 2px뿐.
- 발밑 그림자 · 빛나는 효과 · 먼지 · 글자는 **그리지 않는다** (게임이 그린다). 배경은 완전 투명.
- 얼굴이 가장 중요하다. 눈은 크고 까맣게, 화면 크기(1/4)로 줄여도 표정이 읽힐 것.

## 파츠 나누는 규칙 (가장 중요)
게임이 파츠를 관절 점을 중심으로 **돌리고 옮겨서** 움직임을 만든다. 그래서:
1. **보기(view)마다 캔버스 하나.** 한 보기의 모든 파츠 PNG는 **같은 캔버스 크기**이고, 전부 겹치면 그 보기의 서 있는 자세(기본 자세)가 된다.
2. **가려진 곳까지 그린다.** 다른 파츠에 덮이는 부분은 경계에서 **40px 이상 더** 그려 넣는다 (팔이 돌아가도 어깨에 구멍이 나지 않게). 관절 끝은 둥글게.
3. **파츠 경계에는 외곽선을 두르지 않는다** — 몸에 붙는 쪽 끝은 선 없이 색면으로 끝낸다 (돌렸을 때 선이 몸 위에 떠 보이지 않게). 바깥으로 드러나는 쪽에만 외곽선.
4. 관절 점(pivot)은 그 파츠가 도는 중심 — 어깨 · 엉덩이 관절 · 목 · 꼬리 뿌리. parts.json에 캔버스 좌표로 적는다.
5. 파츠 수는 아래 표대로. 더 잘게 나누지 않는다 (손가락 · 수염 · 줄무늬는 따로 나누지 않음).

## 1. 고양이 CAT1 "새벽" + 양파 (CR1)
캔버스 **1024×1024**, 발바닥 가운데(피벗) = **(512, 880)**. 보기 2개: **Front**(몸이 화면 오른쪽 아래를 향함 — 얼굴 · 배가 보임) · **Back**(몸이 화면 오른쪽 위를 향함 — 등 · 바구니가 보임).
기본 자세 = 두 발로 서서 팔을 살짝 벌린 자세 (턴어라운드의 걷는 자세가 아니라 **가만히 선 자세**).

| 크기 (원본 px, 기본 자세) | 값 |
|---|---|
| 고양이 키 (귀 끝 ~ 발바닥) | 400 ~ 440 |
| 머리 (귀 포함) 높이 | 220 ~ 250 — 키의 절반을 넘는 큰 머리 |
| 바구니 폭 | 210 ~ 250 (몸통과 같거나 조금 큼) |
| 양파 알뿌리 폭 | 140 ~ 170, 잎은 알뿌리 위로 110 ~ 140 |
| **전체 실루엣** (잎 끝 ~ 발바닥) | 높이 530 ~ 580 |

파츠 (보기마다, 파일 이름 = 파츠 이름):
| 파츠 | 내용 | 부모 | 메모 |
|---|---|---|---|
| Tail_1 · Tail_2 · Tail_3 | 꼬리 뿌리 · 가운데 · 끝 (줄무늬) | Torso → Tail_1 → Tail_2 | 세 토막이 이어져 출렁인다. 토막끼리 40px 겹침 |
| Leg_Far · Leg_Near | 먼 쪽 다리 · 가까운 쪽 다리 | Torso | 엉덩이 관절에서 돈다 |
| Arm_Far | 먼 쪽 팔 | Torso | |
| Torso | 몸통 (목 아래 ~ 엉덩이) + 어깨끈 | (뿌리) | 어깨끈은 몸통에 같이 그린다 |
| Basket_Back | 바구니 안쪽 벽 · 입구 안쪽 | Torso | |
| Soil | 흙 | Basket_Back | |
| Crop_Bulb | 양파 알뿌리 (얼굴 없는 맨 알뿌리) | Basket_Back | 흙 가운데에 꽂힘 (crop_socket) |
| Crop_Leaves | 양파 잎 | Crop_Bulb | 알뿌리 꼭대기에서 흔들린다 |
| Crop_Face_Normal · Crop_Face_Angry | 양파 얼굴 2종 (Front만) | Crop_Bulb | 겹쳐 놓고 하나만 켠다 |
| Basket_Front | 바구니 앞쪽 벽 · 테두리 | Torso | |
| Head | 머리 + 귀 (눈 · 입 없는 맨 얼굴) | Torso | 목에서 돈다 |
| Eyes_Open · Eyes_Closed | 눈 2종 (Front만) | Head | |
| Mouth | 입 (ω) (Front만) | Head | |
| Arm_Near | 가까운 쪽 팔 | Torso | |
| Arm_Near_Swipe | 할퀴기용 팔 — 발톱을 편 손 | Torso | Arm_Near와 바꿔 낀다 |

- Front에서는 바구니가 몸 **뒤**(등)에 있고 어깨끈이 가슴을 가로지른다. Back에서는 바구니가 몸 **앞**(카메라 쪽)에 있다. 그리는 순서는 parts.json의 order로.
- 좌우 뒤집으면 어깨끈 · 줄무늬가 반대가 된다 — **이번에는 괜찮다** (지난 요청의 "뒤집기 금지"를 이번 시험에서는 푼다).
- 무기 · 옷 · 모자 없음. 손에 무기를 쥘 자리(hand_socket)만 parts.json에 적는다.

## 2. 슬라임 (C01) — 팔다리 없는 적
캔버스 **512×512**, 피벗 (256, 440). 몸 크기: 폭 300 ~ 340 · 높이 220 ~ 260. 컨셉의 파란 슬라임 그대로.
파츠: Body (몸) · Highlight (윗면의 밝은 반사) · Face (눈 2개 + 입 — Front만).
보기: Front · Back (Back은 얼굴 없이 몸과 반사만).
이 적은 관절이 없다 — 게임이 몸을 늘이고 줄여서 움직인다. 그래서 **몸은 좌우 대칭에 가깝고 아랫변이 평평하게.**

## 3. 허수아비 (S1-4) — 팔다리 있는 적
캔버스 **1024×1024**, 피벗 (512, 900). 전체 높이 560 ~ 620 (고양이보다 조금 큼).
컨셉 ST1_Stage.png 왼쪽 위의 허수아비: 밀짚모자 · **어두운 얼굴에 노랗게 빛나는 눈** · 기운 겉옷 · 양팔을 벌린 막대 · 외다리 기둥.
파츠: Pole (기둥) · Torso (겉옷 몸통) · Arm_L · Arm_R (소매 + 짚 손) · Head (어두운 얼굴) · Eyes (노란 눈 — 따로, 게임이 빛나게 한다) · Hat (모자).
보기: Front · Back (Back은 눈 없이).

## 4. 자세 길잡이 (poses.json + Pose_*.png) — 파츠가 실제로 움직이는지 증명
캐릭터 · 보기마다, **납품한 파츠만 돌리고 옮겨서**(새로 그리지 않고) 아래 자세를 만든다. 스크립트로 합성할 것.
자세마다 poses.json에 파츠별 `rot`(도, 관절 점 중심, 반시계 +) · `move`[x, y] · `scale`[x, y] · `swap`(바꿔 낀 파츠 이름)을 적고, 합성 결과를 Pose_{이름}.png로 낸다.
게임은 이 숫자를 그대로 키프레임으로 쓴다 — 그러니 **자세가 예뻐 보일 때까지 숫자를 고칠 것.**

| 대상 | 자세 (괄호 = 장 수) |
|---|---|
| 고양이 Front · Back | Idle (2: 숨 들이쉼 · 내쉼) · Run (4: 착지 · 가라앉음 · 지나감 · 떠오름 — 몸통을 25도쯤 숙이고 팔다리를 크게) · Claw (3: 준비 · 휘두름 · 마무리 — Arm_Near_Swipe) · Dash (1: 몸을 길게 눕혀 뻗음) · Hit (1: 뒤로 젖힘, Eyes_Closed) |
| 슬라임 Front | Idle (2) · Hop (3: 웅크림 · 늘어남 · 착지 눌림) · Hit (1) — scale만으로 |
| 허수아비 Front · Back | Idle (2: 좌우로 기우뚱) · Hop (2: 기둥으로 콩 뜀) · Throw (3: 팔을 뒤로 · 던짐 · 마무리) · Hit (1) |

자세를 만들다가 구멍 · 뜬 외곽선 · 꺾인 관절이 보이면 **파츠 그림을 고친다** (그게 이 시험의 목적).

## 5. 밀밭 방 하나 (ST1-T01) — 분위기 시험
- 크기 **2560×1440**, 지난번 R8과 같은 형식: Back.png(불투명) · Front.png · Mask.png · Objects\ · Door_Closed 조각 · room.json · Preview.png · Mask_Check.png. 눕힌 정도(원이 1 : 0.8) · 96px = 게임 속 1유닛도 그대로.
- **픽셀아트가 아닌 칠한 그림.** 컨셉 ST1_Stage.png의 장면(돌담 마당 · 밀밭 · 풍차 · 헛간 · 등불 · 해 질 녘)을 도트 느낌 없이 부드럽게.
- 모양: **모서리가 둥근 네모 마당 하나.** 위쪽 가운데에 출구 문, 아래쪽에 입구 쪽문. 마당 안에 막는 물건 3 ~ 4개 (건초 더미 · 수레 · 화단), 등불 기둥은 담에 붙여서.
- 방 모양 규칙: 잦은 S자 물결 금지 · 밀밭은 담 바깥에만 · Mask는 그려진 담 밑동을 그대로 따라감 · 가느다란 물건은 막지 않음.
- **분위기**: 해는 화면 오른쪽 위 뒤편. 담 · 물건의 그림자가 왼쪽 아래로 길게. 등불 둘레에 따뜻한 빛 웅덩이. 먼 풍경(풍차 · 언덕)은 옅은 안개로 흐리게. 네 귀퉁이는 어둡게.
- **캐릭터가 설 바닥은 차분하게** — 걸을 수 있는 땅(풀 · 흙)은 채도 낮고, 밝기 변화가 작고, 무늬가 잘지 않게. 화려한 것은 전장 바깥에.

## 6. 비교 그림 (Compare.png 1920×1080 · Compare_Gray.png)
ST1-T01의 Back 가운데를 1:1로 잘라 바탕으로 하고, 캐릭터를 **화면 크기(원본의 1/4)** 로 줄여 올린다:
  고양이 Front · Back · Front 좌우 뒤집기 · Pose_Run 1장 · Pose_Claw 1장 / 슬라임 Front 2마리 / 허수아비 Front · Pose_Throw 1장
  그 위에 Front.png를 덮는다. 발밑에 어두운 타원 그림자를 하나씩 (비교 그림에만).
Compare_Gray.png = 같은 그림의 흑백 (밝기만으로도 캐릭터가 바닥에서 떨어져 보이는지 확인).
오른쪽 아래에 컨셉 ST1_Stage.png의 고양이를 같은 화면 크기로 잘라 붙여 나란히 비교.

## 7. 제작 기록 (production_log.md)
대상(고양이 Front · 고양이 Back · 슬라임 · 허수아비 · 방)마다: 그림을 몇 번 다시 뽑았나 · 파츠 나누기에 든 시간 · 자세 만들기에 든 시간 · 가장 어려웠던 점 · 다음에 같은 종류를 만들면 얼마나 걸릴지.
(이 시험의 세 번째 질문 "한 종에 얼마나 드나"의 답이다. 꾸미지 말고 그대로.)

## 파일
작업은 Art\Work 규칙대로 (Work\README.md). 사용자가 최종 승인하면 아래 자리에:
Art\Final\Illust_Test_v1\
  Cats\CAT1\Front\{파츠}.png · parts.json · poses.json · Pose_*.png · Assembled.png     (Back도 같은 구성)
  Enemies\C01\Front\ · Back\      Enemies\S1-4\Front\ · Back\
  Rooms\ST1\ST1-T01\  (R8 형식)
  Compare.png · Compare_Gray.png · production_log.md

parts.json (보기마다):
  { "canvas": [1024, 1024], "pivot": [512, 880],
    "parts": [ { "name": "Torso", "parent": null, "pivot": [x, y], "order": 5 }, … ],   ← order는 뒤에서 앞으로
    "sockets": { "crop_socket": [x, y], "hand_socket": [x, y] } }
- 좌표는 캔버스 왼쪽 위가 (0, 0). Assembled.png = 모든 파츠를 order대로 겹친 기본 자세 (눈은 Eyes_Open, 얼굴은 Normal, 팔은 Arm_Near).

## 합격 기준 (측정 가능)
- [ ] 캔버스 크기: 고양이 · 허수아비 1024×1024, 슬라임 512×512. 한 보기의 모든 파츠가 같은 크기, 배경 알파 0
- [ ] 파츠 이름 · 개수가 표와 같음 (고양이 Front 20개 · Back 15개 — 눈 · 입 · 양파 얼굴은 Front만)
- [ ] 파츠를 order대로 겹친 결과 = Assembled.png (다른 픽셀 0개)
- [ ] 고양이 Assembled의 불투명 영역 높이 530 ~ 580px, 발바닥 맨 아래가 피벗 y ± 6px
- [ ] 겹침: 부모가 있는 모든 파츠는 자기 관절 점 둘레 반지름 40px 원 안이 80% 이상 불투명 (가려진 곳까지 그렸는지)
- [ ] 관절 구멍 검사: 팔 · 다리 · 머리 · 꼬리 파츠를 관절 점 중심으로 ±35도 돌려 겹쳤을 때, 기본 자세의 실루엣 안쪽에 새로 생기는 투명 구멍이 200px² 이하
- [ ] 외곽선: Assembled 실루엣 바깥 테두리에서 어두운 색(밝기 25% 이하) 두께가 10 ~ 14px인 구간이 둘레의 85% 이상
- [ ] 색: Assembled를 1/4로 줄였을 때 색 군집(비슷한 색 묶음)이 캐릭터당 24개 이하 (평평한 색인지)
- [ ] poses.json의 숫자로 파츠를 다시 합성한 결과 = Pose_*.png (다른 픽셀 1% 이하). 자세 수가 표와 같음
- [ ] 방: 크기 2560×1440, Mask 색 3가지뿐 · 흰 영역 한 덩어리 · 넓이 30 ~ 55% · 사방 80px 띠에 흰 픽셀 없음 · 문턱 앞 흰 폭 200px 이상
- [ ] 읽힘: Compare_Gray.png에서 각 캐릭터 몸의 평균 밝기와 그 발밑 둘레 200px 바닥의 평균 밝기 차이가 **20%p 이상**
- [ ] production_log.md에 다섯 대상 모두 기록

## 하지 말 것
- Art\Work의 v3 픽셀 작업 · Art\Reference의 파일 수정
- 프레임을 한 장씩 그린 애니메이션 시트 만들기 (이번 시험은 파츠 + 자세 숫자뿐)
- 픽셀아트로 그리거나, 픽셀 그림을 키워서 쓰기
- 범위 밖 (다른 고양이 · 다른 작물 · 다른 적 · 보스 · UI)
- 캐릭터에 발밑 그림자 · 빛 번짐 · 배경을 같이 그려 넣기
```

**오면 게임 세션이 할 일**: 합격 기준 재기 → 시험용 가져오기 작성 (`parts.json` → 파츠 계층 프리팹, `poses.json` → 애니메이션 키프레임) → 시험 씬에서 화면 필터를 부드럽게(픽셀 퍼펙트 끔) → 고양이 대기 · 달리기 · 할퀴기 · 대쉬, 허수아비 던지기를 재생하고 슬라임은 코드로 늘이고 줄이기 → 방 가져오기 → **세 가지 답**(읽힘 · 움직임 · 한 종에 드는 품)을 화면 캡처와 함께 보고 → 사람이 그림 방식 결정 ([STATUS](../STATUS.md) 결정 1). 기존 가져오기 메뉴 3종은 건드리지 않는다.

---

## R10. 밀밭 방 모양 고치기 — 물결 모양을 곧게, 밀밭은 전장 밖으로 (`Rooms/ST1` R02 · R03 · R04)

R8 방을 해 보니: ① 물결치는 경계 때문에 공간이 휘어 보임 ② 모든 방이 곡선뿐 — 곧은 방도 있었으면 ③ 밀밭이 전장 안으로 파고든 방이 있음 ④ 판정과 그림이 어긋난 곳이 있음.
방 3개의 모양을 고치고, **방 모양 규칙**을 정한다 (앞으로 모든 스테이지에 적용). 곡선과 대각선은 자유 — 막는 것은 잦은 S자 물결뿐.

```text
# 요청: ST1 밀밭 방 3개(R02 · R03 · R04)의 모양 고치기 — 물결을 곧게, 밀밭은 전장 밖으로

## 배경
지난번에 받은 밀밭 방 6개(Art\Final\Rooms\ST1)는 게임에 들어가 있다. 그림체·크기·문·입구는 좋다.
실제로 걸어 다녀 보니 방의 **모양**에서 네 가지가 걸린다.

1. 공간이 휘어 보인다 — 담·울타리가 물결(S자)로 이어지면 담의 앞면이 향하는 방향이 계속 바뀐다.
   한 화면 안에서 보는 각도가 자리마다 다른 것처럼 느껴져, 땅이 울렁이는 것 같다. (R03의 구불구불한 길, R04의 지그재그 언덕)
2. 구불구불한 방뿐이다 — 곡선은 좋지만, 곧게 뻗은 길이나 네모난 마당 같은 방도 섞여 있어야 한다.
3. 밀밭이 전장 안에 있다 — R02에서 밀밭이 쐐기 모양으로 전장 한가운데까지 들어와 있다 (위쪽 V자, 아래쪽 삼각형).
   지나갈 수 없는데 바깥 풍경과 같은 그림이라 "저기는 왜 못 가지?"가 된다.
4. 판정과 그림이 어긋난다 — R02는 판정 지도가 타원 두 개인데 담은 다른 곡선으로 그려져, 풀밭 한가운데에 보이지 않는 벽이 생기거나 담 그림 위로 걸어갈 수 있다.

## 먼저 볼 것
C:\workspace\claude\Game_Develop\OnionCat\Art\Final\Rooms\ST1\
  ST1-R01 · ST1-R05 · ST1-BOSS   ← 고치지 않는다. 그림체·밝기·문·입구·파일 형식의 기준
  ST1-R02 · ST1-R03 · ST1-R04   ← 이번에 고칠 방 (지금 파일은 *_v1 이름으로 남기고 새로 만든다)
파일 형식(Back · Front · Mask · Objects · Door_Closed · room.json · Preview)과 room.json의 항목은 **지금 것과 똑같이**.

## 방 모양 규칙 (이번부터 모든 방에 적용)
### A. 모양은 자유 — 잦은 S자 물결만 피한다
- 경계(담·울타리)는 곡선이어도, 대각선이어도, 곧아도 된다. 방향이나 각도의 제한은 없다.
  둥근 마당, 콩팥 모양, 크게 휘는 길, 네모난 마당, 일자 길 — 방마다 다르게 섞는다 (모든 방이 구불구불하지만 않으면 된다).
- 피할 것은 하나: **한 변이 안으로 굽었다 밖으로 굽었다를 짧은 간격으로 되풀이하는 물결.**
  굽이가 잦으면 담의 앞면이 향하는 방향이 계속 바뀌어 땅이 울렁이는 것처럼 보인다.
  → 한 변에서 굽는 방향이 바뀌는 것은 600px에 한 번까지. 굽이는 크고 완만하게 (호의 반지름 400px 이상).
- 담·울타리의 앞면 높이와 돌 크기는 어느 방향에서나 같게. 휘어진 담도 곧은 담과 같은 높이로.
- 바닥의 흙길도 담을 따라 잘게 출렁이지 않게 — 길은 큰 흐름 하나로.

### B. 밀밭(바깥 풍경)은 전장 바깥에만
- 전장을 둘러싼 담·울타리의 **안쪽에는 밀밭을 그리지 않는다.** 밀밭이 전장 안으로 파고드는 쐐기·섬 금지.
- 전장을 나누거나 좁히고 싶으면 담·울타리·건초 더미·화단·웅덩이 같은 "물건"으로 한다.

### C. 판정 지도는 그림을 따라 그린다
- Mask의 흰 영역 경계는 **그려진 담·울타리의 밑동 선을 그대로** 따라간다. 도형(타원·네모)으로 대충 그리지 않는다.
- 흰 영역 경계 바로 바깥 20px 안에는 반드시 담·울타리·물건 같은 "막는 것"이 그려져 있을 것. 풀밭 위의 보이지 않는 벽 금지.
- 반대로, 담·울타리·물건 그림 위에는 흰 픽셀이 없을 것.
- **경계선은 매끈하게.** 문·입구를 넣을 때 네모난 조각을 붙여 넣지 말 것 — 지난번 판정 지도는 문 자리가 네모난 턱으로 붙어 있어 캐릭터가 모서리에 걸렸다. 문턱도 경계선의 흐름에 자연스럽게 이어지게 그린다.
- **얇은 물건은 막지 않는다.** 등불 기둥·푯말·문기둥처럼 가느다란 것의 밑동은 검정으로 칠하지 않는다 (캐릭터가 그냥 지나간다). 검정으로 막는 것은 화단·건초 더미·수레처럼 한 변이 60px이 넘는 덩어리뿐.
  전장 한가운데에 서 있는 가느다란 기둥은 되도록 두지 않는다 — 등불 기둥은 경계(담·울타리)에 붙여 세운다.

### D. 가리는 것은 Front에
- 캐릭터가 그 **뒤에 설 수 있는데** 캐릭터보다 키가 큰 것(아래쪽 경계의 담·울타리, 그 앞의 밀 이삭)은 Front에.
- 전장 안의 키 있는 물건은 지금처럼 Objects에 (깊이 200px이 넘으면 앞·뒤 두 장).

## 고칠 방
| 방 | 크기(px) | 지금 | 새 모양 |
|---|---|---|---|
| ST1-R02 | 2560×1440 | 타원 두 개 + 밀밭 쐐기 두 개 | **네모난 마당 두 개가 짧은 통로로 이어진 모양.** 왼쪽 마당(약 950×800) — 통로(폭 300 · 길이 250) — 오른쪽 마당(약 950×800). 통로 양옆은 낮은 돌담. 밀밭 쐐기는 없앤다. 웅덩이(파랑)는 왼쪽 마당에 그대로 |
| ST1-R03 | 3840×1080 | 구불구불한 수레길 | **일자로 곧게 뻗은 수레길.** 폭 420 ~ 480px의 긴 네모. 중간 두 군데만 위쪽으로 네모나게 넓어진 쉼터(각 700×250). 흙길 자국도 곧게. 입구 왼쪽 끝 · 출구 오른쪽 끝 위 |
| ST1-R04 | 1920×2160 | 지그재그로 굽은 언덕길 | **크게 한 번 휘어 올라가는 언덕길.** 아래 마당 → 한쪽으로 완만하게 휘는 길(굽이는 한두 번, 큰 호로) → 위 마당. 지금처럼 좌우로 여러 번 꺾이는 지그재그는 없앤다. 입구 맨 아래 · 출구 맨 위 |

- 방마다 등불 기둥·물건·적 구역·소품 자리는 새 모양에 맞게 다시 놓는다 (개수는 지금과 비슷하게).
- 문·입구는 지금 규격 그대로 (열린 문은 Back에 + 닫힌 문짝 조각 closed_at, 문턱 앞 폭 220px 이상, 입구 쪽문 + entry).

## 추가로 낼 것 (방마다)
- Mask_Check.png: Back + Front 위에 흰 영역의 경계선을 빨간 2px 선으로 겹친 그림 (판정이 그림을 따라가는지 확인용)

## 합격 기준 (측정 가능)
- [ ] 방 3개 × (Back · Front · Mask · Preview · Mask_Check) 크기가 표와 같음, Back 투명 0, Front·Objects 알파 0/255, Mask 색 3가지뿐, 흰 영역 한 덩어리
- [ ] 흰 영역 넓이 30 ~ 55%, 사방 80px 띠에 흰 픽셀 없음, 문턱 앞 흰 폭 200px 이상 (게임의 가져오기 도구가 잰다)
- [ ] 물결 검사: 흰 영역 외곽선의 어느 한 변에서도 "안으로 굽었다 밖으로 굽는" 방향 전환이 600px 안에 2번 넘게 나오지 않음 (문·입구·모서리 주변 제외)
- [ ] 흰 영역 안에 밀밭 그림 없음 (전장 안쪽 = 풀·흙·물건뿐)
- [ ] Mask_Check.png에서 빨간 선이 담·울타리 밑동과 20px 이내로 붙어 있음 (전 구간)
- [ ] R01 · R05 · BOSS 폴더는 바뀌지 않음

## 하지 말 것
- R01 · R05 · BOSS와 Rooms 밖의 파일 수정
- 그림체·눕힌 정도(원이 1:0.8)·픽셀 밀도 바꾸기
```

**오면 게임 세션이 할 일**: 가져오기(합격 기준 자동 측정) → 세 방을 화면으로 확인 → 이 "방 모양 규칙"을 다른 스테이지 요청의 표준으로.

---

## R9. 기준 고양이 다시 그리기 — 컨셉 그림의 고양이로 (`Cats_v2/CAT1`)

지금 고양이는 컨셉 그림의 고양이와 자세·바구니·크기·외곽선이 다르다. 고양이 한 마리(CAT1 + 양파)를 컨셉대로 다시 그려 **모든 캐릭터의 새 기준**으로 삼는다.
이것이 합격하면 같은 기준으로 나머지 고양이 7마리 · 작물 7종 · 동작(할퀴기·대쉬) · 적 · 보스를 주문한다.

```text
# 요청: 기준 고양이(CAT1 "새벽" + 양파)를 컨셉 그림의 모습으로 다시 그리기 — 대기 · 달리기, 4방향

## 배경
픽셀아트 2인 협동 액션 게임. 고양이 한 마리가 등에 작물을 심은 바구니를 메고 다닌다 (고양이 = 1P, 작물 = 2P, 한 몸).
지금 게임에 들어 있는 고양이(Art\Final\Cats)는 컨셉 그림의 고양이와 "어딘가 다르다". 나란히 놓고 보면 차이는 이렇다:
  ① 자세 — 컨셉은 몸을 앞으로 숙이고 뛰는 날쌘 짐승. 지금은 똑바로 선 2등신 인형
  ② 바구니 — 컨셉은 몸통만 한 짚 바구니를 등에 멤. 지금은 작은 화분을 배 앞에 안음
  ③ 작물 — 컨셉은 고양이 머리만 한 양파가 머리 위로 솟음. 지금은 머리의 1/3 크기로 가슴 앞에 묻힘
  ④ 크기 — 컨셉은 전체 실루엣이 약 120~135px. 지금은 약 96px
  ⑤ 선·명암 — 컨셉은 굵고 어두운 외곽선에 센 명암. 지금은 1px 외곽선에 평평한 명암
     (새 배경은 부드럽게 칠한 큰 그림이라, 가는 선의 작은 캐릭터는 그 위에서 약해 보인다)
이 다섯 가지를 모두 컨셉 쪽으로 옮긴다. 고양이의 "얼굴 인상"(주황·흰 털, 까만 타원 눈, ω 입)은 지금 것과 컨셉이 같으니 그대로 살린다.

## 먼저 볼 것
C:\workspace\claude\Game_Develop\OnionCat\Art\
  Concepts\Stage_Boss_Explorations_v1\ST1_Stage.png · ST2_Stage.png · ST3_Stage.png · ST4_Stage.png · ST5_Stage.png · ST6_Stage.png · ST1_B7.png
      ← 화면 가운데의 고양이 7컷이 목표. 7컷을 잘라 3배로 키워 나란히 놓고 시작할 것 (공통점 = 지켜야 할 것)
  Final\Cats\CAT1\ (Idle · Walk · Reference) + Final\Cats\README.md
      ← 지금 고양이와 **파일 형식**. 형식(파츠 이름·시트 배치·manifest)은 그대로 따르고 그림만 새로
  Final\Crops\attachment_config.json   ← 작물이 꽂히는 자리(소켓)를 프레임마다 적는 방식
  Final\Rooms\ST1\ST1-R01\Back.png     ← 이 고양이가 설 새 배경 (비교 그림의 바탕으로 쓸 것)

## 이번에 만들 것 (범위)
CAT1 한 마리 + 양파(CR1) 하나. 동작은 대기(Idle)와 달리기(Walk 파일 이름을 그대로 쓰되 내용은 달리기) 두 가지, 방향은 SW · SE · NW · NE.
할퀴기·대쉬·나머지 고양이·나머지 작물은 이 결과가 합격한 뒤 따로 주문한다 — 이번에 그리지 않는다.

## 1. 전체 비율과 크기 (대기 자세, 96px = 게임 속 1유닛, 화면 1920×1080에 확대 없이 표시)
| 부위 | 크기(px) | 설명 |
|---|---|---|
| 고양이 키 (귀 끝 ~ 발바닥) | 96 ~ 104 | 지금 86 → 약 1.15배 |
| 머리 (귀 포함) | 높이 52 ~ 58 · 폭 60 ~ 66 | 키의 절반을 조금 넘는 큰 머리 (2등신보다 조금 길게: 머리 1 : 몸 0.85) |
| 몸통 + 다리 | 높이 44 ~ 50 | 몸통이 길쭉하게 보이고 다리가 따로 보임 |
| 바구니 | 폭 52 ~ 60 · 높이 46 ~ 54 | 고양이 몸통과 같거나 조금 큼 |
| 양파 알뿌리 | 폭 34 ~ 40 · 높이 30 ~ 36 | 고양이 머리 폭의 55 ~ 60% |
| 양파 잎 | 알뿌리 위로 26 ~ 34 | 잎 3 ~ 5가닥, 알뿌리 높이와 비슷한 길이 |
| **전체 실루엣** (잎 끝 ~ 발바닥) | 높이 124 ~ 134 · 폭 110 ~ 125 | 양파 잎 끝이 고양이 귀보다 24 ~ 32px 높이 솟음 |

## 2. 얼굴
- 눈: **까만 세로 타원** (폭 5 · 높이 7px), 하이라이트 없음 또는 왼쪽 위 1px. 두 눈 사이가 넓다 (눈 중심 간격 22 ~ 26px, 정면에 가까운 방향에서).
  눈은 주황 털과 흰 털의 경계선 바로 위에 걸친다. 눈썹·속눈썹 없음.
- 코: 눈보다 조금 아래 한가운데, 분홍빛 갈색 2×1px.
- 입: 코 바로 아래 작은 "ω" (폭 5 ~ 6px, 1px 선). 기본 표정은 입꼬리가 살짝 올라간 **씩씩하고 신난 얼굴** — 멍하거나 졸린 얼굴 금지.
- 볼: 양쪽 볼 끝에 털이 삐죽 2가닥 (실루엣이 톱니처럼 2단). 볼 터치(홍조)는 3×2px 이하로 아주 옅게, 없어도 됨.
- 귀: 뾰족한 삼각형 (높이 14 ~ 16px), 머리 양 끝에 넓게 벌어져 서 있고 살짝 바깥을 봄. 귀 안쪽은 분홍. 귀 끝은 1px 둥글림.
- 수염: 그리지 않거나 볼 끝에 1px 점 2개 정도 (긴 수염 선 금지 — 작은 크기에서 지저분해짐).

## 3. 털 무늬 (주황 얼룩 + 흰색)
- 주황: 머리 위쪽(이마 ~ 눈높이) · 귀 바깥 · 등 · 팔다리 위쪽 · 꼬리.
- 흰색: 눈 아래 얼굴 전체(주둥이·볼·턱) · 가슴 · 배 · **네 발 끝(양말)** · **꼬리 끝**.
- 이마 가운데에 흰 줄이 주둥이에서 위로 가늘게 올라간다 (블레이즈 — 폭 4 ~ 6px, 눈썹 높이까지).
- 진한 주황 줄무늬: 이마 위 2 ~ 3줄, 등 2줄, 꼬리 2줄. 짧고 굵게 (가는 줄 여러 개 금지).

## 4. 몸 · 팔다리 · 꼬리
- **자세의 핵심: 앞으로 숙인 몸.** 대기 때도 몸통이 10 ~ 15도 앞으로 기울고 무릎이 살짝 굽은 "곧 튀어 나갈" 자세. 차렷 자세·배 내밀고 선 자세 금지.
- 두 발로 서지만 사람처럼 곧지 않다. 엉덩이가 뒤로 빠지고 가슴이 앞으로 나온 짐승의 몸.
- 팔: 굵기 8px · 길이 14 ~ 18px의 짧은 원통. 끝은 손가락 없는 둥근 벙어리장갑 발 (흰색). 몸통에서 **떨어져 보이게** — 대기 때는 양옆으로 살짝 벌림.
- 다리: 굵기 10px. 발은 타원 (폭 12 · 높이 7px), 흰 양말. 두 다리 사이에 틈이 보인다.
- 꼬리: 길이 30 ~ 36px · 굵기 8px. 엉덩이에서 위로 S자로 말려 올라가고 끝 8px이 흰색. 바구니 아래로 비어져 나와 보인다.
- 어깨끈: 갈색 2px 끈이 한쪽 어깨에서 반대쪽 옆구리로 가슴을 가로지른다 (바구니를 멘 끈). 앞에서 보이는 방향(SW·SE)에서 반드시 보일 것.

## 5. 바구니 (등에 멘 짚 바구니)
- 위가 살짝 넓은 통 모양, 바닥은 둥글다. **엮은 결이 보여야 한다**: 가로 줄 4px 간격 + 어긋난 세로 눈금. 갈색 4단계.
- 입구 테두리는 5 ~ 6px 굵기의 한 단 밝은 띠. 입구 안쪽에 어두운 흙이 보이고 거기서 양파가 솟는다.
- 위치: 어깨 높이에서 엉덩이 높이까지 등에 붙는다. 바구니 폭의 60%가 등 뒤로 튀어나온다. 몸이 숙이면 바구니도 같이 기운다.
- **4방향 모두 등에.** 남쪽(SW·SE)에서는 고양이 뒤로 바구니의 옆·윗면과 양파가 보이고, 북쪽(NW·NE)에서는 바구니가 앞에 크게 보이고 그 위로 고양이의 귀와 뒤통수가 솟는다.
- 지금처럼 배 앞에 안거나 손으로 받치지 않는다. 손은 비어 있다.

## 6. 양파 (CR1)
- 흰 알뿌리가 바구니 입구에서 **절반 넘게 올라와** 있다. 아래가 통통하고 위가 살짝 좁은 물방울을 뒤집은 모양, 세로로 옅은 결 2 ~ 3줄.
- 얼굴: 까만 점눈 (3×3px) 두 개 + 작은 입 (3px). 기본 표정은 **장난기 있는 자신만만한 얼굴** (컨셉 ST1처럼 눈꼬리가 살짝 올라간 것도 좋다). 고양이와 같은 쪽을 본다.
- 잎: 선명한 초록 3 ~ 5가닥이 위로 뻗다가 끝이 바깥으로 휜다. 잎 가운데에 밝은 줄 1px.
- 북쪽(NW·NE)에서는 양파의 뒷모습 (얼굴 없이 알뿌리와 잎).

## 7. 선과 색 — 지금 기준에서 **바뀌는 것**
(Art\ART_STANDARDS.md의 "외곽선 1픽셀 · 고양이 24색"은 이 요청에서 아래처럼 바뀐다. 나머지 항목 — 흐림·반투명 금지, 색 얼룩 정리 — 은 그대로.)
- **바깥 실루엣 외곽선 2px**, 색은 검보라 (#24122A 근처). 고양이·바구니·양파·꼬리를 합친 전체 실루엣을 두른다.
- 안쪽 선(팔과 몸의 경계, 바구니와 몸의 경계, 얼굴과 귀의 경계)은 1px, 검정이 아니라 **그 자리 색의 어두운 버전**.
- 명암 3단계 + 하이라이트 1단계: 재질마다 기본색 · 그림자 · 깊은 그림자 · 밝은 점. 그림자는 아래쪽과 바구니 밑.
  빛은 화면 왼쪽 위에서 온다 (4방향 모두 같은 쪽).
- 색 수: 고양이 + 바구니 + 양파 합쳐 32색 이내.
- 알파는 0과 255뿐. 흐림·반투명 안티에일리어싱·디더링 금지.
- 발밑 그림자는 그리지 않는다 (게임이 붙인다).

## 8. 방향 (4방향, 좌우 반전으로 때우지 말 것 — 어깨끈·줄무늬가 반대로 되므로 따로 그린다)
- SE (오른쪽 아래를 봄): 몸은 오른쪽을 향한 옆모습에 가깝고, 얼굴은 화면 쪽으로 3/4 돌아 두 눈이 다 보인다. 바구니는 왼쪽 뒤.
  → 컨셉의 "오른쪽으로 달리는 고양이"가 이 방향이다.
- SW: SE의 좌우 대칭 구도 (왼쪽 아래를 봄).
- NE (오른쪽 위를 봄): 뒤에서 3/4. 뒤통수와 오른쪽 볼·귀가 보이고 눈은 한쪽만 조금. 바구니가 화면 앞쪽에 크게.
- NW: NE의 좌우 대칭 구도.

## 9. 동작
### 대기 (Idle) — 6프레임, 시간 320 · 280 · 120 · 280 · 360 · 440ms (지금과 같음)
- 숨쉬기: 가슴이 1px 오르내린다. 발은 움직이지 않는다 (6프레임 내내 발바닥 위치가 같음).
- 바구니는 몸보다 1프레임 늦게 1px 따라 움직인다. 양파 잎은 2px 폭으로 느리게 흔들린다.
- 3번째 프레임에서 한쪽 귀가 1 ~ 2px 까딱, 5번째 프레임에서 눈을 감는다 (가로 1px 선). 꼬리 끝이 좌우로 3px 흔들린다.

### 달리기 (파일 이름은 Walk) — 8프레임, 각 80ms
- 몸통을 25 ~ 30도 앞으로 숙인다. 컨셉의 달리는 자세 그대로: 한 팔은 앞으로 뻗고 반대 팔은 뒤로, 다리는 크게 벌어져 뒷발이 땅을 찬다.
- 8프레임 = 두 걸음. 착지 → 가라앉음 → 지나감 → 떠오름을 두 번. 몸 전체가 위아래로 3px 움직인다.
- 꼬리는 뒤로 길게 뻗어 출렁인다. 바구니는 1프레임 늦게 2px 튄다. 양파는 바구니와 같이 튀고 잎은 뒤로 눕는다. 양파 표정은 신난 얼굴.
- 귀는 뒤로 살짝 젖힌다.

## 10. 파일 (지금 형식 그대로, 새 폴더에)
Art\Final\Cats_v2\CAT1\   ← 기존 Art\Final\Cats는 건드리지 않는다
  Idle\PNG\  CAT1_Idle_{Tail, Body_No_Tail, Pot_Back, Soil, Crop, Pot_Front, Mounted}_4dir.png
  Walk\PNG\  CAT1_Walk_{같은 7장}_4dir.png
  Idle\manifest.json · Walk\manifest.json
  Reference\CAT1_Reference_4dir.png   (4방향 대기 첫 프레임을 한 줄로)
  Compare.png                          (아래 "비교 그림")
- **셀 크기 192×192** (지금 128에서 키움). 시트: 열 = 프레임, 행 = SW · SE · NW · NE. 대기 1152×768, 달리기 1536×768. 여백·자르기 없음.
- **피벗 (96, 168)** = 두 발바닥 사이 가운데 (셀의 왼쪽 위가 (0,0)). 모든 파츠·모든 프레임이 같은 피벗.
- 파츠 이름은 지금 그대로 (게임 코드가 이 이름으로 읽는다). 내용만 이렇게:
  Tail = 꼬리 · Body_No_Tail = 꼬리 뺀 몸(머리·팔다리·어깨끈) · Pot_Back = 바구니 뒤쪽 벽과 입구 안쪽 · Soil = 흙 · Crop = 양파 · Pot_Front = 바구니 앞쪽 벽과 테두리 · Mounted = 전부 합친 것
- manifest.json에 지금과 같은 항목 + 방향별 그리는 순서(sorting_order_back_to_front)를 적는다. 바구니가 등으로 갔으니 순서를 다시 정할 것:
  남쪽(SW·SE) = 바구니·양파가 몸 뒤 / 북쪽(NW·NE) = 몸이 바구니 뒤, 꼬리는 바구니보다 뒤·몸보다 앞이어도 됨.
- manifest.json에 "crop_socket": 방향별·프레임별 [x, y] = 흙 한가운데 맨 아래 (작물 뿌리가 꽂히는 점). 나중에 다른 작물을 이 점에 꽂는다.
- 파츠를 순서대로 겹치면 Mounted와 픽셀 단위로 같아야 한다.

## 11. 비교 그림 (Compare.png, 1920×1080)
Final\Rooms\ST1\ST1-R01\Back.png를 바탕으로, 확대 없이 1:1로:
  왼쪽: 지금 고양이 (Final\Cats\CAT1 대기 SE 합성)
  가운데: 새 고양이 대기 4방향 + 달리기 SE 3프레임
  오른쪽: 컨셉 ST1_Stage.png의 고양이를 잘라 화면 폭 1920 기준 크기로 맞춘 것 (원본의 1.148배)
세 가지의 키·굵기·인상을 한눈에 비교할 수 있게.

## 합격 기준 (측정 가능)
- [ ] 시트 크기: 대기 1152×768 · 달리기 1536×768, 파츠 7장씩, 알파 값은 0과 255뿐
- [ ] 대기 첫 프레임 합성(Mounted)의 불투명 영역: 높이 124 ~ 134px · 폭 110 ~ 125px (4방향 각각)
- [ ] 고양이만(Body_No_Tail)의 높이 96 ~ 104px, 양파(Crop)의 맨 위가 고양이 맨 위보다 24 ~ 32px 높음
- [ ] 바구니(Pot_Back + Pot_Front)의 폭 52 ~ 60px
- [ ] 합성 실루엣의 바깥 테두리: 어두운 색(밝기 25% 이하)이 **두께 2px**인 구간이 둘레의 90% 이상
- [ ] 합성 색 수 32 이하
- [ ] 대기 6프레임 동안 발바닥 맨 아랫줄의 y가 같고(±0), 피벗 x에서 좌우 발까지 거리가 같음(±2px)
- [ ] 파츠를 manifest 순서로 겹친 결과 = Mounted (다른 픽셀 0개)
- [ ] 남쪽 2방향에서 어깨끈이 보이고, 4방향 모두 바구니가 등 쪽에 있음 (배 앞에 없음)
- [ ] SW와 SE가 서로의 단순 좌우 반전이 아님 (어깨끈 방향이 같은 어깨에서 시작)
- [ ] Compare.png에서 새 고양이의 전체 높이가 컨셉 고양이(1.148배 한 것) 높이의 90 ~ 110%

## 하지 말 것
- Art\Final\Cats · Art\Final\Crops · Art\Concepts의 파일 수정
- 이번 범위 밖의 것 그리기 (다른 고양이·다른 작물·할퀴기·대쉬)
- 128px 그림을 확대해서 192px 셀에 넣기 (픽셀 밀도가 달라진다 — 새 크기로 새로 그릴 것)
- 무기·옷·모자 추가 (CAT1 "새벽"은 맨몸 + 바구니)
```

**오면 게임 세션이 할 일**: 합격 기준 재기 → 새 크기로 가져오기(셀 192 · 피벗 · 소켓) → 충돌체·발밑 그림자·탄창 표시를 새 크기에 맞춤 → 그려진 방에서 컨셉과 비교 → 나머지 고양이·작물·동작 주문.

---

## 끝난 요청 · 보류

| 번호 | 요청 | 결과 |
|---|---|---|
| R8 | 밀밭 방 한 벌 — `ST1-R01`~`R05` + `ST1-BOSS` (크기 1920×1080 · 2560×1440 · 3840×1080 · 1920×2160 · 3200×1800, 열린 문은 Back에 + 닫힌 문짝 조각 `closed_at`, 문턱 폭, 입구 `entry`) — **그려진 방의 표준 형식**. 프롬프트 전문은 문서 저장소 커밋 `8fcfffce`의 이 파일 | 2026-11-14 도착 · 합격 (6개 방 모두 크기·판정 지도 색·넓이·가장자리·문턱 폭 268~554px·자리 통과) · 게임 연결 유니티 `daf8c3d` |
| R7 | 그려진 방 시험분 — 밀밭 전투방 `ST1-R01` + 보스방 `ST1-BOSS` (Back·Front·Mask·Objects·room.json) | 2026-11-14 도착 · 합격 (크기·판정 지도 색·걸을 수 있는 넓이 41.5% / 48.5%·가장자리 띠·자리 전부 통과) · 게임 연결 유니티 `7b0324d` |
| R4~R6 | 돌담 조각 · 옆벽 출구 문 · 고정 장소 건물 크기 | **보류 (보내지 않음)** — 2026-11-14 방을 "그려진 장면" 방식(R7)으로 바꾸기로 해서 필요 없어짐. 프롬프트는 문서 저장소 커밋 `be9f1eda`에 남아 있음 |
| R3 | 바깥 풍경 소품 (`BG-ST*-SCENERY` — 스테이지마다 10개: 큰 것 3 · 중간 3 · 낮고 긴 것 2 · 작은 것 2, 발밑 피벗) | 2026-11-13 도착 · 합격 (60장 크기 일치, 알파 0/255, 피벗·높이 기준 통과) · 게임 연결 유니티 `5247da3` |
| R2 | 곡선 벽 띠 · 바닥 무늬 (`BG-ST*-SHAPE` — Wall_Face 512×96 · Wall_Cap 512×48 · Block_Top 128 · Floor_Fill 512 · Outside_Fill 512) | 2026-11-13 도착 · 합격 (30장 크기 일치, 알파 0/255, 투명 0, 이음매 일치) · 게임 연결 유니티 `c38b4b4` (구덩이도 곡선으로) |
| R1 | 이어지는 지형 타일(Terrain_1·2)의 가장자리를 바닥과 자연스럽게 | 2026-11-13 도착 · 합격 (12세트 모두 알파 0/255, 경계 깊이 7~21px, 이음매 일치, 가운데 변주 2장) · 게임 연결 유니티 `e79a1ad` |
