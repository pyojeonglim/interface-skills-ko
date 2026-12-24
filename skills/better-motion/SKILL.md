---
name: better-motion
description: "Decides what should animate and builds it, with exact values for duration, easing, scale and distance and recipes for enters, exits, icon swaps, shared layout animation and drag. | 한국어: 무엇을 움직여야 할지 정하고 구현합니다. 지속시간·이징·스케일·이동 거리의 정확한 값과 등장·퇴장·아이콘 교체·공유 레이아웃 애니메이션·드래그 레시피를 줍니다."
---

# 모션 (Motion)

이 스킬은 요소가 움직여야 하는지 정하고, 움직여야 한다면 값과 레시피를 줍니다. 트랜지션, 스프링, 등장과 퇴장, 아이콘 교체, 공유 레이아웃 애니메이션, 높이 애니메이션, 드래그를 다룹니다.

## 모션은 적게, 값은 정확하게

첫 질문은 애니메이션을 할지 말지이고, 답은 자주 아니오입니다. 요청이 원하거나 여기 원칙이 필요하다고 할 때만 모션을 넣습니다. 애니메이션을 빼는 것도 유효한 수정입니다.

값은 두 종류입니다. 누름 스케일, 아이콘 크로스페이드, 스태거, 스프링 바운스는 정확합니다. `0.96`은 `0.95`가 아닙니다. 지속시간·거리 표와 등장 스케일은 데스크톱 웹의 출발점입니다. 요소 크기와 이동 거리에 맞게 눈으로 조정합니다. 모바일의 전체 화면 전환은 더 길게, 더 멀리 움직입니다.

프로젝트의 모션 라이브러리, 토큰, 곡선을 유지하고, 여기 원칙이 값을 주지 않은 곳에서는 프로젝트의 모션 언어를 따릅니다. 의도적이고 일관된 프로젝트 관례는 취향이지 지적 사항이 아닙니다. 값도 마찬가지라, 모든 버튼을 `0.95`로 누르는 프로젝트는 그대로 둡니다. 같은 디테일이 프로젝트 안에서 두 가지 방식으로 되어 있으면 지적 사항입니다.

모션 줄이기 요구, 일시정지 컨트롤, 드래그의 단일 포인터 대안은 `better-accessibility`가 맡습니다. 표면, 아이콘 굵기와 색, 호버 게이팅은 `better-ui`가 맡습니다. 애니메이션이 오가는 레이아웃은 `better-layout`이 맡습니다.

## 얼마나 자주 보이는지가 움직일지를 정한다

