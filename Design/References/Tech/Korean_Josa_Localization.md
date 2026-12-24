# 한국어 조사 자동 처리 (로컬라이제이션)

리서치 날짜: 2026-12-24

## 개요
아이템 이름이 변수로 들어가는 문장("{item}을/를 획득했다")은 한국어에서 받침 유무에 따라 조사가 바뀐다. 영어 문자열 표를 그대로 쓰면 "양파를 / 해바라기을" 같은 오류가 난다. 장비 163종·효과 문구를 조합해 문장을 만드는 OnionCat은 조사 보정 함수 하나를 두는 것이 가장 싸고 확실한 해법이다.

## Unity 구현 방법
1. **받침 판정**: 한글 음절(U+AC00~U+D7A3)이면 `(c - 0xAC00) % 28 != 0` 이 받침 있음. ㄹ받침(`== 8`)은 "으로/로"에서 예외.
2. **템플릿 표기**: 문자열에 `{item:을/를}`, `{item:이/가}`, `{item:은/는}`, `{item:으로/로}`, `{item:과/와}` 형태로 쓴다.
3. **치환기**: 정규식 `\{(\w+):([^/}]+)/([^}]+)\}` 로 찾아 직전 인자의 마지막 글자로 조사 선택.
4. **숫자·영문 끝말**: 숫자는 읽는 법(1=일, 3=삼…)대로 받침 표를 따로 두거나 사용 금지. 영문 끝은 기본값(받침 없음) 처리하고 예외는 표로.
5. **Unity Localization 연동**: Smart String의 커스텀 `IFormatter`로 구현하면 `{item:josa(을/를)}`처럼 쓸 수 있음. 초보 단계에선 자체 정적 함수 `Josa.Fix(string)`로 시작해도 충분.
6. **테스트**: 에디터 테스트로 장비 전체 이름 × 조사 5종을 돌려 로그 출력(받침 판정 단위 테스트: 양파/고양이/해바라기/푸른 버섯/불꽃).

```csharp
public static string Pick(string word, string withBatchim, string without, bool rieulSpecial = false) {
    char c = word[word.Length - 1];
    if (c < 0xAC00 || c > 0xD7A3) return without;
    int jong = (c - 0xAC00) % 28;
    if (jong == 0) return without;
    if (rieulSpecial && jong == 8) return without;
    return withBatchim;
}
```

## OnionCat 적용 포인트
- 이미 UI는 한글(Galmuri11) — 보상 팝업·로그·효과 설명 조합 문장(`GearEffect` 발동→행동→대상 자동 설명문)에 `Josa.Fix` 적용.
- 대사(`StoryLines.cs`)에 이름 변수(고양이 "새벽", 책 "그리모")가 들어갈 때 한 곳에서 처리.
- 영어 로컬라이제이션 추가 시 같은 템플릿을 영어에선 조사 구문 무시하게(`{item}`만 사용) 두면 표 하나로 두 언어.
- 폰트: Galmuri는 한글 전체 지원이라 조사 오류만 점검하면 됨.

## 참고 링크
- https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/Smart/Smart-Strings.html
- https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/Smart/Extensions/Custom-Formatters.html
- https://en.wikipedia.org/wiki/Hangul_Syllables (유니코드 한글 음절 계산)
