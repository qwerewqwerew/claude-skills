# Flow 프롬프트 작성 예시

Google 공식 5형식(Cinematography + Subject + Action + Context + Style & Ambiance)으로 작성한 패턴과 완성 예시를 모았다. 새 프롬프트를 만들 때 구조 참고용으로 읽는다. 아바타 립싱크·음성 추가가 이 스킬의 주 용도이므로 관련 예시를 앞쪽에 둔다. 출처는 SKILL.md "출처와 단정 원칙"에 적힌 Google 1차 문서다.

## 목차

1. 항목별 작성 패턴
2. 음성 톤 지정 패턴
3. 예시 1 — 아바타 인사 영상 (립싱크·음성)
4. 예시 2 — 캐릭터 쿠킹 영상 (대사 포함)
5. 예시 3 — 제품 홍보 영상 (대사 없음)
6. 예시 4 — 대사 긴 영상의 샷 분할
7. 예시 5 — Omni Flash 영상 편집
8. 예시 6 — 이미지 생성 후 영상 생성 (2단계)
9. 예시 7 — 참조 이미지 분석 기반 프롬프트
10. 예시 8 — 두 인물 대화 영상 (Omni Flash 1.2)
11. 예시 9 — Flow Agent 브리프 (60초 멀티샷)
12. 자주 하는 실수

---

## 1. 항목별 작성 패턴

### Cinematography (카메라)

샷 크기(wide / medium / close-up), 앵글(eye-level / low angle), 무빙(static / dolly in / pan / tracking)을 적는다. 립싱크 영상은 입 모양이 잘 보이도록 medium close-up·static을 권한다.

- 예: `Medium close-up, eye-level, static camera.`

### Subject (주체)

외형을 형용사로 구체화한다. "여성"이 아니라 "30대 여성, 짧은 갈색 단발, 베이지 니트".

- 약함: `A woman.`
- 강함: `A friendly woman in her 30s with short brown hair, wearing a beige knit sweater.`

### Action (동작)

동사로 동작을 적되, 반응·자세 변화까지 넣으면 생동감이 산다. 말하는 영상이면 "looks into the camera and speaks"로 시선을 고정한다.

- 약함: `talking`
- 강함: `looks directly into the camera and speaks warmly, with a slight smile and a small hand gesture`

### Context (배경)

장소·시간대·배경 요소를 적는다.

- 예: `at a bright home desk by a side window, daytime.`

### Style & Ambiance (스타일·무드·조명)

미감·무드·조명을 한데 적는다. 5형식에서 조명은 이 항목에 들어간다.

- 예: `Clean, natural, friendly tutorial look, soft daylight, warm color temperature.`

### Dialogue / SFX / Negative (5형식 밖 기법)

- Dialogue: `A warm female voice says, "오늘은 Flow 사용법을 알려드립니다."`
- SFX / Ambient: `SFX: quiet room ambience.`
- Negative: 막연한 `no text`보다 `clean frame with no on-screen text or subtitles`.

---

## 2. 음성 톤 지정 패턴

대사가 있으면 화자 음성을 함께 묘사한다. 모델이 그 톤으로 음성을 생성한다.

| 톤 | 영문 표기 |
|----|-----------|
| 따뜻·차분 | a warm, calm voice |
| 활기참 | an energetic, bright voice |
| 진지 | a serious, measured voice |
| 느림 | a slow, deliberate voice |

성별·연령대도 함께 적는다. 예: `A warm, calm female voice in her 30s says, "..."`

여러 클립에서 같은 목소리를 유지하려면 음성 참조를 쓴다(모델명 → Omni Flash → Video → Ingredients, 프롬프트 아래 Add → Voices에서 선택, 프롬프트엔 `@Voice: 이름`). Omni Flash에서 소재를 쓰는 동영상 생성에서만 된다. Veo 3.1 Lite에서는 안 된다. 도움말은 이를 단일 화자 음성 참조라고 설명하므로, 화자가 둘 이상인 클립은 화자별 음성 톤 묘사로 구분한다.

---

## 3. 예시 1 — 아바타 인사 영상 (립싱크·음성)

본인 아바타(`@me`)가 카메라를 보고 한 문장 인사한다. 8초, 가로.

**라벨 스캐폴드**

