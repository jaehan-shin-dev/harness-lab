---
name: workflow-define
description: workflow-grill로 사용자를 인터뷰해 목표를 Objective, Deliverable, Requirements, Constraints, Out of scope로 구체화하고 항목별 평가 기준(Evaluation)까지 goal.md에 작성한다. Define 단계에 사용한다.
user-invocable: false
---

# Define

`workflow-grill` 스킬을 로드해, 사용자가 제공한 목표·현재 상황·조건에서 출발해 인터뷰하고,
결과를 goal.md에 나열식·계층적으로 기록한다.
`.goal/<goal>/analysis.md`가 있으면 먼저 읽고, 그 남은 불확실성을 첫 질문 후보로 쓴다.
`eli10` 스킬을 로드해, 질문마다 그 방식으로 배경과 용어를 먼저 설명한다.
질문마다 결정에 필요한 원문, 다른 사례, 후보별 장단점을 함께 보인다. 자료를 찾는 중인 질문은 이번 Round에서 빼고, 자료를 찾은 뒤 다음 Round에 묻는다.
구현이 커지는 질문에는 가장 단순한 안과, 고른 안이 늘리는 양을 함께 보인다. 돌려 봐야 답이 나오면 `workflow-prototype`을 제안한다.

- Objective: 궁극적으로 달성하려는 상태. 첫 Round의 첫 질문은 `in-your-own-words` 스킬로 묻고, 가장 작은 변경도 함께 말한다
- Deliverable: 완성됐을 때 산출물이 어떤 모습인지. 읽는 사람이 이상한 점을 알아볼 수 있는 해상도로
- Requirements: 목표 달성을 위해 만족해야 하는 조건
  - 꼭 필요하다고 정한 것만 둔다. 나머지는 Out of scope에 "나중에"로 적는다
  - 코드를 만들거나 고치는 목표면 핵심 입력의 이상 입력 정책(거부·보정 등)을 묻는다
- Constraints: 목표 달성 과정에서 지켜야 하는 제약
- Out of scope: 이번 목표에서 하지 않기로 한 것
- Evaluation: Requirements와 Constraints 항목마다 Criteria(성공 조건), Method(확인 방법), Evidence(판단 증거).
  - 평가가 불필요한 항목은 그 이유.
  - 코드를 만들거나 고치는 목표면 Evaluation까지 정한 뒤 `workflow-design` 스킬로 설계와 seam을 사용자와 함께 정한다

tree는 Plan이 사용자에게 다시 묻지 않고 ticket을 만들 수 있을 때까지 내려간다. 위 여섯 항목의 미결정이 질문 대상이며,
Requirements와 Constraints가 모두 정해지면 "어떻게 확인하나"를 표 초안 하나로 묶어 묻는다.
Round마다 goal.md를 갱신하고, 합의·미결정·가정을 구분해 적는다.

실제 검증은 Verify에서 진행한다.
frontier가 비고, Requirements와 Constraints 항목마다 Evaluation 항목이나 "평가 불필요"와 그 이유가 적히면 끝.
