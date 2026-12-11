# DLC and Expansion Architecture

리서치 날짜: 2026-12-11

## 개요

추후 DLC(다운로드 가능 콘텐츠) 또는 대형 업데이트를 추가할 수 있도록 Unity 프로젝트를 처음부터 구조화하는 방법.
독립 개발자가 처음 출시 이후 "새 캐릭터 팩", "새 스테이지", "시즌 2" 같은 콘텐츠를 추가할 때 코드 수정 최소화를 목표로 한다.
OnionCat에서는 새 작물(캐릭터), 새 스테이지 테마, 새 장비 세트가 가장 현실적인 DLC 단위다.

## Unity 구현 방법

### 원칙 1: 하드코딩된 목록 없애기 (Content Discovery)
DLC 콘텐츠는 기존 코드 수정 없이 발견되어야 한다.

```csharp
// BAD — 목록 하드코딩, DLC마다 코드 수정 필요
GearItem[] allGear = { gear_catClaw, gear_spikedCollar, gear_dlcSword };

// GOOD — Resources 폴더에서 동적 로드
GearItem[] allGear = Resources.LoadAll<GearItem>("Data/Gear");
// DLC gear를 Resources/Data/Gear/에 추가하면 자동으로 포함됨
```

**OnionCat 현황**: `ContentBuilder.cs`의 메뉴가 에셋과 `GameDatabase`를 갱신 — 이 방식으로 이미 절반은 준비됨.

### 원칙 2: ScriptableObject 기반 콘텐츠 정의
새 콘텐츠는 코드가 아닌 데이터(ScriptableObject)로 정의.

```csharp
// CropData.cs — 작물 하나의 모든 정보
[CreateAssetMenu]
public class CropData : ScriptableObject
{
    public string cropId;           // 고유 ID ("onion", "sunflower", ...)
    public Sprite icon;
    public SkillData uniqueSkill;
    public Color lightColor;        // 빛 색깔 퀘스트용
    // ... 나머지 필드
}
```

새 작물 DLC = 새 CropData 에셋 하나 + 아트 + 스킬 에셋. 코드 변경 없음.

### 원칙 3: Addressables로 콘텐츠 분리 (스팀 DLC용)
Steam DLC는 별도 .exe나 별도 에셋 번들로 제공된다.

```
// Addressables 그룹 구조 예시
Addressables Groups:
├── Default (기본 게임)
│   ├── All base gear
│   └── Stages 1-3
├── DLC_CropPack (DLC 1 — 새 작물 2종)
│   ├── CropData_Mushroom.asset
│   └── CropData_Carrot.asset
└── DLC_StagePack (DLC 2 — 새 스테이지)
    └── StageArt_Forest.asset
```

```csharp
// DLC 에셋 런타임 로드
async Task<CropData[]> LoadDLCCrops()
{
    var handle = Addressables.LoadAssetsAsync<CropData>("DLCCrops", null);
    await handle.Task;
    return handle.Result.ToArray();
}
```

### 원칙 4: 세이브 데이터 하위 호환성
DLC 추가 시 기존 세이브가 깨지면 안 됨.

```csharp
// MetaProgress 저장 시 — 모르는 필드는 무시하되 보존
[System.Serializable]
public class MetaData
{
    public int chapter;
    public List<string> unlockedGearIds; // ID 기반 (에셋 직접 참조 X)
    // 나중에 추가되는 필드는 기본값으로 초기화됨
}

// 로드 시: JsonUtility.FromJson이 없는 필드를 기본값으로 처리
// DLC 비구매자의 세이브에 DLC ID가 없어도 오류 없음
```

### 원칙 5: 콘텐츠 잠금/해금 추상화
DLC 소유 여부에 따라 콘텐츠 접근 제어.

```csharp
public static class ContentAccess
{
    public static bool CanUse(CropData crop)
    {
#if UNITY_EDITOR
        return true; // 에디터에서는 전부 허용
#else
        // Steam DLC 소유 확인 (Steamworks.NET)
        // 기본 콘텐츠는 항상 true
        if (crop.requiredDLC == DLCId.None) return true;
        return SteamApps.BIsDlcInstalled((AppId_t)crop.requiredDLC);
#endif
    }
}
```

### Steam Workshop (모드 지원, 선택)
OnionCat 규모에서는 과할 수 있지만 커뮤니티 콘텐츠를 허용하려면:
- 콘텐츠 정의가 ScriptableObject 기반이면 JSON 직렬화로 외부에서 임포트 가능
- `Mod_Support_System.md` 참고

## OnionCat 적용 포인트

### 가장 현실적인 DLC 단위
| DLC 종류 | 구성 | 필요 코드 변경 |
|---------|------|-------------|
| 새 작물 팩 (1~2종) | CropData 에셋 + 아트 + 스킬 에셋 | 없음 (코드 준비 完) |
| 새 스테이지 테마 | StageArt 에셋 + 방 배치 + 적 스쿼드 | 없음 (테마 ID 추가만) |
| 새 장비 세트 | GearItem 에셋들 + ContentBuilder 한 번 실행 | 없음 (빌드 메뉴 실행만) |
| 시즌 2 (새 보스·스토리) | 보스 프리팹 + StoryLines 추가 + 새 맵 | 소규모 (새 Chapter 분기) |

### 현재 구조가 이미 DLC 친화적인 부분
- `Resources.LoadAll`로 작물·장비 로드 → 에셋 추가만으로 자동 포함
- ScriptableObject 기반 `GearItem`, `CropData`, `EnemyRoster` → 코드 없이 콘텐츠 추가
- `ContentBuilder.cs` 메뉴 → DLC 에셋도 같은 방식으로 빌드

### 지금 당장 해야 할 준비 (무료)
1. **ID 필드 반드시 유지**: 모든 ScriptableObject에 `string id` 필드 — 세이브에서 이름으로 찾음
2. **기본 콘텐츠 그룹 명확히**: `Resources/Data/Gear/Base/` 처럼 하위 폴더로 기본/DLC 분리 가능하게
3. **보상 테이블이 ID 기반인지 확인**: `RewardTable`이 에셋 레퍼런스만 쓰면 DLC 에셋은 null 참조될 수 있음 → 로드 시 null 체크

### Addressables 도입 시점
- 베이스 게임 출시 후 DLC 계획이 구체화될 때 도입
- 지금은 `Resources.LoadAll` 방식으로도 충분
- Steam DLC 출시 시에만 Addressables 필수

## 참고 링크

- Unity Addressables 공식 가이드: https://docs.unity3d.com/Packages/com.unity.addressables@2.0/manual/index.html
- ScriptableObject 기반 아키텍처: https://www.youtube.com/watch?v=raQ3iHhE_Kk (Ryan Hipple GDC)
- Steam DLC 구현 가이드: https://partner.steamgames.com/doc/store/application/dlc
- Steamworks.NET: https://steamworks.github.io/
- 세이브 데이터 버전 관리: https://docs.unity3d.com/Manual/JSONSerialization.html
