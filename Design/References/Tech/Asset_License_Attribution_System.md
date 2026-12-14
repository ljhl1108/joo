# Asset License Attribution System

리서치 날짜: 2026-12-14

## 개요

인디 게임 출시 시 사용한 서드파티 에셋(사운드, 폰트, 아트, 코드 라이브러리)의 라이선스를 올바르게 추적·명시하는 시스템.
OnionCat에는 CC0 오디오 파일, 구매 에셋스토어 패키지(Honeti GUI), Galmuri11 폰트(SIL OFL), 오픈소스 Unity 패키지들이 혼재한다. 출시 전 라이선스 위반이 없는지 확인하고, 게임 내/외부에 올바른 고지문을 작성해야 한다.

---

## 주요 라이선스 종류

### CC0 (Creative Commons Zero)
- **퍼블릭 도메인** 헌납. 저작권 표시 의무 없음
- 단, 예의상 출처를 기재하는 것이 관례
- OnionCat 오디오: `Assets/Audio/LICENSE_AUDIO.txt`에 출처 기록

### CC BY (Creative Commons Attribution)
- **저작자 표시 필수**. 상업적 사용 가능
- 게임 내 크레딧 혹은 별도 `CREDITS.txt`에 명시해야 함
- "By [작가명], licensed under CC BY 4.0"

### CC BY-NC (NonCommercial)
- **비상업적만 허용**. 유료 판매 게임에 사용 불가
- 주의: Steam 출시 = 상업적 사용. CC BY-NC 에셋 사용 금지

### SIL OFL (Open Font License)
- 폰트 전용 라이선스. 상업적 사용 가능, 폰트 자체를 단독 판매 금지
- 게임에 임베드해서 쓰는 건 OK
- Galmuri11 → `Assets/Fonts/Galmuri/OFL.txt` 보관 중

### MIT / Apache 2.0
- 코드 라이선스. 조건 충족 시 상업적 사용 가능
- MIT: 저작권 고지 보존 필요
- Apache 2.0: NOTICE 파일이 있으면 같이 배포

### Unity Asset Store EULA
- 구매한 에셋은 단일 프로젝트에 사용 가능
- **재배포 금지** (소스 코드/에셋 그대로 나눠주기 금지)
- 게임 실행 파일에 포함하는 것은 OK
- Honeti GUI, 기타 구매 팩 → 별도 라이선스 고지 불필요 (EULA 준수)

---

## 라이선스 추적 파일 구조

### 권장 디렉터리 구조

```
Assets/
  Audio/
    LICENSE_AUDIO.txt       ← CC0 오디오 출처 목록
  Fonts/
    Galmuri/
      OFL.txt               ← Galmuri11 OFL 원문
  ThirdParty/
    THIRD_PARTY_NOTICES.md  ← 전체 서드파티 목록 (자동화 or 수동)
```

### THIRD_PARTY_NOTICES.md 예시

```markdown
# Third-Party Notices — OnionCat

## 폰트
- **Galmuri11** by Quiple
  License: SIL Open Font License 1.1
  https://github.com/quiple/galmuri

## 오디오
- 효과음 모음 by [작가명]
  License: CC0 1.0 Universal
  Source: freesound.org/...

## 오픈소스 패키지
- **DOTween** by Demigiant
  License: MIT
  https://dotween.demigiant.com

- **TextMeshPro** by Unity Technologies
  License: Unity Companion License
  https://unity3d.com/legal/licenses/Unity_Companion_License

## 구매 에셋 (Unity Asset Store)
- 사용 에셋 목록은 Unity Asset Store EULA에 따라 별도 고지 불필요
  EULA: https://unity.com/legal/as-terms
```

---

## Unity 구현 방법

### 1. 게임 내 크레딧 화면에 고지 포함

```csharp
// CreditScreen.cs
[SerializeField] TextMeshProUGUI creditText;

void Start() {
    // StreamingAssets 또는 Resources에서 크레딧 텍스트 로드
    var asset = Resources.Load<TextAsset>("Credits/ThirdParty");
    creditText.text = asset != null ? asset.text : "See THIRD_PARTY_NOTICES.txt";
}
```

- `Resources/Credits/ThirdParty.txt`에 고지 텍스트 저장
- 게임 내 크레딧 화면 → "오픈소스 고지" 탭 추가

### 2. 빌드 출력 디렉터리에 파일 복사

