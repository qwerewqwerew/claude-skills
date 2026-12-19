# ppt-kit

Figma 디자인을 한국어 PPT 템플릿으로 옮기는 플러그인입니다. 스킬 3개가 한 파이프라인으로 이어집니다.

| 스킬 | 하는 일 |
|---|---|
| `extract-token` | Figma 로컬 사본(`.fig`/`.deck`)에서 색·글꼴·간격·변수 같은 디자인 토큰을 뽑아 JSON으로 저장합니다 |
| `stitch-ppt` | 토큰과 원고로 Google Stitch 화면을 만들고, 내보낸 이미지를 16:9 PPTX로 조립합니다. 테마를 바꿀 수 있습니다 |
| `stitch-ppt-54` | 5:4 오렌지·차콜 비즈니스 PPTX를 만듭니다. 테마는 고정입니다 |

## 필요한 것

- Python 3.10 이상과 `python-pptx`, `Pillow`: `pip install python-pptx Pillow`
- Node 18 이상(`extract-token`만 사용)

## 실행하는 것과 내보내는 것

- `extract-token`은 처음 실행할 때 `scripts/` 폴더에서 `npm ci`를 실행해 `package-lock.json`에 고정된 npm 패키지 5개(`adm-zip`, `fig-kiwi`, `fzstd`, `kiwi-schema`, `pako`)를 npm 레지스트리에서 내려받습니다. 이후 `node scripts/fig_decode.mjs`와 Python 스크립트로 로컬 파일만 읽고 씁니다.
- `stitch-ppt`·`stitch-ppt-54`의 조립 스크립트(`assemble_pptx.py`)는 로컬 이미지와 JSON만 읽어 PPTX를 씁니다. 네트워크를 쓰지 않습니다.
- 슬라이드 화면 생성은 Google Stitch에서 합니다. 사용자의 Claude 환경에 Stitch MCP 도구가 연결돼 있으면 그 도구로 원고와 디자인 지시를 Stitch에 보냅니다. 연결돼 있지 않으면 Stitch에 붙여 넣을 프롬프트만 만들어 주고, 사용자가 직접 Stitch에서 생성해 내보냅니다.
- 이 플러그인은 위 외에 데이터를 외부로 보내지 않고, Claude 권한 설정을 바꾸지 않습니다.

## 설치

Claude Code 2.1.275 이상에서 다음 한 줄로 설치합니다.

```
/plugin install ppt-kit --marketplace qwerewqwerew/claude-skills
```

## 라이선스

MIT
