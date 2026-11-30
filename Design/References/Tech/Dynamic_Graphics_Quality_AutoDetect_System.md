# Dynamic Graphics Quality Auto-Detection System

리서치 날짜: 2026-11-30

## 개요

게임 실행 첫 번째 또는 설정 변경 시 **하드웨어 성능을 측정해 최적 그래픽 품질 프리셋을 자동 제안**하는 시스템. 플레이어가 직접 설정할 필요 없이 첫 실행부터 적절한 성능을 보장한다.

OnionCat은 픽셀아트 2D 게임이라 GPU 부담이 낮지만, **1920×1080 Pixel Perfect + URP 2D 조명 + 파티클** 조합이 저사양 PC에서 버벅일 수 있다. 특히 한국에서는 사양이 낮은 노트북·학교 PC에서도 플레이하는 경우가 많음.

---

## 품질 프리셋 설계

### 프리셋 정의

```csharp
public enum QualityPreset { Low, Medium, High, Ultra }

[Serializable]
public class QualityConfig {
    public QualityPreset preset;
    public int targetFPS;           // 30 / 60 / 60 / 60
    public bool vSync;
    public bool hdrEnabled;
    public int shadowDistance;      // 0 / 10 / 20 / 40 (px)
    public bool softParticles;
    public int particleMultiplier;  // 50 / 75 / 100 / 150 (%)
    public bool postProcessing;     // vignette / bloom 등
    public RenderTextureFormat rtFormat;
}
```

### 추천 프리셋 기준

| 프리셋 | GPU 메모리 | 목표 FPS | 조명 | 파티클 | 후처리 |
|---|---|---|---|---|---|
| Low | < 2GB | 30 | 전역 조명만 | 50% | 꺼짐 |
| Medium | 2~4GB | 60 | 전역 + 점광원 | 75% | 비네트만 |
| High | 4~8GB | 60 | 모두 | 100% | 전부 |
| Ultra | 8GB+ | 60 | 모두 + 고해상도 | 150% | 전부 |

---

## Unity 구현 방법

### 1단계: 첫 실행 성능 측정

```csharp
public class PerformanceSampler : MonoBehaviour {
    // 로딩 직후 2초간 FPS를 측정해 적정 프리셋 추천
    public IEnumerator SampleAndRecommend(Action<QualityPreset> callback) {
        List<float> samples = new();
        float elapsed = 0f;
        
        while (elapsed < 2f) {
            samples.Add(1f / Time.unscaledDeltaTime);
            elapsed += Time.unscaledDeltaTime;
            yield return null;
        }
        
        float avgFPS = samples.Average();
        var preset = avgFPS switch {
            >= 55 => QualityPreset.High,
            >= 40 => QualityPreset.Medium,
            _     => QualityPreset.Low
        };
        callback(preset);
    }
}
```

### 2단계: 시스템 정보 기반 추정 (대안)

```csharp
public static QualityPreset EstimateFromHardware() {
    // SystemInfo를 이용한 GPU VRAM 추정
    int vramMB = SystemInfo.graphicsMemorySize;
    int processorFreq = SystemInfo.processorFrequency;
    
    if (vramMB >= 8000) return QualityPreset.Ultra;
    if (vramMB >= 4000) return QualityPreset.High;
    if (vramMB >= 2000) return QualityPreset.Medium;
    return QualityPreset.Low;
}
```

> **주의**: `graphicsMemorySize`는 가상 메모리를 포함할 수 있어 실제보다 높게 나오는 경우 있음. 실측 FPS 방식이 더 정확.

### 3단계: 프리셋 적용

```csharp
public class QualityManager : MonoBehaviour {
    [SerializeField] QualityConfig[] presets;
    
    public void Apply(QualityPreset preset) {
        var config = presets.First(p => p.preset == preset);
        
        // Unity 내장 품질 레벨
        QualitySettings.SetQualityLevel((int)preset);
        QualitySettings.vSyncCount = config.vSync ? 1 : 0;
        Application.targetFrameRate = config.targetFPS;
        
        // URP 2D 조명
        var urpAsset = GraphicsSettings.currentRenderPipeline as UniversalRenderPipelineAsset;
        if (urpAsset != null) {
            // 그림자, HDR 등은 URP Asset에서 직접 조작
            // (에디터에서 Low/Medium/High 세 가지 URP Asset을 만들어 교체)
        }
        
        // 파티클 시스템 LOD
        ParticleSystem.MainModule.maxParticles *= config.particleMultiplier / 100;
        
        // 후처리
        var volume = FindFirstObjectByType<Volume>();
        if (volume != null) volume.enabled = config.postProcessing;
        
        // 저장
        PlayerPrefs.SetInt("QualityPreset", (int)preset);
        PlayerPrefs.Save();
    }
    
    public QualityPreset LoadSaved() {
        int saved = PlayerPrefs.GetInt("QualityPreset", -1);
        return saved >= 0 ? (QualityPreset)saved : QualityPreset.High;
    }
}
```