```
[Cinematography] Medium close-up, eye-level, static camera.
[Subject] @me, looking directly into the camera.
[Action] Looks into the camera and speaks warmly with a slight smile.
[Context] At a bright home desk by a side window, daytime.
[Style & Ambiance] Clean friendly tutorial look, soft daylight, warm tone.
Dialogue: A warm, calm voice says, "안녕하세요, 오늘 영상을 시작합니다."
SFX: quiet room ambience.
Negative: clean frame with no on-screen text or subtitles.
```

**Flow 입력용 (산문)**

```
Medium close-up, eye-level, static camera. @me looks directly into the camera and
speaks warmly with a slight smile, at a bright home desk by a side window in
daytime. Clean friendly tutorial look, soft daylight, warm tone. A warm, calm
voice says, "안녕하세요, 오늘 영상을 시작합니다." SFX: quiet room ambience.
No on-screen text or subtitles.
```

해설: 대사가 있는 영상이므로 모델은 Omni Flash 1.2, 8초, 16:9를 전제로 했다. 아바타는 `@me`로 부른다(EEA·영국·스위스 미지원). 립싱크 정확도를 위해 대사는 한 문장, medium close-up·static. 음성 톤은 warm·calm으로 가정.

## 4. 예시 2 — 캐릭터 쿠킹 영상 (대사 포함)

참고 이미지로 만든 강아지 셰프 캐릭터가 말한다. 소재 참조, 8초, 가로.

**라벨 스캐폴드**

```
[Cinematography] Medium shot, slow dolly in.
[Subject] @ChefDog, a small white Maltese in a tiny chef's hat.
[Action] Stirs a pot with a wooden spoon, then looks at the camera cheerfully.
[Context] A cozy forest campsite beside a campfire at dusk.
[Style & Ambiance] Cinematic 35mm, cozy, warm campfire glow.
Dialogue: A cheerful, bright voice says, "오늘 메뉴는 스튜입니다."
SFX: campfire crackle.
Negative: no on-screen text, no watermark.
```

**Flow 입력용 (산문)**

```
Medium shot, slow dolly in. @ChefDog, a small white Maltese in a tiny chef's hat,
stirs a pot with a wooden spoon and then looks at the camera cheerfully, at a cozy
forest campsite beside a campfire at dusk. Cinematic 35mm, cozy, warm campfire glow.
A cheerful, bright voice says, "오늘 메뉴는 스튜입니다." SFX: campfire crackle.
No on-screen text, no watermark.
```

해설: 대사가 있는 영상이므로 모델은 Omni Flash 1.2, 8초, 16:9다. Omni Flash 1.2의 소재 참조는 3~10초(구독 시 3~15초)에서 되고, Veo 3.1 Lite의 소재 참조는 8초에서만 된다. 캐릭터는 소재로 넣고 `@ChefDog`로 부른다. 소재 이미지는 단색·분리 배경으로 준비하면 합성이 안정적이다.

## 5. 예시 3 — 제품 홍보 영상 (대사 없음)

대사가 없으면 Dialogue를 빼고 사운드는 음악·SFX만 적는다. 모델은 Veo 3.1 Lite, 6초, 9:16.

**라벨 스캐폴드**

```
[Cinematography] Slow 360 orbit shot, close-up.
[Subject] A matte black wireless earbud case on a reflective surface.
[Action] Rotating slowly as light sweeps across it.
[Context] A dark studio with a single key light.
[Style & Ambiance] Sleek premium product look, high contrast, cool tone.
SFX: soft ambient synth pad.
Negative: no hands, no text overlay.
```

**Flow 입력용 (산문)**

```
Slow 360 orbit shot, close-up of a matte black wireless earbud case on a reflective
surface, rotating slowly as light sweeps across it, in a dark studio with a single
key light. Sleek premium product look, high contrast, cool tone. SFX: soft ambient
synth pad. No hands, no text overlay.
```

## 6. 예시 4 — 대사 긴 영상의 샷 분할

8초 클립 기준으로 대사가 두 문장 이상이면 샷을 나눠 한 문장씩 배분한다. Scenebuilder로 이어 붙인다.

