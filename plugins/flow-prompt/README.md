# flow-prompt 스킬 사용법

한국어 장면 묘사를 Google 공식 5형식 영문 Flow 프롬프트로 바꾸는 스킬의 사용 안내다.

## 이 스킬이 하는 일

한국어로 장면을 묘사하면 Google 공식 5형식(Cinematography + Subject + Action + Context + Style & Ambiance)에 맞춘 영문 Flow 프롬프트를 만들어 준다. 아바타·인물이 말하는 립싱크 영상에 대사·음성을 넣는 작업에 맞춰져 있다.

## 언제 발동하나

"Flow 프롬프트", "Veo 프롬프트", "아바타 영상 프롬프트", "립싱크 영상 프롬프트", "AI 영상 프롬프트" 같은 말이나, 장면을 묘사하고 "영상으로 만들고 싶다"고만 해도 발동한다.

## 기본 사용 흐름

1. 만들고 싶은 장면을 한국어로 묘사한다. 예: "30대 여성 강사가 카메라 보고 인사하는 8초 세로 영상."
2. 스킬이 빠진 정보를 묻는다. 아래 표의 필수 항목 중 안 준 것만, 중요한 것부터 하나씩 묻는다.
3. 답하면 자연어 모드로 5형식 프롬프트를 준다. 라벨 스캐폴드와 산문, 그리고 한국어 해설이다.
4. 산문형을 Flow 프롬프트 상자에 붙여 넣는다.
5. JSON으로 받고 싶으면 "JSON으로 줘"라고 한다. 그러면 프롬프트를 JSON 블록 하나로 준다(해설은 그 뒤에 붙는다). 산문과 JSON은 택일이라 프롬프트 본문은 한쪽만 나온다. 단 JSON은 비공식 보조 형식이고, Flow에 넣는 1차 형식은 산문이다.

## 입력할 때 챙길 것

| 항목 | 구분 | 내용 |
|------|------|------|
| 주체 | 필수 | 아바타 / 실사 인물 / 캐릭터. 성별·연령·외형 |
| 화면비 | 필수 | 가로(16:9) / 세로(9:16) |
| 길이 | 필수 | Omni Flash 1.2는 3~10초(구독 시 3~15초, 1초 단위), Veo 3.1 Lite는 4·6·8초 |
| 대사 | 필수 | 있으면 정확한 문장 그대로. 화자가 둘 이상이면 누가 어느 문장을 말하는지 |
| 음성 톤 | 필수(대사가 있을 때) | 성별·연령·분위기(warm/energetic/calm 등) |
| 분위기·장소 | 선택 | 배경, 시간대, 영상 톤 |

필수 항목을 처음부터 다 주면 질문 없이 바로 프롬프트가 나온다. "질문 없이 바로 만들어 줘"라고 해도 건너뛴다.

## 모델 고르기

- 대사가 있다(립싱크·아바타·말하는 캐릭터·두 인물 대화) → Omni Flash 1.2
- 대사 없는 4·6·8초짜리 새 클립을 텍스트나 프레임으로 만든다 → Veo 3.1 Lite
- 캐릭터 일관성(소재 참조)이 필요하다 → Veo 3.1 Lite는 8초만, 다른 길이는 Omni Flash 1.2
- 기존 영상을 고친다 / 8초를 넘는 클립 / 커스텀 음성 / 음성 참조 → Omni Flash 1.2
- 만든 클립을 연장한다 → Omni Flash 1.2 (Google AI Plus·Pro·Ultra 구독 필요)
- 30~60초 멀티샷 한 편을 대화로 만든다 → 개편 Flow Agent (Google AI Ultra, 데스크톱 웹 조기 접근). 스킬이 에이전트용 브리프를 준다

이 기본값은 Google 권장이 아니라 이 스킬의 작업 기준이다.

8초 720p 한 편의 크레딧은 Omni Flash 1.2가 24(초당 3), Veo 3.1 Lite가 10(Ultra는 5)이다. Omni 360p 초안은 8(초당 1)이다. 구독이 없으면 하루 50 크레딧이므로 Omni는 360p 초안으로 먼저 확인한다. 비용은 바뀔 수 있으니 Flow 프롬프트 상자의 Settings나 support.google.com/flow/answer/16526234에서 다시 확인한다.

이미지는 Nano Banana 3(확정본), Nano Banana 2.1·2 Lite(초안) 중에서 고른다.

Veo 3.1 Fast·Veo 3.1 Quality·Omni Flash 1.1은 2026-12-19 확인 기준 Flow 모델 도움말 목록에 없다.

어느 모델을 전제로 만들었는지는 해설에 적혀 나온다.

## 받은 출력 읽는 법

- 라벨 스캐폴드: 항목별로 끊어 놓은 작업용 초안. 고치고 싶은 항목만 손본다.
- 산문(Flow 입력용): 라벨을 뗀 한 문단. 이걸 Flow에 붙여 넣는다.
- 해설: 가정한 값, Flow 설정 권장값(길이·화면비·모델), 대사·음성 처리 방식.

## Flow 화면에서 참조 거는 법

