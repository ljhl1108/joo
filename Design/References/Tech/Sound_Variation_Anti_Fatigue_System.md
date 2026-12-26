# 효과음 변주 (피치·볼륨 랜덤, 라운드로빈) — 반복 피로 방지

리서치 날짜: 2026-12-26

## 개요
타격음이 매번 똑같으면 한 방 10번 맞는 순간 귀가 피로해지고 타격감도 사라진다. 변주 3요소: ① 여러 샘플 중 순환/무작위 선택(직전 것 제외) ② 피치 ±5~10% 랜덤 ③ 볼륨 ±5% 랜덤. 연타 시 같은 소리 중첩(위상 간섭)도 막아야 한다. OnionCat은 `Sfx.Play(SfxId)` + `SoundBank.asset`(음량·음높이·연타 간격)이 이미 있어서 **변주 규칙만 얹으면 되는** 상태.

## Unity 구현 방법
1. `SoundBank` 항목에 `clips[]`, `pitchRange(min,max)`, `volumeJitter`, `minInterval` 필드.
2. 선택은 "직전 인덱스 제외 랜덤"(shuffle bag 방식):
```csharp
int Pick(Entry e){
  if (e.clips.Length == 1) return 0;
  int i; do { i = Random.Range(0, e.clips.Length); } while (i == e.last);
  return e.last = i;
}
```
3. 재생: `src.pitch = Random.Range(e.pitchMin, e.pitchMax); src.PlayOneShot(clip, e.vol * Random.Range(0.95f,1.05f));`
4. 연타 제한: `Time.unscaledTime - e.lastTime < e.minInterval`이면 스킵 (히트스톱 중에도 동작하도록 unscaled 사용).
5. 동시 재생 상한(예: 같은 SfxId 3개)을 두고 초과 시 가장 오래된 것을 끊는다.
6. 피치로 정보 전달: 콤보가 쌓일수록 피치 +0.03씩 (최대 +0.3), 방 시작 때 리셋.

## OnionCat 적용 포인트
- **협동 콤보음**: 고양이→양파 교대 타격마다 피치 단계 상승(음계 느낌) → 소리만으로 콤보 인식.
- **히트스톱 중 소리**: `AudioSource`는 timeScale 영향이 없으나 `Time.time` 기반 간격 비교는 멈춤 → `unscaledTime` 사용.
- **적 다수 방 보호**: 슬라임 수십 마리 피격음 동시 재생을 `maxVoices`로 제한.
- `Rebuild Sound Bank` 메뉴가 `_0.ogg…` 파일을 묶으므로, 파일 개수만 늘려도 변주가 자동 증가.
- 소리 판단은 사람이 해야 함 (Claude는 못 들음) → 수치 후보를 `Guides/sound_check.md`에 체크리스트로.

## 참고 링크
- Unity AudioSource.pitch: https://docs.unity3d.com/ScriptReference/AudioSource-pitch.html
- Unity AudioSource.PlayOneShot: https://docs.unity3d.com/ScriptReference/AudioSource.PlayOneShot.html
- GDC "The Sound of Game Feel"류 발표 및 "Juice it or lose it" (Martin Jonasson, Petri Purho) 검색 추천