```
[Shot 1 / 8s]
[Cinematography] Medium close-up, static.
[Subject] @me at a desk.
[Action] Looks into the camera and speaks.
[Context] Bright home office, daytime.
[Style & Ambiance] Friendly tutorial look, soft daylight.
Dialogue: A warm voice says, "오늘은 Flow 사용법을 배웁니다."

[Shot 2 / 8s]
[Cinematography] Medium close-up, static.
[Subject] @me at the same desk.
[Action] Continues speaking, gestures to the side.
[Context] Same bright home office.
[Style & Ambiance] Same friendly look, consistent lighting.
Dialogue: The same warm voice says, "먼저 화면비부터 정해 볼게요."
```

해설: 대사가 있는 영상이므로 모델은 Omni Flash 1.2, 샷당 8초, 16:9다. 두 샷은 같은 외형·조명·음성으로 적어 일관성을 잡는다. 대사는 샷당 한 문장, 20자 안쪽으로 끊었다. Scenebuilder에서 Shot 1 → Shot 2 순으로 배치한다. Plus·Pro·Ultra 구독자는 Omni Flash 1.2로 한 클립을 15초까지 만들 수 있으므로, 두 문장을 12~15초 한 클립에 넣는 안도 함께 제시한다.

## 7. 예시 5 — Omni Flash 영상 편집

이미 만든 클립을 말로 고친다. 한 번에 하나씩 지시한다.

```
(입력) 캠프파이어 앞 강아지 셰프 클립
편집 1: Replace the background with a snowy mountain at night. Keep @ChefDog unchanged.
편집 2 (별도 생성): Insert a steaming mug on the table to the dog's right.
```

해설: 기존 영상 편집은 Omni Flash 전용이며 EEA·스위스·영국에서는 지원되지 않는다. 한 번에 고를 수 있는 구간은 최대 10초(Plus·Pro·Ultra 구독 시 15초)이고, 맥락을 유지한 채 최대 3턴까지 이어서 다듬을 수 있다. Omni 1.2 Flash 발표 글은 제품·배경 교체, 조명·날씨 변경, 화면비 전환을 다중 턴 편집의 예로 든다. 유지할 대상은 `Keep @ChefDog unchanged`처럼 명시적으로 고정한다. 연장한 클립에는 삽입·삭제·카메라 편집을 적용할 수 없다.

## 8. 예시 6 — 이미지 생성 후 영상 생성 (2단계)

**1단계 — 이미지 프롬프트 (Nano Banana 3, 시작 프레임)**

```
Eye-level shot on a 35mm lens, shallow depth of field, warm campfire light from
the right with soft blue dusk light behind. A pine forest fades into dusk in the
background; a stone campfire with a small pot sits in the midground. In the
foreground, a small white Maltese dog wearing a tiny white chef's hat sits beside
the pot, looking down at it. Cinematic film look with gentle grain.
```

**2단계 — 영상 프롬프트 (프레임 방식, 산문)**

```
Slow dolly in. The dog stirs the pot with a wooden spoon, then looks up at the
camera cheerfully. A cheerful voice says, "오늘 메뉴는 스튜입니다." SFX: campfire crackle.
```

해설: 1단계는 Nano Banana 계열 이미지 모델, 2단계는 대사가 있으므로 Omni Flash 1.2 8초를 전제로 했다. Omni의 프레임 방식 생성은 웹에서만 된다. 1단계 이미지를 시작 프레임으로 넣는다(모델명 → Video → Frames의 "+ Add start frame"). 2단계는 프레임 사이 동작만 적고 외형은 다시 묘사하지 않는다. 음성 참조가 필요하면 프레임이 아니라 소재 방식으로 바꾼다.

## 9. 예시 7 — 참조 이미지 분석 기반 프롬프트

사용자가 카페에 앉은 여성 사진을 올리고 "이 사진 움직이게 해줘, 커피 한 모금 마시는 걸로"라고 요청한 경우. 역할은 시작 프레임으로 추정한다.

**이미지 분석 결과 (사용자 검증용)**

| 항목 | 이미지에서 읽은 값 |
|------|-------------------|
| 구도·앵글 | medium shot, eye-level, 얕은 심도 |
| 주체 외형 | 20대 후반 여성, 긴 검은 머리, 크림색 스웨터, 흰 머그잔을 양손으로 감쌈 |
| 배경·장소 | 창가 카페 테이블, 뒤로 흐릿한 실내 |
| 조명·무드·스타일 | 창측 자연광, 따뜻한 색온도, 잔잔한 무드, 실사 |
| 이미지 역할 | 시작 프레임 ("이 사진 움직이게"에서 추정) |

