# 프리런 로드아웃 프리셋 저장 시스템

리서치 날짜: 2026-12-28

## 개요
런을 시작하기 전에 고른 작물·시작 장비·모디파이어 조합을 이름 붙여 저장하고 한 번에 불러오는 기능. 반복 플레이 사용자의 선택 피로를 줄이고, 2인 협동에서 "우리 정해둔 조합"을 빠르게 재시작하게 한다. OnionCat은 `RunData.Crop`, `MetaProgress.LastCrop`, 모디파이어(`TimedEffects`/런 설정)가 이미 있어 **ID 목록만 저장**하면 된다.

## Unity 구현 방법
1. **ID로 저장** (에셋 참조 금지 — 에셋이 바뀌어도 깨지지 않게).
```csharp
[Serializable] public class LoadoutPreset {
    public string name; public string cropId;
    public List<string> startGearIds = new();
    public int modifierMask;           // 비트 플래그
    public int version = 1;
}
[Serializable] public class PresetFile { public List<LoadoutPreset> presets = new(); public int lastUsed = -1; }
```
2. **저장 위치**: `Application.persistentDataPath/presets.json` — `meta.json`과 **파일을 분리**(프리셋이 깨져도 진행도는 안전).
3. **불러올 때 검증**: ID가 `GameDatabase`에 있는지, 해금(`MetaProgress`)됐는지 확인 → 없으면 해당 칸만 비우고 알림 토스트("해금 안 된 장비 제외").
4. **UI**: 런 시작 화면에 슬롯 3~5개. 저장=현재 선택 복사, 불러오기=선택 상태 갱신. 이름은 자동("해바라기 + 불꽃 세트")이 기본, 수정은 선택.
5. **협동 고려**: 고양이 쪽/양파 쪽 선택을 한 프리셋에 같이 담되, 한 사람만 바꿔도 되게 `catPart`/`cropPart` 분리 필드를 둔다.
6. **버전 필드**로 마이그레이션 (항목 구조가 바뀌면 `version` 비교).

## OnionCat 적용 포인트
- 지금 지도·장비는 런 중에 얻는 구조라 **시작 선택지**는 작물·온실 해금 장비·런 모디파이어 정도 → 프리셋 대상이 적으므로 1차는 "작물 + 모디파이어 마스크"만.
- 판 시작 전 `RunData` 초기화 단계에서 프리셋을 한 번에 적용하는 함수 `ApplyPreset(p)` 하나로 통일.
- 테스트 시 `meta.json` 백업 규칙처럼 `presets.json`도 건드리지 말 것.

## 참고 링크
- JsonUtility: https://docs.unity3d.com/ScriptReference/JsonUtility.html
- Application.persistentDataPath: https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html
