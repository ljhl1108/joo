# 키워드 용어집 툴팁 시스템

리서치 날짜: 2026-12-27

## 개요
장비 설명에 나오는 "화상", "벽꽝", "야성 게이지" 같은 용어에 마우스(또는 패드 커서)를 올리면 설명이 뜨는 시스템(슬레이 더 스파이어·모닝스타 방식). 효과가 조합형인 OnionCat에서 초보 플레이어의 이해 비용을 크게 줄인다. 설명 문장에 용어 사전을 한 군데에 두고 재사용하므로 번역·수정도 한 곳에서 끝난다.

## Unity 구현 방법
1. 용어 표 `Keywords` (ScriptableObject 또는 CSV): `id, 표시이름, 색, 설명`.
2. 설명 문자열에 `[[burn]]` 같은 표식을 쓰고, 표시 직전에 TMP 링크로 치환: `<link="burn"><color=#ff8844>화상</color></link>`.
3. 툴팁 UI: `TMP_TextUtilities.FindIntersectingLink(tmp, pointerPos, camera)`로 포인터 아래 링크 id를 찾아 `OnPointerMove`에서 처리. 링크가 바뀔 때만 툴팁 내용 갱신(매 프레임 문자열 생성 금지).
4. 패드: 장비 슬롯에 선택(포커스)이 있을 때 한 버튼(예: 방향키 아래)으로 이 설명의 용어 목록을 순서대로 열기.
5. 같은 설명 안의 용어 목록을 자동 수집해 툴팁 하단에 "관련 용어" 칩으로 나열하면 링크 위치를 맞추기 어려운 패드에서도 읽을 수 있다.
6. 화면 가장자리에서 툴팁이 잘리지 않게 피벗을 위치에 따라 반전.

## OnionCat 적용 포인트
- 장비 화면(`Inventory`)·보상 선택(`UpgradeSelectUI`)의 효과 문구에 적용. `GearEffect`(발동→행동→대상)의 문구 생성부에서 용어를 표식으로 감싸면 자동.
- 용어 후보: 화상·감속·기절·벽꽝·야성 게이지·합동 게이지·세트 단계. `EnemyBase.Status.cs` 상태이상과 id 일치시켜 코드와 용어집이 어긋나지 않게.
- 한글 우선 규칙: Galmuri 폰트 링크 밑줄은 TMP `<u>` 사용, 이 폰트의 글리프 지원 확인.
- 협동 이점: 한 명이 읽고 다른 사람에게 설명해줘야 하는 상황이 줄어듦. 두 플레이어가 동시에 고르는 보상 화면은 각자 영역에서만 툴팁이 뜨게 분리.
- 첫 등장 용어는 말하는 책이 한마디 소개(`StoryLines`, 용어집과 문구 공유).

## 참고 링크
- TMP Links: https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/RichTextLink.html
- TMP_TextUtilities: https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/api/TMPro.TMP_TextUtilities.html