**영상 프롬프트 (프레임 방식, 산문)**

```
Static camera. She slowly lifts the mug to her lips, takes a quiet sip, then
lowers it with a soft, content smile, glancing out the window. Ambient noise:
gentle cafe murmur and faint clinking of cups.
```

해설: 대사가 없는 클립이므로 모델은 Veo 3.1 Lite를 전제로 했다. 프레임 방식이므로 외형·배경·조명은 프롬프트에 반복하지 않고 동작·시선·사운드만 적었다. 같은 이미지를 소재 역할로 쓴다면(여러 클립에서 같은 인물 유지) 분석한 외형을 Subject에 그대로 옮기고 `@애셋명`으로 참조한다.

## 10. 예시 8 — 두 인물 대화 영상 (Omni Flash 1.2)

두 진행자가 한 문장씩 주고받는다. 10초, 가로. 화자를 외형과 위치로 구분하고 음성 톤을 따로 적는다.

**라벨 스캐폴드**

```
[Cinematography] Medium two-shot, eye-level, static camera.
[Subject] Two presenters side by side: a woman on the left in a navy blazer, a man on the right in a gray hoodie.
[Action] The woman turns to her co-host and speaks; the man nods, then replies.
[Context] At a studio desk with a soft-lit backdrop.
[Style & Ambiance] Clean studio look, soft key light, neutral tone.
Dialogue 1: The woman on the left says in a bright, energetic voice, "오늘 주제는 영상 프롬프트입니다."
Dialogue 2: The man on the right replies in a calm, low voice, "차근차근 같이 해 보죠."
SFX: quiet studio ambience.
Negative: clean frame with no on-screen text or subtitles.
```

**Flow 입력용 (산문)**

```
Medium two-shot, eye-level, static camera. Two presenters sit side by side at a
studio desk with a soft-lit backdrop. The woman on the left in a navy blazer turns
to her co-host and says in a bright, energetic voice, "오늘 주제는 영상 프롬프트입니다."
The man on the right in a gray hoodie nods and replies in a calm, low voice,
"차근차근 같이 해 보죠." Clean studio look, soft key light, neutral tone.
SFX: quiet studio ambience. No on-screen text or subtitles.
```

해설: 모델은 Omni Flash 1.2, 10초, 16:9를 전제로 했다. 다중 화자 대사는 Omni 1.2 Flash 발표 글에 적힌 기능이다. 한 클립에 화자 두 명, 화자당 한 문장으로 잡은 것은 이 스킬의 작업 기준이다. `@Voice`는 도움말 기준 단일 화자 음성 참조라서 쓰지 않고 음성 톤 묘사로 두 목소리를 구분했다. 두 사람의 입 모양이 모두 보이도록 two-shot·static으로 뒀다.

## 11. 예시 9 — Flow Agent 브리프 (60초 멀티샷)

사용자가 Google AI Ultra 구독자이고 데스크톱 웹에서 개편 에이전트를 쓴다고 밝힌 경우에만 낸다. 조건이 맞지 않으면 예시 4처럼 샷을 나눈다.

```
Create a 45-second 16:9 intro video for an online coding class, aimed at adult
beginners.

Shot list: (1) 5s — title card with the class logo animating in. (2) 10s — an
instructor at a bright desk greeting the viewer. (3) 15s — screen-style motion
graphics showing three steps: plan, prompt, review. (4) 10s — a learner typing and
smiling at a finished web page. (5) 5s — closing card with the logo.

Style: clean, friendly tutorial look, soft daylight, warm neutral palette.

Voiceover (Korean, warm and calm female voice in her 30s):
"코딩이 처음이어도 괜찮습니다. 계획하고, 프롬프트를 쓰고, 결과를 검토합니다. 오늘 첫 페이지를 완성합니다."

Music: light, upbeat acoustic track at a moderate tempo, kept under the voiceover.

References: I will upload the class logo and one photo of the instructor.
```

