# Co-op Two-Player Profile System

리서치 날짜: 2026-12-04

## 개요

로컬 협동 게임에서 **두 플레이어(P1·P2)의 설정을 각각 독립적으로 저장·불러오는** 시스템.  
한 대의 PC를 두 사람이 공유하더라도 각자의 조작 키 배치, 볼륨 선호, (있다면) 플레이 통계가 별도로 유지된다.

**왜 필요한가**: 같은 집에 사는 두 사람이 번갈아 플레이하거나, 여러 세션에 걸쳐 각자 취향이 다를 때 한 쪽 설정이 덮어씌워지는 문제를 방지한다. OnionCat은 고양이·작물 조작 방식이 완전히 달라(패드 vs 마우스+키보드) 프로필이 분리되면 여러 플레이어가 같은 PC를 쓸 때 편리하다.

---

## 시스템 구성

### 저장 항목 (플레이어별)

| 범주 | 항목 | 비고 |
|------|------|------|
| 조작 | 키 리바인딩 (있는 경우), 조이스틱 감도 | InputSystem ActionMap Override |
| 오디오 | SFX 볼륨 오프셋, BGM 볼륨 오프셋 | 전역 볼륨에 개인 오프셋 |
| 접근성 | 화면 흔들림 강도, 색약 모드 | 개인 옵션 |
| 선호 | 마지막 선택 작물 (OnionCat 한정) | MetaProgress와 별개 |

전역(Global) 설정 (두 플레이어가 공유):
- 해상도, 전체화면
- 마스터 볼륨
- 텍스트 크기

### 데이터 구조

```csharp
[System.Serializable]
public class PlayerProfile {
    public string playerName = "";           // 선택 사항
    public float sfxVolumeOffset = 0f;       // -1~1, 전역 볼륨에 더함
    public float bgmVolumeOffset = 0f;
    public bool reducedScreenShake = false;
    public string lastCropId = "";           // 마지막으로 선택한 작물 ID
    // 조작 리바인딩은 InputSystem의 SaveBindingOverridesAsJson()으로 별도 저장
    public string inputBindingsJson = "";
}

public class PlayerProfileData {
    public PlayerProfile p1 = new();
    public PlayerProfile p2 = new();
}
```

---

## Unity 구현 방법

### Step 1: 저장/불러오기

```csharp
public static class ProfileSave {
    const string KEY = "player_profiles";

    public static PlayerProfileData Load() {
        string json = PlayerPrefs.GetString(KEY, "");
        if (string.IsNullOrEmpty(json))
            return new PlayerProfileData();
        return JsonUtility.FromJson<PlayerProfileData>(json);
    }

    public static void Save(PlayerProfileData data) {
        PlayerPrefs.SetString(KEY, JsonUtility.ToJson(data));
        PlayerPrefs.Save();
    }
}
```

> **대안**: `Application.persistentDataPath/profiles.json` 에 파일로 저장하면 PlayerPrefs보다 덮어쓰기 충돌이 적다.

### Step 2: 프로필 매니저 싱글턴

```csharp
public class ProfileManager : MonoBehaviour {
    public static ProfileManager Instance { get; private set; }
    PlayerProfileData data;

    void Awake() {
        if (Instance != null) { Destroy(gameObject); return; }
        Instance = this;
        DontDestroyOnLoad(gameObject);
        data = ProfileSave.Load();
    }

    public PlayerProfile Get(int playerId) =>
        playerId == 0 ? data.p1 : data.p2;

    public void Save() => ProfileSave.Save(data);
}
```

### Step 3: 설정 UI에서 플레이어 인덱스 전달

기존 `Settings_Menu` 에 플레이어 탭 추가:

```csharp
// 설정 화면을 열 때 어느 플레이어용인지 전달
public class SettingsPanel : MonoBehaviour {
    int targetPlayerId;

    public void Open(int playerId) {
        targetPlayerId = playerId;
        var profile = ProfileManager.Instance.Get(playerId);
        sfxSlider.value = profile.sfxVolumeOffset;
        shakeToggle.isOn = profile.reducedScreenShake;
    }

    public void OnApply() {
        var profile = ProfileManager.Instance.Get(targetPlayerId);
        profile.sfxVolumeOffset = sfxSlider.value;
        profile.reducedScreenShake = shakeToggle.isOn;
        ProfileManager.Instance.Save();
        ApplyToAudio(targetPlayerId, profile);
    }
}
```

### Step 4: InputSystem 리바인딩 저장

```csharp
// P1 ActionMap 오버라이드 저장
string json = playerInput.actions.SaveBindingOverridesAsJson();
ProfileManager.Instance.Get(0).inputBindingsJson = json;
ProfileManager.Instance.Save();

// 불러오기
playerInput.actions.LoadBindingOverridesFromJson(
    ProfileManager.Instance.Get(0).inputBindingsJson
);
```

### Step 5: 프로필 선택 화면 (선택적)

게임 시작 화면에 "고양이 플레이어 — 아무개 / 작물 플레이어 — 아무개" 이름 선택 UI.  
실제 로그인이 아닌 로컬 닉네임 수준으로도 협동 체감에 큰 영향을 준다.

```
[ Cat Player ]        [ Crop Player ]
  이름: 새벽              이름: 양파
  < 이전 설정 불러오기 >    < 이전 설정 불러오기 >
        [ 게임 시작 ]
```

---

## OnionCat 적용 포인트

### 가장 중요한 항목 하나

**작물 플레이어의 마우스 감도 / SFX 볼륨을 별도 조정할 수 있으면 충분.**  
고양이(패드) + 작물(마우스)은 사용 기기가 달라서 볼륨 선호도도 다를 수 있다.

### MetaProgress와 분리

`MetaProgress` (런 간 영구 진행 — 챕터, 등불 빛, 파편, 해금)는 **단일 세이브**로 유지.  
프로필은 "이 PC에서 플레이하는 사람"의 취향 → MetaProgress와 분리해서 관리.

### 구현 순서 (최소 버전)

1. `PlayerProfile` 데이터 클래스 작성 (3분)
2. `ProfileManager` 싱글턴 추가 (`AppBoot` 씬에서 초기화)
3. 설정 메뉴 "P1 설정 / P2 설정" 탭 추가 — 각각 `sfxVolumeOffset`, `reducedScreenShake`만
4. `AudioManager.SetSfxVolume(playerId, base + offset)` 에서 프로필 반영
5. `MetaProgress.LastCrop` → `ProfileManager.Get(1).lastCropId` 로 이사

전체 작업 약 반나절 추정. 별도 UI 설계가 가장 오래 걸림.

---

## 참고 링크

- Unity PlayerPrefs 공식 문서: https://docs.unity3d.com/ScriptReference/PlayerPrefs.html
- Unity InputSystem SaveBindingOverridesAsJson: https://docs.unity3d.com/Packages/com.unity.inputsystem@latest/api/UnityEngine.InputSystem.InputActionMap.html
- Application.persistentDataPath: https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html
- GDC "Local Multiplayer Profile Management in Indie Games" (관련 강연 검색 추천)
