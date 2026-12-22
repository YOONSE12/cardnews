# cardnews

주제 하나로 카드뉴스 8장(1080×1080 PNG)을 만드는 Claude Code 스킬입니다.

```
/cardnew 패스키가 비밀번호를 대체하는 이유
```

## 진행 순서

1. **자료조사** — 서브에이전트 `cardnews-researcher`가 웹에서 출처가 붙은 사실을 모읍니다.
2. **핵심 메시지 1개** — 8장 전체가 뒷받침할 한 문장을 정합니다.
3. **장별 문구 8장** — 표지, 문제 제기, 본론 4장, 정리, 출처.
4. **팩트체크** — 서브에이전트 `cardnews-factchecker`가 문구의 주장을 출처 원문과 대조합니다. 통과하지 못한 주장은 싣지 않습니다.
5. **HTML 카드 디자인** — 문구를 디자인 틀에 채웁니다.
6. **이미지 저장** — Chrome으로 카드마다 PNG를 저장합니다.

자료조사와 팩트체크를 서브에이전트로 나눈 것은 문구를 쓰는 쪽과 검증하는 쪽을 분리하기 위해서입니다.

## 사용 예시

### 새로 만들기

슬래시 명령 뒤에 주제를 한 줄로 적습니다. 주제는 구체적일수록 좋습니다.

```
/cardnew 패스키가 비밀번호를 대체하는 이유
/cardnew 2026년 전기차 보조금이 달라진 점
```

명령 없이 말로 요청해도 같은 스킬이 실행됩니다.

```
수면 부족이 집중력에 미치는 영향으로 카드뉴스 만들어 줘
이 주제를 인스타 카드 8장으로 정리해 줘: 전세 계약 전에 확인할 것
```

### 결과물

`/cardnew 패스키가 비밀번호를 대체하는 이유`를 실행하면 이런 폴더가 생깁니다.

```
카드뉴스/2026-12-22-패스키-비밀번호-대체/
├── research.md      출처가 붙은 사실 목록
├── cards.json       핵심 메시지와 8장 문구
├── factcheck.md     주장별 판정 (통과·수정·삭제)
├── cards.html       카드 8장이 담긴 페이지
└── 01.png ~ 08.png  최종 이미지 (1080×1080)
```

완성된 카드 8장입니다. 표지, 문제 제기, 본론 4장, 정리, 출처 순서입니다.

<table>
  <tr>
    <td><img src="docs/example/01.png" alt="1장 표지: 비밀번호 대신 패스키를 쓰는 이유" width="200"></td>
    <td><img src="docs/example/02.png" alt="2장 문제 제기" width="200"></td>
    <td><img src="docs/example/03.png" alt="3장 본론 01" width="200"></td>
    <td><img src="docs/example/04.png" alt="4장 본론 02: 피싱이 통하지 않습니다" width="200"></td>
  </tr>
  <tr>
    <td><img src="docs/example/05.png" alt="5장 본론 03" width="200"></td>
    <td><img src="docs/example/06.png" alt="6장 본론 04" width="200"></td>
    <td><img src="docs/example/07.png" alt="7장 정리" width="200"></td>
    <td><img src="docs/example/08.png" alt="8장 출처" width="200"></td>
  </tr>
</table>

같은 이름의 폴더가 이미 있으면 끝에 `-2`, `-3`이 붙고, 이전 결과는 덮어쓰지 않습니다.

### 만든 뒤 고치기

이미 만든 카드뉴스도 말로 고칠 수 있습니다.

```
3번 카드 제목을 더 짧게 줄여 줘
테마를 coral로 바꿔서 다시 저장해 줘
```

문구를 직접 고치려면 `cards.json`을 수정한 뒤 렌더 스크립트를 다시 돌립니다. `cards.html`은 다시 만들 때 덮어쓰이므로 직접 고치지 않습니다.

```bash
node .claude/skills/cardnew/scripts/render.mjs "카드뉴스/2026-12-22-패스키-비밀번호-대체"
```

## 구성

| 경로 | 역할 |
|---|---|
| `.claude/skills/cardnew/SKILL.md` | 6단계를 지휘하는 스킬 본체 |
| `.claude/skills/cardnew/assets/template.html` | 카드 디자인 틀 (CSS) |
| `.claude/skills/cardnew/assets/example.json` | 문구 파일(`cards.json`) 형식 예시 |
| `.claude/skills/cardnew/scripts/render.mjs` | `cards.json` → `cards.html` → PNG 8장 |
| `.claude/agents/cardnews-researcher.md` | 자료조사 서브에이전트 |
| `.claude/agents/cardnews-factchecker.md` | 팩트체크 서브에이전트 |
| `.github/ISSUE_TEMPLATE/cardnews.yml` | 이슈 주문 양식 |
| `.github/workflows/cardnews-order.yml` | 이슈 주문을 처리하는 워크플로 |

## 로컬에서 쓰기

Node 22 이상과 Chrome이 필요합니다. 따로 설치할 패키지는 없습니다.

이 저장소 폴더에서 Claude Code를 열고 `/cardnew <주제>`를 입력합니다. 결과는 `카드뉴스/<날짜>-<주제>/`에 저장됩니다.

렌더 스크립트만 따로 돌릴 수도 있습니다.

```bash
node .claude/skills/cardnew/scripts/render.mjs "카드뉴스/<폴더>"
```

## 이슈로 주문하기

저장소의 **Issues → New issue → 카드뉴스 주문**에서 주제를 적어 이슈를 열면, GitHub Actions가 스킬을 실행하고 완성된 이미지 8장을 그 이슈에 댓글로 올립니다. 5~10분쯤 걸립니다.

- 저장소 소유자와 협업자의 이슈만 처리합니다.
- 결과물은 `cardnews-output` 브랜치의 `issue-<번호>/` 폴더에 커밋됩니다.

### 필요한 설정

저장소 시크릿에 다음 중 하나를 등록합니다 (Settings → Secrets and variables → Actions).

- `CLAUDE_CODE_OAUTH_TOKEN` — `claude setup-token`으로 발급
- `ANTHROPIC_API_KEY`

## 디자인 바꾸기

색, 글자 크기, 여백은 `template.html`의 CSS에서 고칩니다. 테마는 `indigo`, `emerald`, `coral`, `slate` 네 가지이고 `cards.json`의 `theme`으로 고릅니다.
