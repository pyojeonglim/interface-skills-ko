## 리뷰 출력 형식 (Review output format)

`better-interface`가 조율하는 리뷰의 형식입니다.

## 범위와 커버리지

정확한 범위, 스택, 스타일 관례, 정찰에서 찾은 프로젝트 관례 문서, 리뷰 경계를 적습니다. 그다음 커버리지를 보여 줍니다.

| 영역 | 확인한 증거 | 결과 |
| --- | --- | --- |
| Accessibility | 파일, 컴포넌트, 상태 또는 체크 | 지적 사항 개수(상한에서 빠진 것 포함) 또는 `Clear` |

`better-interface`의 **영역 스킬을 진실의 원천으로 쓴다** 절에 나열된 영역을 모두 포함합니다. `Clear`는 확인했으나 실행할 지적 사항이 없다는 뜻이고, `Not reviewed`는 이유를 적어야 합니다.

## 지적 사항

표 하나를 심각도 순, 같은 심각도 안에서는 도달 범위 순으로 정렬합니다.

| Severity | Domain | Location | Before | After | Why |
| --- | --- | --- | --- | --- | --- |
| HIGH | Accessibility | `src/Dialog.tsx:42` | `<button><XIcon /></button>` | `aria-label="Close"`를 추가하고 아이콘을 접근성 트리에서 숨기기 | 아이콘만 있는 컨트롤에 접근성 이름이 없음 |

- **Severity**: `better-interface`의 **사용자 영향으로 순위를 매긴다** 절에서 가져옵니다.
- **Domain**: 담당 스킬 이름에서 `better-` 접두사를 뺀 것입니다.
- **Location**: `path/to/file:line`이고, 소스 파일이 없는 결과물이면 정확한 화면과 컴포넌트입니다.
- **Before**, **After**: 현재 구현과 실행 가능한 대체안을 각자 자기 칸에 적습니다.
- **Why**: 어긴 원칙과 사용자 영향을 적습니다.

상한 때문에 빠진 지적 사항이 있으면 표 아래에 몇 개인지 적습니다. 지적 사항이 없으면 표를 생략하고 "No actionable interface findings."라고 적습니다.

## 검증

각 체크나 상호작용, 정확한 명령이나 단계, 관찰한 결과를 나열합니다. 통과한 체크와 **Not verified** 표시를 나눠 적습니다.

## 판정

둘 중 하나로 끝냅니다.

- `Block`: `HIGH` 지적 사항이 하나 이상 남아 있습니다. 고치기 전까지 출시하지 않습니다.
- `Approve`: `HIGH` 지적 사항이 남아 있지 않습니다. `MEDIUM`과 `LOW` 지적 사항은 할 일로 표에 남습니다.

`Approve`는 커버리지 표에서 확인했다고 보여 준 영역만을 덮습니다. 판정 줄에 `Not reviewed` 영역을 모두 적습니다.

## 변경 범위 리뷰

`interface-review`가 리뷰를 넘겨줄 때는 그 스킬의 `## Review output format`을 씁니다. 위 절들에 범위 블록, `Status` 열, 기존부터 있던(pre-existing) 구간이 더해집니다.