### 4단계: 첫 실행 프리셋 제안 UI

```csharp
// 첫 실행 (PlayerPrefs에 저장된 값 없을 때)
IEnumerator FirstRunQualitySetup() {
    // 로딩 씬에서 2초간 샘플링
    QualityPreset recommended = QualityPreset.High;
    yield return StartCoroutine(sampler.SampleAndRecommend(p => recommended = p));
    
    // 제안 팝업
    string msg = recommended == QualityPreset.Low 
        ? "저사양 PC가 감지되었습니다. '낮음' 품질을 권장합니다."
        : $"권장 품질: {recommended}";
    
    // 팝업 → 플레이어 확인 → 적용 또는 수동 변경 가능
    qualityUI.ShowSuggestion(recommended, msg);
}
```

---

## 성능 모니터링 (개발 빌드 전용)

```csharp
#if DEVELOPMENT_BUILD || UNITY_EDITOR
public class DevFPSOverlay : MonoBehaviour {
    GUIStyle style;
    float fps;
    
    void Update() {
        fps = Mathf.Lerp(fps, 1f / Time.unscaledDeltaTime, Time.unscaledDeltaTime * 5);
    }
    
    void OnGUI() {
        Color c = fps >= 55 ? Color.green : fps >= 40 ? Color.yellow : Color.red;
        style ??= new GUIStyle { normal = { textColor = c }, fontSize = 20 };
        style.normal.textColor = c;
        GUI.Label(new Rect(10, 10, 200, 30), $"FPS: {fps:F0}", style);
    }
}
#endif
```

---

## OnionCat 적용 포인트

### 필요성

OnionCat의 주요 성능 비용:
1. **URP 2D 조명** (스테이지별 전역 조명 + 문 빛 + 고양이 Lamp + 등불) — 저사양에서 가장 무거움
2. **파티클** (적 처치 + 타격 + 환경 장식) — 적 많은 방에서 급증
3. **Pixel Perfect + Post Processing** (가장자리 비네트 + 블룸) — 항상 켜져 있음

### Low 프리셋 단순화 목록

| 항목 | High | Low |
|---|---|---|
| 2D 조명 | 전역 + 점광원 + 그림자 | 전역만 (Atmosphere.Apply 단순화) |
| 파티클 MaxParticles | 100% | 40% |
| 비네트 | 켬 | 꺼짐 |
| 블룸 | 켬 | 꺼짐 |
| 발밑 그림자 | 모든 오브젝트 | 고양이·보스만 |

### Settings_Menu와 연결

기존 `Settings_Menu.md`의 품질 옵션에 "자동 감지" 버튼 추가:
- 현재 적용된 프리셋 표시
- "자동 감지" 버튼 → 2초 측정 → 추천 팝업
- 세부 토글(조명/파티클/후처리)은 "고급 설정"으로 접기

### 저장/불러오기

```
PlayerPrefs.SetInt("QualityPreset", value)
PlayerPrefs.GetInt("QualityPreset", defaultHigh)
```
SaveData JSON에 넣지 않고 PlayerPrefs 사용 — 디바이스마다 달라야 하므로 (클라우드 세이브에 포함하면 안 됨).

---

## 참고 링크

- Unity QualitySettings API: https://docs.unity3d.com/ScriptReference/QualitySettings.html
- Unity SystemInfo API: https://docs.unity3d.com/ScriptReference/SystemInfo.html
- URP Asset Runtime Switching: https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@14.0/manual/quality/urp-asset-runtime-switching.html
- Unity 2D Lighting Performance Tips: https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@14.0/manual/2DLighting/tips.html
