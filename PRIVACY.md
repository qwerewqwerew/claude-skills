# 개인정보처리방침 (Privacy Policy)

시행일: 2026-12-19 · 적용 대상: 이 저장소의 플러그인 `flow-prompt`, `ppt-kit`, `hands-on-manual`, `session-to-prompt`

## 요약

이 저장소의 플러그인은 개인정보를 수집·저장·전송하지 않습니다. 플러그인 제작자는 서버를 운영하지 않으며, 사용자가 Claude에 입력하거나 플러그인이 읽은 내용을 받아 보관하지 않습니다.

## 플러그인별 데이터 처리

| 플러그인 | 읽는 것 | 쓰는 것 | 외부로 보내는 것 |
|---|---|---|---|
| `flow-prompt` | 사용자가 대화에 준 장면 설명과 참조 이미지 | 없음(대화 안에서 프롬프트 문장만 만듦) | 없음 |
| `hands-on-manual` | 사용자가 준 주제·자료, 사용자가 직접 만든 로컬 발행 프로필(`~/.claude/manual-profiles/`) | 사용자 작업 폴더의 매뉴얼 파일 | 없음 |
| `session-to-prompt` | 사용자가 고른 대화 로그 | 사용자 작업 폴더의 프롬프트 파일 | 없음 |
| `ppt-kit` | 사용자가 준 Figma 로컬 사본(`.fig`/`.deck`), 원고, 이미지 | 사용자 작업 폴더의 토큰 JSON·PPTX | 아래 참고 |

`ppt-kit`의 외부 통신:

- `extract-token`은 처음 실행할 때 `npm ci`로 `package-lock.json`에 고정된 공개 npm 패키지를 npm 레지스트리에서 내려받습니다. 이때 사용자 데이터는 보내지 않습니다.
- `stitch-ppt`·`stitch-ppt-54`는 사용자의 Claude 환경에 Google Stitch MCP 도구가 연결돼 있을 때만 그 도구로 원고와 디자인 지시를 Google Stitch에 보냅니다. 이 전송에는 Google의 약관과 개인정보처리방침이 적용되며, 플러그인 제작자는 그 데이터를 받지 않습니다. 도구가 연결돼 있지 않으면 프롬프트만 만들어 주고 아무것도 보내지 않습니다.

## Claude와 Anthropic

플러그인은 Claude 안에서 실행됩니다. 대화 내용의 처리와 보관은 사용자와 Anthropic 사이의 약관과 Anthropic 개인정보처리방침을 따릅니다.

## 아동

이 플러그인들은 18세 미만을 대상으로 하지 않습니다.

## 변경과 문의

이 방침을 바꾸면 이 파일을 고치고 시행일을 갱신합니다. 변경 이력은 저장소의 커밋 기록에서 볼 수 있습니다. 문의는 [GitHub Issues](https://github.com/qwerewqwerew/claude-skills/issues)로 받습니다.