```csharp
// Editor 스크립트 — 빌드 완료 후 자동 복사
using UnityEditor;
using UnityEditor.Callbacks;
using System.IO;

public class BuildPostProcess {
    [PostProcessBuild]
    public static void OnPostBuild(BuildTarget target, string path) {
        string buildDir = Path.GetDirectoryName(path);
        
        // 라이선스 파일을 빌드 폴더에 복사
        string src = Path.Combine(Application.dataPath, "ThirdParty/THIRD_PARTY_NOTICES.md");
        string dst = Path.Combine(buildDir, "THIRD_PARTY_NOTICES.md");
        
        if (File.Exists(src))
            File.Copy(src, dst, overwrite: true);
        
        Debug.Log($"[Build] Third-party notices copied to {dst}");
    }
}
```

### 3. 라이선스 추적 체크리스트 에디터 도구 (간단 버전)

```csharp
// Editor/AssetLicenseChecker.cs
using UnityEditor;
using UnityEngine;
using System.IO;

public class AssetLicenseChecker : EditorWindow {
    [MenuItem("OnionCat/Tools/Check Asset Licenses")]
    static void Open() => GetWindow<AssetLicenseChecker>("License Checker");
    
    void OnGUI() {
        EditorGUILayout.LabelField("라이선스 파일 존재 여부", EditorStyles.boldLabel);
        
        CheckFile("Assets/Audio/LICENSE_AUDIO.txt", "오디오 라이선스");
        CheckFile("Assets/Fonts/Galmuri/OFL.txt", "Galmuri11 OFL");
        CheckFile("Assets/ThirdParty/THIRD_PARTY_NOTICES.md", "서드파티 고지");
        
        EditorGUILayout.Space();
        if (GUILayout.Button("폴더 열기"))
            EditorUtility.RevealInFinder("Assets/ThirdParty/");
    }
    
    void CheckFile(string path, string label) {
        bool exists = File.Exists(Path.Combine(Application.dataPath, 
                                               path.Replace("Assets/", "")));
        Color c = exists ? Color.green : Color.red;
        GUI.color = c;
        EditorGUILayout.LabelField($"{(exists ? "✓" : "✗")} {label}: {path}");
        GUI.color = Color.white;
    }
}
```

---

## OnionCat 적용 포인트

### 현재 상태 확인

| 에셋 | 라이선스 | 처리 상태 |
|------|----------|-----------|
| Galmuri11 폰트 | SIL OFL | ✅ `Assets/Fonts/Galmuri/` 보관 중 |
| CC0 오디오 | CC0 | ✅ `Assets/Audio/LICENSE_AUDIO.txt` |
| Honeti GUI (구매) | Asset Store EULA | ✅ 고지 불필요 (단, 저장소 비공개 유지) |
| Cainos 타일팩 (삭제) | Asset Store EULA | ⚠️ git 기록에 남아 있음 — 저장소 비공개 필수 |
| SPUM (삭제) | Asset Store EULA | ⚠️ 같음 |
| Unity 패키지 (TextMeshPro 등) | Unity Companion/MIT | ✅ 별도 고지 대부분 불필요 |

### 출시 전 체크리스트

```
[ ] THIRD_PARTY_NOTICES.md 최신 버전 확인
[ ] CC BY 에셋이 있으면 크레딧 화면에 고지 포함 여부 확인
[ ] CC BY-NC 에셋이 없는지 확인 (상업 출시 불가)
[ ] git 저장소 공개 전환 절대 금지 확인 (구매 에셋 git 기록)
[ ] 빌드 폴더에 THIRD_PARTY_NOTICES.md 복사 확인
[ ] Steam 스토어 페이지 → "법적 고지" 섹션에 주요 라이선스 링크
```

### Steam 출시 시 고지 위치
1. **게임 내 크레딧 화면** — 플레이어가 볼 수 있는 곳
2. **빌드 폴더 루트** — `THIRD_PARTY_NOTICES.md` / `CREDITS.txt`
3. **Steam 스토어 페이지 법적 고지** — SIL OFL 등 명시적 요구 라이선스

### 향후 에셋 추가 시 워크플로우
1. 에셋 사용 전 라이선스 확인 (CC BY-NC → 사용 금지)
2. `THIRD_PARTY_NOTICES.md`에 한 줄 추가
3. CC0/CC BY 오디오는 `LICENSE_AUDIO.txt`에 출처 URL 추가
4. `OnionCat > Tools > Check Asset Licenses` 실행하여 파일 존재 확인

---

## 참고 링크

- Creative Commons 라이선스 설명: https://creativecommons.org/licenses/
- SIL Open Font License: https://scripts.sil.org/OFL
- Unity Asset Store EULA: https://unity.com/legal/as-terms
- Freesound (CC0 오디오): https://freesound.org
- OpenGameArt (다양한 라이선스): https://opengameart.org
- TLDR Legal (라이선스 요약): https://tldrlegal.com
- Choose A License: https://choosealicense.com
