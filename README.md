# 🎛️ AI가 만든 UI를 프로 수준으로 — 접근성·레이아웃·모션·타이포·컬러·문구 17개 인터페이스 스킬 (Interfaces 한국어판)

한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [jakubkrehel/skills](https://github.com/jakubkrehel/skills) (License: MIT) — 본 저장소는 인기 AI 스킬을 한국어 환경에서 바로 쓰기 쉽게 번역·현지화한 버전입니다.

## 3초 훅 (빠른 요약)

- **무엇인가요?** 디자인 엔지니어 Jakub Krehel이 개인 사이트 [jakub.kr](https://jakub.kr/)와 디자인 엔지니어링 매거진 [Interfaces](https://interfaces.dev/)에 쓰는 글을 AI 코딩 에이전트용 스킬 17개로 묶은 모음집입니다. AI가 만든 화면을 **접근성 · 레이아웃 · UX 라이팅 · 타이포그래피 · 컬러 · UI 폴리시 · 모션** 일곱 영역에서 점검하고, 정확한 수치(반경·그림자·지속시간·이징·대비 기준)로 고칩니다.
- **3초 사용법:** 화면을 만들거나 고친 뒤 `/better-interface`(전 영역 통합 리뷰)를 부르거나, 영역별로 `better-motion`·`better-typography`·`better-colors`·`better-accessibility`·`better-layout`·`better-ui`·`better-writing`을 부르면 됩니다. PR·브랜치 변경분만 보려면 `/interface-review`, 실제 페이지가 어떻게 만들어졌는지 보려면 `/explain-interface`를 씁니다.
- **3초 설치**

  ```bash
  # 어떤 에이전트에서든 (skills CLI)
  npx skills add pyojeonglim/interface-skills-ko
  ```

  ```bash
  # Claude Code 플러그인으로 설치
  /plugin marketplace add pyojeonglim/interface-skills-ko
  /plugin install interfaces@interfaces
  ```

- **한국어판 안내:** `README.md`와 핵심 스킬 7개(`better-interface`, `better-ui`, `better-motion`, `better-typography`, `better-colors`, `better-accessibility`, `better-layout`)의 `SKILL.md`, 그리고 `better-interface`가 쓰는 `review-format.md`를 한국어로 번역했습니다. 원문은 각각 `README.en.md`, `SKILL.en.md`, `review-format.en.md`에 그대로 보존했습니다. 나머지 10개 스킬 문서(`better-writing`, `interface-review`, `explain-interface`, `break`, `build-design`, `state-machine`, `variant`, `viewport-audit`, `afk`, `upskill`)와 각 스킬의 참고 문서(`*.md`), `scripts/`, `AGENTS.md`, 플러그인 매니페스트는 원본 그대로(영문)입니다. 스킬 이름·명령어·CSS 값·표현은 원본과 동일합니다.

---

원래 README:

<a href="https://interfaces.dev/">
  <img width="320" height="168" alt="interfaces.dev" src="https://ho1jr3x2dcwdu3t5.public.blob.vercel-storage.com/og-readme.png" />
</a>

[![skills.sh](https://skills.sh/b/jakubkrehel/skills)](https://skills.sh/jakubkrehel/skills)

UI, 모션, 타이포그래피, 컬러, 접근성, 레이아웃, 제품 문구를 다루는 에이전트 스킬 모음입니다. 좋은 인터페이스를 만드는 데 씁니다.

이 스킬들은 제 개인 웹사이트([jakub.kr](https://jakub.kr/))와 디자인 엔지니어링 매거진 [Interfaces](https://interfaces.dev/)에 쓰는 주제를 다룹니다.

## 설치

```bash
npx skills add pyojeonglim/interface-skills-ko
```

## 좋은 인터페이스를 만드는 스킬

- [**better-interface**](skills/better-interface/SKILL.md): 화면·플로우·인터페이스 전체를 **접근성**, **레이아웃**, **문구**, **타이포그래피**, **컬러**, **UI 폴리시**, **모션** 일곱 영역에서 리뷰하고 우선순위가 매겨진 리포트 하나로 돌려줍니다.
- [**better-ui**](skills/better-ui/SKILL.md): 표면과 아이콘을 다듬습니다. **모서리 반경**, **광학 정렬**, **그림자**, **아이콘 상태**, 이 네 가지에 정확한 값을 줍니다.
- [**better-motion**](skills/better-motion/SKILL.md): 무엇을 움직여야 할지 정하고 구현합니다. **지속시간**, **이징**, **스케일**, **이동 거리**, 이 네 가지에 정확한 값을 주고, **등장**, **퇴장**, **아이콘 교체**, **공유 레이아웃 애니메이션**, **드래그** 레시피를 줍니다.
- [**better-typography**](skills/better-typography/SKILL.md): 타입 스케일과 간격부터 **폰트 기능**, **줄바꿈**, **말줄임**, **문장부호**, 이 모든 범위에서 텍스트가 렌더링되는 방식을 정하고 리뷰합니다.
- [**better-colors**](skills/better-colors/SKILL.md): **팔레트 생성**, **시맨틱 토큰 이름 짓기**, **표기 변환**, **대비 측정**, 이 네 가지로 컬러 시스템을 만들고 점검합니다.
- [**better-accessibility**](skills/better-accessibility/SKILL.md): **키보드와 포커스 동작**, **ARIA**, **접근성 이름**, **폼**, **스크린리더 안내**, **모션**, **확대**, 이 모든 항목을 WCAG 2.2 기준으로 리뷰하고 고칩니다.
- [**better-layout**](skills/better-layout/SKILL.md): **그룹화**, **정렬**, **읽기 순서**, **반응형 구조**, 번역문이 길어질 여백을 정해, 크기·언어·방향이 바뀌어도 레이아웃이 버티게 합니다.
- [**better-writing**](skills/better-writing/SKILL.md): **라벨**, **에러**, **빈 상태**, **확인 문구** 같은 인터페이스 문구를 쓰고 리뷰해, 제품의 목소리에 맞고 다음 행동을 알려 줍니다.
- [**interface-review**](skills/interface-review/SKILL.md): **브랜치**, **PR**, 커밋하지 않은 변경이 새로 만들거나 망가뜨린 인터페이스 문제를 접근성·레이아웃·문구·타이포·컬러·UI·모션 전 영역에서 리뷰합니다. 사용자가 직접 호출.
- [**explain-interface**](skills/explain-interface/SKILL.md): 웹사이트·시각 효과·애니메이션이 어떻게 만들어졌는지 **실제 URL** 또는 스크린샷에서 설명합니다. 사용자가 직접 호출.
- [**break**](skills/break/SKILL.md): 고른 컴포넌트를 그 컴포넌트에 닿을 수 있는 모든 시나리오에 임시 페이지로 렌더링해 스트레스 테스트합니다. 사용자가 직접 호출.
- [**build-design**](skills/build-design/SKILL.md): Figma 파일이나 디자인 이미지에서 UI를 만들어 디자인과 일치시킵니다. 프로젝트에 이미 있는 토큰과 컴포넌트를 씁니다.
- [**state-machine**](skills/state-machine/SKILL.md): 고른 컴포넌트의 모든 상태를 목 데이터와 스위처가 있는 일회용 페이지로 렌더링해 상태별로 작업할 수 있게 합니다. 사용자가 직접 호출.
- [**variant**](skills/variant/SKILL.md): 작업 중인 컴포넌트의 **변형** 여러 개를 만들어 비교하고 하나를 고르게 돕습니다. 사용자가 직접 호출.
- [**viewport-audit**](skills/viewport-audit/SKILL.md): 앱을 휴대폰부터 데스크톱까지 모든 너비에서 점검하고, 깨지거나 어색한 곳이 있으면 고친 뒤 전후 스크린샷에 표시를 달아 데스크톱에 저장합니다. 사용자가 직접 호출.
- [**afk**](skills/afk/SKILL.md): 자리를 비운 동안 프로젝트를 굴러가게 합니다. 개선점과 새 아이디어를 찾아, 가장 좋은 것을 로컬 브랜치에 만들고 돌아오면 읽을 리포트를 남깁니다. 사용자가 직접 호출.
- [**upskill**](skills/upskill/SKILL.md): 프로젝트와 그 프로젝트에서 나눈 과거 에이전트 세션을 살펴, 시간을 가장 많이 아껴 줄 스킬, 훅, 자동화를 제안하고, 고른 것을 만들어 줍니다. 사용자가 직접 호출.

## 영역별 빠른 선택 가이드

| 이런 상황이면 | 이 스킬 |
| --- | --- |
| AI가 만든 화면 전체를 한 번에 점검하고 싶다 | `better-interface` |
| 움직임이 어색하거나 너무 많다 | `better-motion` |
| 글자가 작거나 줄바꿈·숫자가 흔들린다 | `better-typography` |
| 대비가 안 맞거나 컬러 토큰이 뒤죽박죽이다 | `better-colors`, `better-accessibility` |
| 키보드·스크린리더로 못 쓴다 | `better-accessibility` |
| 모서리·그림자·아이콘이 들쭉날쭉하다 | `better-ui` |
| 번역했더니 레이아웃이 무너진다 | `better-layout` |
| 라벨·에러 문구가 어색하다 | `better-writing` |
| PR에 들어온 UI 변경만 보고 싶다 | `interface-review` |
| 이 사이트의 효과가 어떻게 만들어졌는지 궁금하다 | `explain-interface` |
| Figma 시안을 코드로 옮기고 싶다 | `build-design` |

## 라이선스

MIT License. 원작자 © 2026 Jakub Krehel. [LICENSE](LICENSE)를 참고하세요.
