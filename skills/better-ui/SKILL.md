---
name: better-ui
description: "Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states. | 한국어: 표면과 아이콘을 모서리 반경·광학 정렬·그림자·아이콘 상태의 정확한 값으로 다듬습니다."
---

# UI 폴리시 (UI polish)

이 스킬은 표면과 아이콘의 시각적 폴리시를 정확한 수치와 함께 갖고 있습니다. 기반 상호작용이 온전할 때 적용하며, 폴리시 지적 사항은 망가진 상호작용보다 위에 오지 않습니다.

## 정확한 값, 선택적 폴리시

아래 수치는 어림잡을 범위가 아니라 정확한 값입니다. `oklch(0 0 0 / 0.1)` 외곽선은 `0.15`와 다르고, `1.5px` 획은 `2px`와 다릅니다. 눈으로 보고 판단하는 광학 보정과 동심 패딩 기준선은 예외입니다. 이 둘은 출발점입니다.

프로젝트의 컴포넌트 라이브러리, 토큰, 밀도를 유지합니다. 그림자 없는 스타일처럼 의도적이고 일관된 프로젝트 관례는 취향이지 지적 사항이 아닙니다. 같은 디테일이 프로젝트 안에서 두 가지 방식으로 되어 있으면 지적 사항입니다.

텍스트 줄바꿈, 폰트 렌더링, 표 형식 숫자, 텍스트 간격은 `better-typography`가 맡습니다. 히트 영역, 키보드 지원, ARIA, 모션 줄이기 요구는 `better-accessibility`가 맡습니다. 그룹화, 섹션 간격, 브레이크포인트, 공간적 RTL은 `better-layout`이 맡고, 방향성 아이콘 미러링만 예외입니다. 컬러 토큰과 대비 측정은 `better-colors`가 맡습니다. 트랜지션, 등장과 퇴장, 아이콘 교체, 그 밖의 모든 애니메이션은 `better-motion`이 맡습니다.

## 바깥 반경 = 안쪽 반경 + 패딩

중첩된 표면이 눈에 보이는 균일한 안쪽 여백을 공유할 때, 바깥 반경은 안쪽 반경에 패딩과 테두리 두께를 더한 값입니다. 패딩이 `24px`를 넘거나 패딩을 의도적으로 비대칭으로 두었다면 층을 별개의 표면으로 취급하고 각자의 반경 토큰을 유지합니다. 레시피는 [surfaces.md](surfaces.md)에 있습니다.

## 기하학이 어색하면 광학으로 맞춘다

기하학적 중앙 정렬이 어색해 보이면 눈으로 보고 조금 옮깁니다. 버튼의 아이콘 쪽 패딩을 `2px` 덜 주고, 재생 삼각형은 꼭짓점 쪽으로 옮기고, 비대칭 글리프는 SVG 자체에서 고칩니다. 레시피는 [surfaces.md](surfaces.md#optical-alignment)에 있습니다.

## 깊이는 그림자, 구조는 테두리

테두리가 오직 깊이감을 만들기 위해 있다면 반투명 `box-shadow` 값을 여러 겹으로 쌓아 대체합니다. 구분선, 구분 기호, 표 셀, 선택 상태에는 테두리를 유지합니다. 폼 입력에도 유지합니다. 경계가 `better-accessibility` 기준의 3:1 비텍스트 대비를 만족해야 하기 때문입니다. 포커스 링도 `better-accessibility`가 맡습니다.

강제 색상(forced-colors) 모드는 모든 `box-shadow`를 지웁니다. 그림자 링 아래에 `border: 1px solid transparent`를 두어 그 모드에서도 경계가 그려지게 합니다. 레시피는 [surfaces.md](surfaces.md#shadow-recipes)에 있습니다.

## 이미지 외곽선은 순수 흑백으로

콘텐츠 이미지에는 `1px` 안으로 들어간 `1px` 외곽선을 줍니다. 라이트 모드에서는 `oklch(0 0 0 / 0.1)`, 다크 모드에서는 `oklch(1 0 0 / 0.1)`을 씁니다. 팔레트의 검정에 가까운 색, 색조가 섞인 뉴트럴, 액센트 색은 절대 쓰지 않습니다. 색조가 이미지 가장자리에 색 번짐처럼 보이기 때문입니다. 로고·일러스트처럼 투명한 이미지는 건너뜁니다. 레시피는 [surfaces.md](surfaces.md#image-outlines)에 있습니다.

## 호버 효과는 호버 가능한 포인터에만

호버 전용 스타일은 `@media (hover: hover)` 뒤에 둡니다. 터치에서는 탭 뒤 `:hover`가 달라붙어 선택된 상태처럼 보입니다. Tailwind 4의 `hover:` 변형은 이미 그 쿼리 아래로 컴파일되고, Tailwind 3의 `hover:`는 그렇지 않습니다. 컨트롤이 누름 상태를 직접 그린다면 `-webkit-tap-highlight-color: transparent`를 설정해 기본 회색 번쩍임이 겹치지 않게 합니다.

## 스크롤은 오버레이 안에 가둔다

스크롤 가능한 다이얼로그, 드로어, 메뉴, 사이드 패널에는 `overscroll-behavior: contain`을 줍니다. 끝을 지나쳐 스크롤해도 뒤쪽 페이지가 스크롤되지 않습니다.

## 아이콘 획은 옆 텍스트 굵기에 맞춘다

아이콘의 렌더링 획은 옆 텍스트 굵기를 따라갑니다. 400에서 `1.5px`, 700에서 `2.5px`입니다. 한 화면에서는 아이콘 라이브러리 하나만 씁니다. 표, 크기, 그리드 규칙은 [icons.md](icons.md)에 있습니다.

## SVG 하나로 상태별 색만 바꾼다

아이콘은 `currentColor`를 쓰고, 호버·선택·비활성 상태는 CSS 색과 투명도로 받습니다. 상태별 자산 파일을 따로 두지 않습니다. 기본 변형은 외곽선(outline)이고, 채움은 활성 상태를 뜻합니다. `dir="rtl"`에서는 의미가 읽기 방향을 따르는 아이콘만 미러링합니다. [icons.md](icons.md#icons-in-rtl)를 참고하세요.

## 끝내기 전에

| 감지 | 고치기 |
| --- | --- |
| 패딩이 있는 부모와 자식이 같은 `rounded-*` 또는 `border-radius` | 바깥 반경에 패딩을 더하기 |
| `box-shadow: 0 0 0 1px` 링 옆에 `border`가 없음 | `border: 1px solid transparent` |
| `img`에 `outline-slate-*`, `outline-zinc-*` 또는 헥스 색 외곽선 | `outline-black/10`과 `dark:outline-white/10` |
| 아이콘 SVG 안의 `fill="#..."` 또는 `stroke="#..."` | `currentColor` |
| `@media (hover: hover)` 밖의 순수 CSS `:hover` 또는 Tailwind 3 `hover:` | 쿼리로 감싸기 |
| 다이얼로그·드로어·메뉴에 `overscroll-behavior` 없이 `overflow: auto` 또는 `overflow-y-auto` | `overscroll-behavior: contain` |

## 보고

**검증.** 브라우저가 없으면 컴포넌트가 정의한 모든 상태(호버, 누름, 선택, 로딩, 빈 상태 등)를 코드에서 읽습니다. 브라우저가 있으면 두 테마에서 각 상태를 직접 거쳐 봅니다. 실행하지 못한 체크는 모두 `Not verified`로 보고합니다.

단독 리뷰는 심각도 사다리와 형식을 [reporting.md](reporting.md)에서 가져옵니다.
