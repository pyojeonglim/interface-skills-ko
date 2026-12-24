---
name: better-layout
description: "Sets grouping, alignment, reading order, responsive structure and room for translated text, so a layout holds up when it is resized, translated or mirrored. | 한국어: 그룹화·정렬·읽기 순서·반응형 구조·번역문이 길어질 여백을 정해, 크기·언어·방향이 바뀌어도 레이아웃이 버티게 합니다."
---

# 레이아웃 (Layout)

이 스킬은 그룹화, 정렬, 간격, 반응형 구조를 정합니다. 그다음 그 구조를 크기 변경, 번역, RTL 미러링으로 스트레스 테스트합니다.

히트 영역과 포커스 동작은 `better-accessibility`가 맡습니다. 반경과 그림자는 `better-ui`, 애니메이션은 `better-motion`이 맡습니다. 한 줄 길이, 텍스트 간격, 말줄임 방식은 `better-typography`가 맡습니다. 문장 자체는 `better-writing`이 맡습니다.

## 차이가 아니라 실패를 보여 준다

모든 수정은 프로젝트의 스타일 시스템으로 씁니다. 아래 숫자는 프로젝트에 간격 단계나 밀도 시스템이 없을 때만 적용합니다. 그 밖에는 프로젝트 토큰을 씁니다. 지적 사항에는 보여 줄 수 있는 실패가 있어야 합니다. 잘림, 겹침, 깨진 미러링, 잘못 읽히는 그룹이 그 예입니다. 아래 출발점과 값이 다르다는 것만으로는 지적 사항이 아닙니다.

## 선이 아니라 여백으로 묶는다