해설: 개편 에이전트는 2026-12-15부터 Google AI Ultra 구독자에게 데스크톱 웹 조기 접근으로 열렸고 멀티샷 최대 60초를 다룬다(Google 블로그 2026-12-15). 브리프 형식은 Google이 정한 입력 형식이 아니라 이 스킬의 작업 기준이다. 에이전트가 생성하는 이미지·영상은 크레딧을 쓰므로 "생성 전 확인" 설정을 켜 둔다. 에이전트가 낸 샷 리스트에서 개별 샷을 고칠 때는 그 샷만 5형식으로 다시 써서 넘긴다.

## 12. 자주 하는 실수

- 대사를 따옴표 없이 적는다 → 립싱크가 깨진다. 반드시 따옴표로.
- 한 클립에 대사를 여러 문장 넣는다 → 입 모양이 어긋난다. 8초 클립은 한 문장, Omni Flash 1.2의 10~15초 클립은 두 문장까지로 잡고 그 이상은 샷을 나눈다.
- 두 인물 대화에서 화자를 이름으로만 부른다 → 누가 말하는지 섞인다. 외형·위치로 구분하고 음성 톤을 화자마다 적는다.
- 화자 여러 명에게 `@Voice`를 하나씩 건다 → 도움말은 음성 참조를 단일 화자용으로 설명한다. 여러 개를 거는 방법은 확인 안 됨이므로 음성 톤 묘사로 구분한다.
- 대사 있는 영상을 Veo 3.1 Lite 전제로 낸다 → 이 스킬의 기본값은 대사가 있으면 Omni Flash 1.2다. 음성 참조·커스텀 음성도 Omni에만 있다.
- 조건 확인 없이 Flow Agent 60초 브리프를 낸다 → 개편 에이전트는 Google AI Ultra·데스크톱 웹 조기 접근이다. 구독과 환경을 먼저 묻는다.
- 프레임 방식 영상에 음성 참조(`@Voice`)를 넣는다 → 오류. 음성 참조는 소재 방식에서만.
- 아바타와 캐릭터를 혼동한다 → `@me`는 본인, `@캐릭터명`은 참고 이미지 캐릭터.
- 클립 길이를 10초로 잡고 Veo 3.1 Lite를 고른다 → Veo 3.1 Lite는 8초까지. 8초를 넘으면 Omni Flash 1.2(구독 없음 10초, 구독 시 15초까지).
- 연장(Extend)을 Veo 3.1 Lite로 기대한다 → Veo 3.1 Lite는 연장을 지원하지 않는다. 연장은 **Omni Flash 1.2**에서만 되고 Google AI Plus·Pro·Ultra 구독자 전용이다.
- 구독 없이 15초 클립·연장·업스케일을 계획한다 → 구독이 없으면 Omni Flash 1.2는 10초까지이고 연장·업스케일은 쓸 수 없다. 샷을 나눠 Scenebuilder로 잇는다.
- Veo 3.1 Fast·Veo 3.1 Quality·Omni Flash 1.1을 전제로 프롬프트를 낸다 → 2026-12-19 확인 기준 Flow 모델 도움말 목록에 없다. Omni Flash 1.2나 Veo 3.1 Lite로 낸다.
- 업로드한 영상 속 인물의 말을 바꾸려 한다 → 업로드 영상 속 인물의 말을 편집·생성하는 작업은 어느 지역에서도 지원하지 않는다. 대사는 새로 생성하는 클립에 넣는다.
- 텍스트 프롬프트가 입력 이미지와 모순된다 → 이미지를 보완만 하도록 맞춘다.
- 참조 이미지의 역할(프레임/소재/스타일)을 정하지 않고 만든다 → 역할에 따라 작성법이 달라지므로 먼저 확인한다.
- 프레임 역할 이미지의 외형을 프롬프트에 다시 묘사한다 → 이미지와 충돌해 인물이 변형된다. 동작·사운드만 적는다.
- 해상도·버전 같은 수치를 출처 없이 단정한다 → support.google.com/flow/answer/16352836에서 재확인한다. 이 문서의 사양 확인일은 2026-12-19이다.
- 한국 사용자에게 워터마크가 없다고 말한다 → 인도·한국·베트남 사용자에게는 가시 워터마크가 자동 적용된다(Google One AI Ultra 20x 요금제 가입자는 제외). 이 지역에서 토글로 끌 수 있는지는 확인 안 됨.
