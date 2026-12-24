---
name: better-typography
description: "Sets and reviews how text renders, from the type scale and spacing to font features, wrapping, truncation and punctuation. | 한국어: 타입 스케일과 간격부터 폰트 기능·줄바꿈·말줄임·문장부호까지 텍스트가 렌더링되는 방식을 정하고 리뷰합니다."
---

# 타이포그래피 (Typography)

이 스킬은 타입 스케일과 간격부터 폰트 로딩, 줄바꿈, 문장부호까지 텍스트가 렌더링되는 방식을 정하고 리뷰합니다. 모든 수정은 프로젝트의 스타일 시스템으로 쓰며, [치트 시트](css-cheat-sheet.md)는 뚜렷한 유틸리티가 없는 선언마다 Tailwind 형태를 알려 줍니다.

문장 자체는 `better-writing`이, 시맨틱 제목 구조는 `better-accessibility`가, 공간적 RTL 레이아웃은 `better-layout`이 맡습니다. 대비 측정은 `better-colors`로 하고, 기준을 통과했는지는 `better-accessibility`가 정합니다.

## 선호가 아니라 측정

여기 어떤 값은 정확합니다. 단위 없는 line-height, `18px` 미만에서 `400` 이상의 굵기, 60–75자 줄 길이, iOS 입력의 `16px`, 변하는 값의 `tabular-nums`는 빠뜨리면 지적 사항입니다.

자간, 폰트 짝짓기, 스케일 비율은 경험칙입니다. 프로젝트 자체 스케일을 깨는 경우에만 보고합니다. 타입 변경을 요청받지 않았다면 유료든 무료든 새 서체를 제안하지 않습니다.

## 폰트·크기·굵기를 적게

서체는 보통 세 종을 넘기지 않습니다. 마케팅 페이지는 앱보다 더 쓸 수 있습니다. 위계는 굵기와 크기가 나르므로 굵기나 크기를 하나 더할 때마다 위계가 옅어집니다. 짝짓기는 대비로 합니다. 산세리프 본문 위의 세리프 제목은 의도적으로 읽히고, 거의 똑같은 산세리프 두 개는 실수처럼 읽힙니다.

`18px` 미만에서는 굵기 `400` 이상을 씁니다. `100`–`300`은 `28px` 이상에 속하고, 그 크기에서도 배경과의 대비를 확인합니다. `Display`와 `Text` 컷, 포맷, 폴백 스택은 [choosing-fonts.md](choosing-fonts.md)에 있습니다.

## 디자인이 쓰는 얼굴을 불러온다