키 입력, 행 호버, 탭 뒤 콘텐츠는 즉시 바뀌거나 `opacity`·`background-color`에 `150ms` 이하의 트랜지션을 씁니다. 탭 표시기만은 탭 사이를 이동해도 됩니다. [transitions.md](transitions.md#high-frequency-motion)를 참고하세요.

하루에도 여러 번 여는 메뉴는 열리는 애니메이션을 건너뛰고 닫힐 때만 애니메이션합니다. 컨텍스트 메뉴와 커맨드 메뉴가 여기에 해당하고, 설정 페이지의 메뉴는 해당하지 않습니다. 표현력 있는 모션은 화면 첫 로딩, 성공 상태, 빈 상태처럼 드문 순간에 아껴 둡니다.

애니메이션되는 모든 상태 변화는 색·아이콘·라벨의 정적 단서도 남깁니다. 모션이 유일한 피드백 채널이 되는 일은 없습니다.

## 상호작용 상태에는 키프레임이 아니라 트랜지션

상호작용 상태 변화는 CSS 트랜지션 또는 모션 라이브러리의 스프링으로 구동합니다. 둘 다 사용자가 도중에 되돌리면 목표를 바꿉니다. 키프레임은 정해진 타임라인을 돌며 되돌릴 수 없으므로 한 번만 실행되는 시퀀스에 남겨 둡니다. [transitions.md](transitions.md)를 참고하세요.

## 지속시간은 크기를 따른다

작은 요소는 빠르게, 큰 요소는 더 오래 움직입니다.

| 요소 | 등장 |
| --- | --- |
| 툴팁과 기타 작은 요소 | `150ms` |
| 드롭다운과 메뉴 | `250ms` |
| 모달, 드로어, 패널 | `350ms`–`450ms` |

퇴장은 등장보다 짧게 돕니다. `250ms`에 열리는 드롭다운은 `150ms`에 닫힙니다.

## 이징은 ease-out, 무게가 있는 것은 스프링

등장, 퇴장, 상태 변화는 `ease-out`을 씁니다. 로딩 표시기와 계속 도는 루프는 `linear`입니다. 시트 열림, 모양 변형, 드래그가 멈출 때, 슬라이더 썸은 물리 객체를 흉내 내므로 스프링을 씁니다.

색이나 투명도 변화에는 스프링을 쓰지 않습니다. 차이를 눈으로 볼 수 없기 때문입니다. CSS에는 실용적인 스프링이 없습니다. 모션 라이브러리가 없으면 같은 지속시간의 `cubic-bezier(0.2, 0, 0, 1)`로 대신합니다.

## 스프링은 지속시간으로, 바운스는 없이

스프링은 `{ type: "spring", duration: 0.3, bounce: 0 }`으로 쓰고, bounce는 항상 `0`입니다. 작은 교체는 `0.3`, 탭 표시기는 `0.4`, 드로어는 `0.45`를 씁니다.

한 표면이 스프링을 공유하면 `MotionConfig`에 한 번만 설정하고 자식에서 `transition`을 뺍니다. [transitions.md](transitions.md#one-transition-for-the-surface)를 참고하세요.

## 스케일은 요소가 클수록 작게

툴팁이나 드롭다운은 `0.96`이나 `0.97`에서 등장합니다. 모달이나 패널은 `0.98`이나 `0.99`에서 등장합니다. 큰 표면이 `0.95`에서 커지면 화면이 너무 많이 바뀝니다. 모달이나 패널은 `0.99`로 퇴장하며, 등장보다 작은 변화입니다.

## 스케일은 트리거에서 시작

`transform-origin`을 팝업을 연 요소 쪽으로 설정하고, 기본값인 가운데는 쓰지 않습니다. Base UI와 Radix는 그 방향을 CSS 변수로 제공합니다. 모서리의 배지나 표시기는 그 모서리에서 커집니다. 화면 가운데 다이얼로그는 가운데를 유지합니다. [enter-exit.md](enter-exit.md#origin-from-the-trigger)를 참고하세요.

## 움직임은 어디서 왔는지 보여 준다

방향만 보여 줄 만큼만 이동합니다.

| 움직임 | 거리 |
| --- | --- |
| 텍스트 교체 | `4px` |
| 페이지 전환 | `8px` |
| 드롭다운, 툴팁, 대부분의 요소 | `8px`–`32px` |
| 시트와 사이드 패널 | 자기 너비·높이의 최대 `70%` |

드롭다운은 트리거 반대쪽으로, 패널은 열린 쪽에서 등장하고, 탭 표시기는 두 탭 사이를 이동합니다.

## 누르면 0.96으로 줄어든다

눌린 버튼은 `150ms`에 `ease-out`으로 `0.96`까지 줄어들고, 비활성 버튼은 절대 줄지 않습니다. 모션이 방해가 되는 곳에서는 컴포넌트의 기존 변형 API나 `static` prop으로 버튼이 모션을 뺄 수 있게 합니다. [CSS, Tailwind, Motion 레시피](transitions.md#scale-on-press)를 참고하세요.

## 드문 등장만 100ms 간격으로 스태거

순서가 위계를 전달하는 무대형 등장에서는 콘텐츠를 제목·설명·동작 같은 시맨틱 덩어리로 나눕니다. `100ms` 간격으로 스태거하고, 각각 투명도와 `4px` 블러, `12px` `translateY`로 `300ms` `ease-out`에 등장합니다. 일상적인 상호작용은 절대 스태거하지 않습니다. [enter-exit.md](enter-exit.md)를 참고하세요.

## 퇴장은 등장보다 짧고 작다

투명도와 `4px` 블러, 고정 `-12px` `translateY`로 `150ms` `ease-out`에 퇴장합니다. 컨테이너 전체 높이를 퇴장에 쓰지 않습니다. 드로어가 닫히는 것처럼 목적지가 의미를 나를 때만 끝까지 밀어냅니다. 모션이 정보를 더하지 않는 곳은 즉시 지웁니다. [enter-exit.md](enter-exit.md#exit-animations)를 참고하세요.

## 첫 렌더링에서는 상태 애니메이션을 건너뛴다

상태 교체를 감싸는 `AnimatePresence`에는 `initial={false}`를 설정해 기본 상태가 마운트될 때 애니메이션하지 않게 합니다. 스태거 히어로처럼 의도적인 등장을 감쌀 때는 절대 설정하지 않습니다. [transitions.md](transitions.md#skip-animation-on-page-load)를 참고하세요.

## 맥락 아이콘 크로스페이드는 정확한 값으로

재생→일시정지, 복사→복사됨처럼 드문 상태 변화로 아이콘이 바뀔 때 크로스페이드합니다. 선택 시 나타나는 툴바의 아이콘, 로딩·성공 표시기도 같습니다. 스케일은 `0.25`에서 `1`, 투명도는 `0`에서 `1`, 블러는 `4px`에서 `0px`으로 갑니다. 모션 라이브러리가 있으면 `0.3` 스프링을 씁니다. 없으면 두 아이콘을 DOM에 둔 채 `300ms` `cubic-bezier(0.2, 0, 0, 1)`로 크로스페이드합니다.

탭 아이콘 교체와 호버 시 행이 드러내는 동작은 **얼마나 자주 보이는지가 움직일지를 정한다** 절에 속합니다. 두 레시피 모두 [icon-transitions.md](icon-transitions.md)에 있습니다.

## 공유 요소마다 하나의 layoutId

Motion은 `layoutId`를 공유하는 두 요소 사이를 애니메이션합니다. 서로 다른 위치, 다른 크기로 렌더링되어도 그렇습니다. 쌍마다 자기 id를 줍니다. 목록 행이나 두 탭 그룹처럼 무관한 요소가 하나를 공유하면 서로를 향해 애니메이션합니다.

둘이 동시에 마운트될 수 있습니다. 카드가 다이얼로그 뒤에 남는 것처럼 원점이 화면에 남아 있으면 Motion이 둘을 크로스페이드합니다. 새 요소를 `AnimatePresence`로 감싸 닫을 때 원점으로 돌아가게 합니다.

`layoutId`가 있는 요소에서는 `initial`과 `exit`을 뺍니다. 이동 중에 실행되기 때문입니다. `borderRadius`처럼 두 상태에서 다른 값을 `animate`로 넘기고 클래스로 넘기지 않습니다. [layout-animation.md](layout-animation.md)를 참고하세요.

## AnimatePresence mode는 자식 위치로 고른다

| Mode | 쓰는 곳 |
| --- | --- |
| `sync`, 기본값 | 자식들이 다른 자리를 차지하고 동시에 애니메이션할 수 있음 |
| `wait` | 새 자식이 이전 자식이 떠난 뒤에만 들어올 수 있음 |
| `popLayout` | 자식들이 같은 자리에서 크로스페이드 |

다른 자식으로 교체되는 자식에는 상태에 따라 바뀌는 `key`를 줍니다. key 변화가 퇴장과 등장을 실행하기 때문입니다. 마운트·언마운트만 하는 단일 자식은 필요 없습니다. [layout-animation.md](layout-animation.md#presence-modes)를 참고하세요.

## 높이를 애니메이션하려면 콘텐츠를 측정한다

콘텐츠가 바뀌는 컨테이너는 양쪽 모두 `height: auto`로 두어 새 크기에 맞춰집니다. 안쪽 래퍼를 `ResizeObserver`로 측정하고 바깥 요소를 그 숫자로 애니메이션합니다.

측정용 `ref`는 높이가 애니메이션되는 요소가 아니라 안쪽 래퍼에 둡니다. 콘텐츠가 마운트되기 전에는 측정값이 `0`이므로 첫 상태에 고정 높이를 줍니다. 결과 목록처럼 키 입력마다 콘텐츠가 바뀌는 곳은 애니메이션을 건너뜁니다. [layout-animation.md](layout-animation.md#animated-height)를 참고하세요.

## 드래그는 정한 곳에서 끝난다

열고 닫히며 스냅되는 행은 `dragMomentum={false}`로 두어 속도가 끌고 가는 곳이 아니라 스냅 지점에 멈추게 합니다. `dragConstraints`는 가장 바깥 스냅 지점으로, `dragElastic`은 `0.05`로 둡니다. 놓으면 가장 가까운 스냅 지점으로 스프링 애니메이션합니다. 확정 기준은 그 지점까지 거리의 절반입니다. [drag.md](drag.md)를 참고하세요.

직접 연결한 포인터 이벤트보다 Motion의 제스처 prop을 선호합니다. `whileTap`은 Enter 키에도 반응하고, `whileHover`는 터치를 무시합니다. 표는 [drag.md](drag.md#gesture-props)에 있습니다.

## 모션 줄이기 설정 뒤로 모션을 가둔다

`better-accessibility`가 요구하는 것을 가둡니다. 참고 문서의 레시피가 전체 모션 형태만 보여 주면 쓸 때 이 가드를 붙입니다. 프로젝트 스타일시트의 전역 reduced-motion 리셋은 CSS 트랜지션과 애니메이션의 가드로 칩니다. Motion 컴포넌트에는 닿지 않으므로 `MotionConfig`나 `useReducedMotion()`이 필요합니다. 모션 줄이기 상태에서는 가로막은 모션을 없애는 대신 투명도 크로스페이드로 바꿉니다. CSS, Tailwind, Motion 레시피는 [transitions.md](transitions.md#reduced-motion-fallback)에 있습니다.

## 테마 전환 중에는 트랜지션을 끈다

테마 교체 동안 모든 트랜지션을 끄고, 스타일 플러시를 강제하고, 다음 프레임 후에 트랜지션을 되돌립니다. 그러지 않으면 모든 색 트랜지션이 한꺼번에 터져 전환이 번집니다. [레시피](transitions.md#suppress-transitions-on-theme-switch)를 참고하세요.

## 바뀌는 것만 트랜지션한다

`transition-property: scale, opacity`처럼 정확한 속성 이름을 적고 `all`은 쓰지 않습니다. 레이아웃을 건너뛰는 `transform`, `opacity`, `filter`, `clip-path`를 애니메이션합니다. 측정한 높이가 애니메이션할 가치가 있는 유일한 레이아웃 속성입니다. [performance.md](performance.md)를 참고하세요.

## will-change는 본 문제를 고친다

첫 프레임이 끊기는 것을 보거나 애니메이션이 시작·정착할 때 요소가 `1px`–`2px` 튀는 것을 본 뒤에만 `will-change`를 추가합니다. `scale`에는 `scale`, `transform`에는 `transform`처럼 애니메이션하는 속성을 적습니다. transform 속성, `opacity`, `filter`로 제한하고 `all`은 절대 쓰지 않습니다. [performance.md](performance.md#use-will-change-sparingly)를 참고하세요.

## 쓰는 Motion 기능만 불러온다

프로젝트가 앱을 `LazyMotion`으로 감쌌다면 `motion/react-m`의 `m` 컴포넌트를 쓰고 어떤 기능 세트를 불러오는지 확인합니다. 공유 레이아웃 애니메이션과 드래그는 `domMax`가 필요하고 `domAnimation` 아래에서는 동작하지 않습니다. 기능 세트는 [performance.md](performance.md#lazy-motion)에 있습니다.

## 다 됐다 하기 전에 느리게 돌려 본다

속도는 결함을 가립니다. 만들거나 바꾼 모든 애니메이션을 10분의 1 속도로 다시 재생하며 단계별로 거쳐 보고, 드러나는 것을 고친 뒤 원래 속도로 다시 확인합니다. 찾아야 할 결함과 애니메이션 종류별로 느리게 돌리는 방법은 [slow-motion.md](slow-motion.md)에 있습니다.

## 끝내기 전에

| 감지 | 고치기 |
| --- | --- |
| `transition-all` 또는 `transition: all` | 바뀌는 속성 이름 적기 |
| `:hover`, `.open` 등 토글 클래스에 `animation:` | 같은 속성의 트랜지션 |
| 단일 누름 값이 정해지지 않은 프로젝트에서 `active:scale-95`, `scale-90`, `0.96` 이하의 `whileTap` | `0.96` |
| `:disabled` 제외 없는 `:active` 스케일 | `:not(:disabled):active`, 또는 링크가 아닌 요소에 `enabled:active:` |
| `0`이 아닌 `bounce:` | `bounce: 0` |
| 색·투명도만 바꾸는 트랜지션의 스프링 | 지속시간이 있는 `ease-out` |
| `0.95` 이하의 `scale`에서 등장하는 모달·패널 | `0.98` 쪽으로 올리기 |
| `transform-origin`이 없거나 `origin-center`인, 트리거에 고정된 팝업 | 라이브러리의 origin 변수 |
| 등장과 지속시간·거리가 같은 퇴장 | `150ms`와 고정 `12px` |
| `animation`으로만 드러나는 기본 규칙의 `opacity: 0` | 숨김 상태를 `from` 키프레임에, `animation-fill-mode: both` |
| `prefers-reduced-motion`, `motion-safe:`, `MotionConfig`, 전역 가드 없이 `translate`, `filter`, `motion.*`, `m.*`, 누름 외의 `scale` | 가드하고 모션 줄이기에서 투명도 크로스페이드 |
| 스타일시트 리셋만 가드로 둔 `motion.*`·`m.*` 요소 | `MotionConfig reducedMotion="user"` |
| `MotionConfig reducedMotion`만 가드로 둔 Motion `filter` 애니메이션 | `useReducedMotion()`으로 분기 |
| `disableTransitionOnChange`나 덮어쓰기 없는 색 트랜지션 + 테마 토글 | 테마 전환 억제 레시피 |
| `will-change: all`, 또는 애니메이션하지 않는 요소의 `will-change` | 애니메이션 속성 이름 적기 또는 삭제 |
| 목록 행·두 탭 그룹처럼 무관한 요소가 공유하는 `layoutId` 하나 | 항목 key로 쌍마다 id 만들기 |
| `layoutId` 요소의 `initial`·`exit` prop | 제거하고, 원점이 남는 곳에만 `AnimatePresence` 유지 |
| `key` 없이 다른 자식으로 교체되는 `AnimatePresence` 자식 | 상태로 key 지정 |
| 자식이 교체되는 컨테이너에 `height: "auto"` 애니메이션 | 측정한 높이 |
| 높이가 애니메이션되는 요소에 측정 `ref` | 안쪽 래퍼 |
| `dragMomentum`을 켠 채 스냅 드래그 | `dragMomentum={false}` |
| `LazyMotion features={domAnimation}` 아래 `layoutId`·`drag` | `domMax` |

## 보고

**검증.** 브라우저가 없으면 애니메이션되는 모든 상태를 코드에서 속성·지속시간·이징·원점까지 읽습니다. 브라우저가 있으면 각 상태를 거치고 도중에 되돌리고, [slow-motion.md](slow-motion.md)가 설명하는 대로 느리게 다시 재생합니다. 실행하지 못한 체크는 모두 `Not verified`로 보고합니다.

단독 리뷰는 심각도 사다리와 형식을 [reporting.md](reporting.md)에서 가져옵니다.