프롬프트에 들어가는 `@` 멘션은 Flow 프롬프트 상자에서 실제로 작동한다.

- `@me` — 본인 아바타(EEA·영국·스위스 미지원)
- `@캐릭터명` — 참고 이미지로 만든 캐릭터
- `@Voice: 이름` — 음성 참조(Omni Flash + 소재 방식에서만)
- 시작/종료 프레임·소재는 프롬프트 상자에서 모델명 → Video → Frames / Ingredients로 넣는다

## 짧은 예시

입력: "내 아바타가 카메라 보고 '안녕하세요, 오늘 영상을 시작합니다' 하는 8초 가로 영상. 따뜻한 목소리."

산문 출력:

```
Medium close-up, eye-level, static camera. @me looks directly into the camera and
speaks warmly with a slight smile, at a bright home desk by a side window in daytime.
Clean friendly tutorial look, soft daylight, warm tone. A warm, calm voice says,
"안녕하세요, 오늘 영상을 시작합니다." SFX: quiet room ambience. No on-screen text or subtitles.
```

## 자주 막히는 지점

- 대사는 반드시 따옴표 안에. 안 그러면 립싱크가 깨진다.
- 8초 클립에는 대사 한 문장, Omni Flash 1.2의 10~15초 클립에는 두 문장까지. 길면 샷을 나눠 Scenebuilder로 잇는다.
- 두 인물 대화는 화자를 외형·위치로 구분하고 음성 톤을 화자마다 적는다. 한 클립에 화자 두 명, 화자당 한 문장까지.
- 음성 참조(`@Voice`)는 소재 방식 영상에서만 된다. 프레임 방식에 넣으면 오류. 도움말 기준 단일 화자용이다.
- 8초를 넘는 클립은 Veo 3.1 Lite가 아니라 Omni Flash 1.2를 고른다. 구독이 없으면 10초, 구독하면 15초까지다.
- 연장(Extend)은 Omni Flash 1.2에서만 되고 Google AI Plus·Pro·Ultra 구독이 필요하다. Veo 3.1 Lite는 연장이 안 된다.
- 해상도·버전 같은 수치가 필요하면 support.google.com/flow/answer/16352836에서 다시 확인한다. 이 스킬의 사양 확인일은 2026-12-19이다.
- 한국에서 만든 결과물에는 가시 워터마크가 자동으로 붙는다(인도·한국·베트남 해당, Google One AI Ultra 20x 요금제 가입자는 제외). 토글로 끌 수 있는지는 확인 안 됨이므로, 납품용이라면 붙는다고 보고 감안한다.

## 다른 CLI 도구에서 쓰기

이 스킬은 `SKILL.md` + `name`·`description` frontmatter 구조라, Agent Skills를 읽는 도구라면 수정 없이 폴더째 옮겨 쓴다. 폴더 루트에 SKILL.md가 있어야 하고 `name`(flow-prompt)은 디렉터리명과 같아야 한다.

### Gemini CLI는 더 이상 개인 사용자 경로가 아니다

Google은 2026년 5월 19일 Gemini CLI를 Antigravity CLI로 전환한다고 공지했고, **2026년 6월 18일자로 Gemini CLI와 Gemini Code Assist IDE 확장이 Google AI Pro·Ultra 사용자와 무료 Gemini Code Assist 개인 사용자에게 요청 처리를 중단했다.** 이미 지난 일이므로 개인 계정으로 Gemini CLI를 새로 세팅하는 안내는 유효하지 않다.

- 출처: developers.googleblog.com "An important update: Transitioning Gemini CLI to Antigravity CLI" (2026-05-19 게시). 확인일 2026-09-21.
- 조직이 Gemini Code Assist Standard·Enterprise 라이선스나 Google Cloud를 통해 쓰는 경우, 그리고 유료 Gemini API 키로 접근하는 경우에는 Gemini CLI 접근이 유지된다.
- 대체 도구인 Antigravity CLI는 Agent Skills를 계속 지원한다고 공지돼 있다.

### 그래서 지금 할 일

1. 개인 계정이라면 Gemini CLI 대신 Antigravity CLI 또는 이미 쓰는 다른 Agent Skills 지원 도구에 이 폴더를 둔다.
2. 정확한 설치 경로와 명령은 도구마다 다르고 전환 직후라 바뀔 수 있다. **여기에 특정 경로나 명령을 적어 두지 않는다** — 해당 도구의 공식 문서에서 스킬 배치 경로를 확인한 뒤 그대로 따른다.
3. 도구가 스킬 목록을 보여주는 명령을 제공하면, 배치 후 flow-prompt가 실제로 잡히는지 먼저 확인하고 쓴다.

Claude에서 쓸 때는 이 절이 필요 없다. 스킬 폴더가 이미 등록돼 있으면 "Flow 프롬프트 만들어줘" 같은 요청만으로 발동한다.

## 설치

Claude Code 2.1.275 이상에서 다음 한 줄로 설치합니다.

```
/plugin install flow-prompt --marketplace qwerewqwerew/claude-skills
```