브라우저는 패밀리가 제공하지 않는 굵기나 스타일을 합성해 글자 모양을 왜곡합니다. 디자인이 쓰는 얼굴을 모두 불러옵니다. 합성 비활성화는 폴백 스택을 확인한 뒤, 원치 않는 모드만 끕니다. [합성 롱핸드](variable-fonts-and-opentype.md#disable-synthesis-narrowly)에 방법이 있습니다.

## 태그보다 속성

CSS 속성이 있으면 그것을 씁니다. `font-variation-settings: "wght" 650`이 아니라 `font-weight: 650`, `font-feature-settings: "tnum" 1`이 아니라 `font-variant-numeric: tabular-nums`입니다. 속성은 가변 폰트가 아닌 폴백이 렌더링될 때도 계속 동작합니다.

`font-optical-sizing`은 기본값 `auto`로 둡니다. `"opsz"`를 하드코딩하는 것은 디자인이 의도적으로 광학 크기를 폰트 크기와 분리할 때만입니다. 원시 태그는 `"GRAD" 80` 같은 커스텀 축과 `"ss01" 1`처럼 속성이 없는 기능에만 남깁니다. 축, 기능, 가변과 정적 파일은 [variable-fonts-and-opentype.md](variable-fonts-and-opentype.md)에 있습니다.

## 시맨틱 이름이 붙은 타입 스케일

크기를 작게 정의하고 거기서 벗어나는 일을 최소화합니다. 크기마다 line-height와 굵기를 짝지어, 역할 하나가 결정 세 개가 아니라 하나가 되게 합니다.

혼자 쓰고 사용 규칙이 분명하면 `text-sm` 같은 기본 이름도 괜찮습니다. 팀에서는 다른 사람이 규칙을 지킬 수 있게 용도로 이름을 짓습니다(`text-body-sm`). [역할 기반 출발 스케일](spacing-and-sizing.md#type-scale)은 참고 문서에 있습니다.

## 제목 크기는 단계에 따라 내려간다

제목 단계를 스케일의 내림차순 단계에 대응시켜, 하위 제목이 상위 제목을 압도하지 않게 합니다. 스케일이 바닥나면 깊은 단계가 같은 크기를 공유할 수 있지만, 굵기나 자간으로 구별되어야 합니다. 의도적인 overline이 아니면 제목이 본문보다 작아지지 않습니다. [단계 매핑](spacing-and-sizing.md#heading-hierarchy)을 참고하세요.

## 역할별 line-height

디스플레이 텍스트 `1.1`, 제목 `1.2`–`1.3`, 본문 `1.5`–`1.6`. 단위 없는 값을 써서 line-height가 폰트 크기를 따라가게 합니다. 고정 `24px`는 그렇지 않습니다.

좁은 line-height는 짧은 텍스트용입니다. 세 줄 이상으로 줄바꿈되는 것은 높이가 제한된 행에서도 최소 `1.4`가 필요합니다. [카드 설명 예시](spacing-and-sizing.md#line-height-for-wrapping-text)를 참고하세요.

## 크기별 자간

`24px` 이상 제목에는 `-0.01em`에서 `-0.02em`을 줍니다. `14px` 이하 대문자 라벨에는 `0.05em`을 줍니다. 본문은 `0`으로 둡니다. 트래킹이 크기를 따라가도록 `em`을 씁니다.

커닝은 폰트에 들어 있고 기본으로 켜져 있습니다. `font-kerning: none`은 어떤 경우에도 수정이 아닙니다.

## 줄 길이를 제한한다

긴 글 텍스트는 한 줄 60–75자로 제한합니다. 단위는 무엇이든 되지만, 상한이 있고 실제 줄 길이가 범위에 들어와야 합니다. [단위 선택과 픽셀 환산](wrapping-and-punctuation.md#measure-line-length)을 참고하세요.

## 의도적으로 줄바꿈한다

- `text-wrap: balance`는 제목과 짧은 설명의 줄 길이를 고르게 합니다. 문단에는 절대 쓰지 않으며, Chromium은 6줄을 넘으면 무시합니다.
- `text-wrap: pretty`는 마지막 줄에 혼자 남는 단어를 막습니다. 긴 글을 포함해 어떤 문단에도 안전합니다.
- 긴 단어, 링크, ID가 컨테이너를 넘칠 수 있으면 `overflow-wrap: break-word`를 씁니다.
- 줄바꿈이 깨져 보이는 라벨과 배지에는 `white-space: nowrap`을 씁니다.

인터페이스 텍스트는 `text-align: start`로 둡니다. `justify`는 특수한 편집 레이아웃에만 속합니다.

## 변하는 값에는 표 형식 숫자

타이머, 카운터, 가격, 숫자 표 열에는 `font-variant-numeric: tabular-nums`를 적용해 모든 숫자가 같은 너비를 유지하고 흔들리지 않게 합니다. 산문 속 숫자는 비례폭 그대로 둡니다.

## 돌아올 길을 남기고 말줄임한다

한 줄은 `overflow: hidden`, `text-overflow: ellipsis`, `white-space: nowrap`이고, Tailwind `truncate`가 이 셋을 함께 설정합니다. 여러 줄은 `display: -webkit-box`, `-webkit-box-orient: vertical`, `-webkit-line-clamp: 3`, `overflow: hidden`이고, Tailwind `line-clamp-3`가 이것을 냅니다.

잘린 값에는 전체 텍스트로 돌아갈 길이 필요합니다. 이는 `better-layout`이 맡습니다.

## 원래 대소문자, 활자용 문장부호

텍스트는 원래 대소문자로 저장하고 `text-transform`으로 대소문자를 정합니다. 디자인을 바꿀 때 문구를 다시 쓰지 않게 됩니다.

렌더링되는 텍스트는 키보드 대체 문자가 아니라 활자용 문자를 씁니다. 둥근 따옴표, en dash, 말줄임표 문자, 줄바꿈 없는 공백은 [치환표](wrapping-and-punctuation.md#smart-punctuation)에 있습니다. 코드는 곧은 따옴표를 유지합니다.

## 밑줄은 폰트에서

`text-underline-position: from-font`와 `text-decoration-thickness: from-font`를 설정하거나 `text-underline-offset`과 두께를 손으로 맞춥니다. 점선 `text-decoration-style`은 약어나 정의된 용어처럼 단어에 추가 정보가 있다는 힌트입니다. [밑줄 레시피](details-and-accessibility.md#underlines)를 참고하세요.

진짜 밑줄에서 안정적으로 애니메이션되는 부분은 색뿐입니다. 다른 밑줄 애니메이션은 별도 요소가 필요하고, 그 모션은 `better-motion`이 맡습니다.

## 모바일 입력은 16px

iOS Safari는 입력 텍스트가 `16px`보다 작으면 페이지 전체를 확대합니다. `16px`을 지키는 수정은 두 가지이고 모습이 다르므로, 디자인이 원하는 쪽을 묻거나 리뷰에서 둘 다 제시합니다.

- 모바일에서 입력을 키웁니다(`text-base sm:text-sm`). 작은 화면에서 보이는 모습이 바뀝니다.
- `font-size: 16px`을 유지하고 의도한 크기는 `transform: scale()`로 렌더링합니다. 모든 뷰포트에서 똑같고, 유지할 코드가 더 많습니다.

두 레시피와 placeholder·캐럿 스타일은 [details-and-accessibility.md](details-and-accessibility.md#forms-and-editable-text)에 있습니다.

## 최소 크기

긴 글 본문은 브라우저 기본값인 `16px`에서 시작합니다. 여기서 벗어나려면 이름 붙일 이유가 있어야 합니다. 작게 보이는 서체, 좁은 줄 길이, 밀도 높은 전문 도구가 그 이유입니다.

UI 텍스트는 더 작아도 됩니다. 입력과 메뉴는 `14px`, 캡션은 `13px`에서 시작하고 `12px` 아래로는 거의 내려가지 않습니다. `font-size`는 `rem`으로 설정해 독자의 브라우저 글자 크기 설정이 살아 있게 합니다.

## 폰트 스무딩은 루트에

`-webkit-font-smoothing: antialiased`와 `-moz-osx-font-smoothing: grayscale`을 루트에 한 번만 적용하고 컴포넌트마다 적용하지 않습니다. Tailwind의 `antialiased`가 둘 다 설정합니다.

## 언어와 양방향 동작

브라우저와 보조 기술이 알맞은 따옴표, 하이픈 넣기, 발음을 고르도록 `lang`을 설정합니다. 문서와 방향이 바뀌는 곳마다 `dir`을 설정합니다. 방향이 섞인 값은 `<bdi>`로 감싸고 숫자 순서를 손으로 바꾸지 않습니다. 여러 줄 문단과 숫자의 동작은 [wrapping-and-punctuation.md](wrapping-and-punctuation.md#internationalization)에 있습니다.

## 좁은 컨테이너의 텍스트 박스 다듬기

버튼과 배지에서 폰트가 글자 위아래로 잡아 두는 공간 때문에 텍스트가 아래로 처져 보입니다. `text-box: trim-both cap alphabetic`은 점진적 향상으로 그 공간을 다듬습니다. [가장자리, 키워드, 지원](spacing-and-sizing.md#text-trimming-with-text-box)을 참고하세요.

## 장식 텍스트는 이미지가 아니라 CSS로

드롭 캡, 그라디언트 텍스트, 외곽선, 텍스트 그림자를 CSS로 만들어 텍스트가 선택·검색 가능하게 둡니다. [속성과 지원 현황](details-and-accessibility.md#decorative-text)은 참고 문서에 있습니다.

## 쓸모 있는 텍스트는 선택 가능하게

텍스트는 기본으로 선택 가능하게 둡니다. `::selection`은 선택된 조합이 읽을 수 있는 한 브랜드를 읽기 경험에 담을 수 있습니다. 검색 일치처럼 [다른 범위 꾸미기](details-and-accessibility.md#selection)는 참고 문서에 있습니다.

`user-select: none`은 실수로 선택되는 것이 방해되는 드래그·제스처 표면에만 속합니다. 인터페이스 전체에, 또는 버튼 라벨이 하이라이트된다는 이유로 쓰지 않습니다.

## 끝내기 전에

| 패턴 | 고치기 |
| --- | --- |
| 불러온 `@font-face` 파일에 대응하는 굵기가 없는 `font-weight` 값 | 그 얼굴을 불러오거나 패밀리가 제공하는 굵기 사용 |
| 본문·인터페이스 텍스트에 `font-synthesis: none` | 제거하고, 폴백 스택 확인 후 원치 않는 롱핸드만 설정 |
| `font-variation-settings: "wght"` 또는 `"opsz"` | `font-weight`, `"opsz"`는 없애 `font-optical-sizing: auto`가 적용되게 |
| `font-feature-settings: "tnum"` 또는 `"zero"` | `font-variant-numeric: tabular-nums` 또는 `slashed-zero` |
| `px`이나 `rem` 단위 `line-height` | 단위 없는 값 |
| 설명, 카드 본문 등 세 줄 이상 줄바꿈되는 텍스트에 `leading-none`·`leading-tight` | `1.4` 이상 |
| `px` 단위 `letter-spacing` | 같은 값을 `em`으로 |
| `px` 단위 본문 `font-size` | `rem` |
| `18px` 미만 텍스트에 `100`–`300` 굵기 또는 `font-thin`·`font-light` | `400` 이상 |
| 문단에 `text-wrap: balance` | `text-wrap: pretty` |
| 애플리케이션 UI에 `text-align: justify` | `text-align: start` |
| `display: -webkit-box` 없이 `-webkit-line-clamp` | `display: -webkit-box`와 `-webkit-box-orient: vertical` 추가 |
| `tabular-nums` 없는 타이머·카운터·가격·숫자 열 | `font-variant-numeric: tabular-nums` |
| 렌더링 문자열의 `...`, `--`, 하이픈 범위 | `…`, em dash, en dash |
| `text-decoration-skip-ink: none` | 제거하고 `text-underline-offset` 또는 `from-font` 설정 |
| 모바일 덮어쓰기 없는 `text-sm`·`14px` `<input>` | **모바일 입력은 16px** 수정 중 하나 |
| 컴포넌트 안의 `-webkit-font-smoothing`·`antialiased` | 루트로 옮기기 |
| `<bdi>`·`dir` 없는 이름·숫자·URL 같은 혼합 방향 값 | `<bdi>`로 감싸기 |
| 레이아웃 루트나 텍스트 컨테이너의 `user-select: none`·`select-none` | 제거하고 드래그·제스처 표면에만 남기기 |

## 보고

**검증.** 브라우저가 없으면 제목 단계별로 선언된 크기와 굵기가 각 시맨틱 섹션 안에서 내림차순인지 봅니다. 선언된 line-height, 단위, 줄 길이를 봅니다. 말줄임 규칙은 현실적인 문자열 길이에 견줘 봅니다. 브라우저가 있으면 계산된 값을 비교하고, 실제 콘텐츠로 뷰포트를 바꿔 줄바꿈·마지막 줄에 혼자 남는 단어·말줄임을 잡습니다. 실행하지 못한 체크는 모두 `Not verified`로 보고합니다.

단독 리뷰는 심각도 사다리와 형식을 [reporting.md](reporting.md)에서 가져옵니다.