공간이 먼저 묶고, 배경 모양이 그다음이고, 구분선이 마지막이며, 공간만으로 구조를 나를 수 없을 때만 씁니다. 그룹 사이 간격은 그룹 안 간격의 최소 2배입니다. 그룹 안이 `8px`라면 그룹 사이는 `16px` 이상입니다. 레시피는 [grouping-and-alignment.md](grouping-and-alignment.md#group-with-space-not-lines)에 있습니다.

## 컨트롤은 콘텐츠와 구별되게

모든 상호작용 요소에 배경 모양, 테두리, 밑줄, 또는 툴바처럼 일관된 배치 영역을 줍니다. 옆의 정적 텍스트처럼 꾸민 컨트롤은 컨트롤로 읽히지 않습니다. [grouping-and-alignment.md](grouping-and-alignment.md#keep-controls-distinct-from-content)를 참고하세요.

## 공유 모서리에 맞춘다

정렬 모서리를 몇 개만 정하고 모든 것을 거기에 둡니다. 중첩 단계마다 프로젝트 간격 단계 하나를 씁니다. `16px`가 쓸 만한 기본값입니다. [grouping-and-alignment.md](grouping-and-alignment.md#align-to-shared-edges)를 참고하세요.

## 미러링되는 것에는 논리 속성

방향에 따라 달라지는 레이아웃은 앞/뒤(leading/trailing)로 씁니다. `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`가 그렇습니다. 물리적 left와 right는 안전 영역 인셋처럼 물리적 기하학에만 남겨 둡니다. 대응표와 RTL 진행 규칙은 [grouping-and-alignment.md](grouping-and-alignment.md#logical-properties-for-anything-that-mirrors)에 있습니다.

## 중요도 순으로 놓는다

가장 중요한 콘텐츠가 위와 앞쪽 모서리 근처에 옵니다. 한 행 안에서는 식별 정보가 앞서고 메타데이터와 동작이 뒤따릅니다. 시각적 순서는 DOM 순서와 같아야 하므로 `order`, `row-reverse`, 그리드 배치로 소스 순서에서 콘텐츠를 옮기지 않습니다. [grouping-and-alignment.md](grouping-and-alignment.md#order-by-importance)를 참고하세요.

## 한 화면의 주요 동작은 하나

화면마다 주요 동작을 하나 줍니다. 보조 동작이 3개를 넘으면 메뉴 뒤로 넣습니다. 모든 것을 최상위에 보여 주는 긴 화면보다 더 깊은 곳으로 연결하는 짧은 화면을 선호합니다. 색으로 주요 동작을 표시하는 방법은 `better-colors`가 맡습니다.

## 숨은 콘텐츠를 암시한다

화면 밖이나 접힌 콘텐츠에는 모두 보이는 단서가 필요합니다. 프로젝트의 기존 단서를 쓰거나, 다음 항목이 스크롤 가장자리 너머로 `16–32px` 보이게 하거나, 펼침 컨트롤을 보여 줍니다.

사용자가 필요로 하는 잘린 값에는 전체 텍스트로 갈 방법이 있어야 합니다. 펼치기 컨트롤, 상세 화면, 키보드로도 닿는 툴팁이 그 방법입니다. 말줄임 방식은 `better-typography`가 맡습니다. 레시피는 [spacing-and-adaptivity.md](spacing-and-adaptivity.md#hint-at-hidden-content)에 있습니다.

## 테두리 없는 컨트롤은 간격을 더 둔다

밀도 시스템이 없으면 인접한 테두리·채움 컨트롤 사이를 `12px`로 시작합니다. 테두리 없는 텍스트·아이콘 컨트롤은 각 버튼의 패딩을 포함해 보이는 글리프 사이를 `24px`로 둡니다. 히트 영역이 겹치지 않고 컨트롤이 구별되는 한 조밀한 레이아웃은 더 좁게 써도 됩니다. [spacing-and-adaptivity.md](spacing-and-adaptivity.md#borderless-controls-need-more-clearance)를 참고하세요.

## 버튼은 가장자리에서 들인다

콘텐츠 레이아웃에서는 전체 너비 버튼을 레이아웃 여백 안에 둡니다. 모바일에서는 인라인으로 `16px` 근처에서 시작합니다. 화면 끝까지 닿는 동작은 플랫폼 기본 크롬을 따르고, 안전 영역을 고려하며, 시스템 UI와 구별될 때만 씁니다. [spacing-and-adaptivity.md](spacing-and-adaptivity.md#inset-buttons-from-the-edges)를 참고하세요.

## 콘텐츠는 끝까지 흐르고 컨트롤은 떠 있다

배경과 미디어는 뷰포트 가장자리까지 뻗습니다. 컨트롤과 텍스트는 레이아웃 여백과 안전 영역 안에 머뭅니다. `env(safe-area-inset-*)`는 뷰포트 메타에 `viewport-fit=cover`가 있을 때만 0이 아닙니다.

콘텐츠는 sticky 크롬 아래로 스크롤됩니다. `scroll-padding-block-start`를 sticky 헤더 높이로 설정해 앵커 대상과 포커스 요소가 헤더 밑에 숨지 않게 합니다. [spacing-and-adaptivity.md](spacing-and-adaptivity.md#content-bleeds-controls-float)를 참고하세요.

## 깨질 때까지 구조를 유지한다

브레이크포인트는 기기 프리셋이 아니라 콘텐츠에서 나옵니다. 더 이상 들어맞지 않을 때까지 펼친 레이아웃을 유지하다가 접습니다. 컴포넌트 단위 적응에는 컨테이너 쿼리를 선호하고, 지원하는 가장 작은 크기와 가장 큰 크기를 먼저 시험합니다. [spacing-and-adaptivity.md](spacing-and-adaptivity.md#hold-structure-until-it-breaks)를 참고하세요.

## 어느 자식이 줄어드는지 말해 준다

플렉스 아이템은 기본적으로 줄어들지만, 콘텐츠의 최소 너비 아래로는 줄지 않습니다. 고정 크기 아이템과 텍스트가 짝을 이루는 행은 두 기본값을 모두 덮어써야 합니다.

아이콘, 아바타, 체크박스, 아이콘 버튼에는 `flex-shrink: 0`을 줍니다. 그러지 않으면 좁은 행에서 원이 캡슐처럼 찌그러집니다. 래퍼가 있으면 래퍼인 플렉스 아이템에 줍니다.

텍스트가 든 자식에는 `min-width: 0`을, `1fr` 그리드 트랙에는 `minmax(0, 1fr)`을 줍니다. 없으면 긴 단어·URL·ID·넓은 표가 레이아웃을 뷰포트 밖으로 밀어냅니다. 플렉스 자식은 `min-width: 0`이 있어야 말줄임과 `overflow-wrap: break-word`가 동작합니다. [spacing-and-adaptivity.md](spacing-and-adaptivity.md#say-which-children-shrink)를 참고하세요.

## 늘어남과 잘림을 대비한다

번역된 문자열은 길어지고, 짧은 문자열은 비례해서 더 많이 길어집니다. 그래서 한 단어짜리 버튼 라벨이 화면에서 가장 위험한 요소입니다. 텍스트 컨테이너는 `max-width`와 `min-height`로 크기를 잡고 고정 너비·높이는 쓰지 않으며, 행이 줄바꿈되게 합니다. 유사 로컬라이제이션과 독일어처럼 긴 문자열 로케일로 시험합니다.

리사이즈·확대·스크롤에 잘릴 수 있는 곳에 핵심 동작을 두지 않습니다. 일반 흐름이나 안정된 크롬 안에 둡니다. [spacing-and-adaptivity.md](spacing-and-adaptivity.md#plan-for-growth-and-clipping)를 참고하세요.

## 끝내기 전에

| 감지 패턴 | 고치기 |
| --- | --- |
| 긴 텍스트나 넓은 표를 가진 트랙에 `grid-template-columns: … 1fr` | `minmax(0, 1fr)` |
| `min-width: 0` 없이 플렉스 자식에 `text-overflow: ellipsis`, `truncate`, `overflow-wrap` | 플렉스 자식에 `min-width: 0` |
| `flex-shrink: 0` 없이 플렉스 자식에 `border-radius: 50%`, `rounded-full`, `<svg>` | 플렉스 아이템에 `flex-shrink: 0` |
| `width: 100vw` | `width: 100%`. `100vw`는 스크롤바를 포함해 데스크톱에서 가로 스크롤을 만든다 |
| 전체 높이 모바일 창에 `height: 100vh` | `100dvh`는 툴바를 따라간다. 화면 키보드는 시각 뷰포트만 줄이므로 아래쪽 동작은 안정된 크롬 안에 둔다 |
| 텍스트가 든 박스에 고정 길이 `height:` | `min-height`, 또는 `overflow-y: auto`와 `max-height` |
| 재사용 컴포넌트 안의 `@media (max-width: …)` | 컴포넌트 부모에 `@container` |
| 너비 없는 플렉스 아이템·인라인 블록·절대 위치 요소에 `container-type: inline-size` | 확정 너비 주기. 사이즈 컨테인먼트는 shrink-to-fit 박스를 0으로 접는다 |
| 뷰포트 메타에 `viewport-fit=cover` 없이 `env(safe-area-inset-*)` | 추가하기. 없으면 인셋이 `0`으로 계산된다 |
| `inset-inline-*` 또는 `*-inline-*`을 `safe-area-inset-left`·`-right`와 함께 씀 | 해당 인셋과 물리적 `left`·`right`를 쓰고 `[dir="rtl"]` 덮어쓰기 추가 |
| 미러링 UI의 `float: left` | `float: inline-start` |
| 미러링 UI의 `translateX` 또는 `background-position: left` | `[dir="rtl"]` 덮어쓰기. 둘 다 논리형이 없다 |
| 스크롤러에 `scroll-padding-block-start` 없이 `position: sticky` 또는 `fixed` 헤더 | 헤더 높이로 설정 |

## 보고

**검증.** 브라우저가 없으면 물리 속성 대신 논리 속성이 쓰였는지, 컨테이너·미디어 쿼리가 지원 뷰포트 목록에 맞는지, DOM 순서가 시각 순서와 같은지 봅니다. 브라우저가 있으면 지원하는 모든 너비, 320px, 200% 확대, RTL 미러링을 확인합니다. 실행하지 못한 체크는 모두 `Not verified`로 보고합니다.

단독 리뷰는 심각도 사다리와 형식을 [reporting.md](reporting.md)에서 가져옵니다.
