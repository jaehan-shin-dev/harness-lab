---
name: workflow
description: 모든 작업의 입구. 요청을 읽고 길을 하나 골라, 기존 workflow-* 스킬을 순서대로 써서 끝까지 진행한다.
argument-hint: "<하고 싶은 일>"
disable-model-invocation: true
---

# Workflow

다른 스킬은 이 파일 기준 `../<이름>/SKILL.md`에 있다. 단계를 시작할 때 그 파일을 읽고 따른다. 대화가 요약된 뒤에는 그 파일과 goal.md, design.md, ticket, `git log`를 다시 읽고 멈추지 않고 이어 한다. 요약과 다르면 파일을 따른다.

## 시작

1. 첫 도구를 쓰기 전에 세 줄을 먼저 쓴다. 답을 기다리지 않고 진행하고, 사용자가 고치면 따른다.
   - 목표: 내 말로 다시 말한 목표와 가장 작은 변경
   - 길: 고른 길과 이유. 읽어 보고 길이 바뀌면 그때 다시 말한다
   - 나서는 곳: 사용자가 답하거나 정할 곳
2. 이어 하는 일이면 먼저 `workflow-worktree`의 `status`를 보고, 그 goal의 worktree가 있으면 그리로 옮긴다. 그다음 `.goal/<goal>/`의 goal.md, design.md, ticket과 handoff.md(있으면)를 읽고, 끝난 일은 다시 하지 않고 남은 일의 길로 간다. goal.md에 go를 받았다고 적혀 있으면 출발 확인을 다시 받지 않는다.
3. 고치는 일은 출발 확인을 보이고 **go를 받은 뒤에** 시작한다. 출발 확인 전의 답("ok", "추천대로")은 go가 아니다. 처음부터 정할 것이 없고 파일 한두 개면 go 없이 고친다.

subagent를 띄울 때 지시의 첫 줄은 `Read <이 폴더의 절대 경로>/worker.md before anything else.`로 한다.

## 길

위에서부터 읽고 처음 맞는 길로 간다. 맞는 길이 없으면 묻는다. 요청에 일이 여러 개면 나눠서 순서를 말한다.

| 길 | 이럴 때 | 단계 | 끝났다는 증거 |
|---|---|---|---|
| 알아보기 | 바꾸는 것이 없다. 알고 싶거나 비교하고 싶다. 설명하는 HTML을 만드는 것도 여기다 | `workflow-analysis` | 출처가 있는 답 |
| 시안 | 보거나 돌려 봐야 고를 수 있다 | `workflow-prototype` | 사용자가 골랐다 |
| 버그 | 되어야 할 것이 안 된다 | `paths/bug-fix.md` → 깨 보기 | 처음의 재현이 이제 통과하고, 마지막 깨 보기의 결과가 있다 |
| 작은 수정 | 정할 것이 없고 파일 한두 개다. 사용자가 넣을 문장을 그대로 준 skill·글 수정도 여기다 | 고치기 → 돌려 보기 | 바뀐 곳을 돌려 본 결과. 글이면 diff |
| skill·글 | 문구를 새로 정해 skill, 지침, 문서를 바꾼다 | `workflow-define`(바뀐 뒤 전체 글까지) → 초안 판정 → 출발 확인 → 적용 | 승인한 글과 같다. AI의 행동을 바꾸면 실제로 돌린 기록도 |
| 구조 정리 | 동작은 그대로 두고 코드 구조만 바꾼다 | `paths/refactoring.md` → `workflow-verify` → 깨 보기 | 바꾸기 전에 만든 테스트가 바꾼 뒤에도 통과한다 |
| 기능 | 코드의 동작을 만들거나 바꾼다 | `workflow-define` → `workflow-design` → `workflow-plan` → 출발 확인 → `workflow-execute` → `workflow-verify` → 깨 보기 | goal.md Evaluation이 모두 PASS |

- 초안 판정: 출발 확인에 보이기 전에 새 subagent가 원래 글과 초안을 비교해, 뜻하지 않게 빠지거나 더해지거나 바뀐 지시를 찾는다. 고친 전체 글을 goal.md에 적고 그것을 보인다.
- 알아보기나 시안에서 무언가를 바꾸는 길로 넘어가는 것은 사용자가 정한다.
- 작은 수정에서 정할 것이 나오거나, 버그를 고치려면 요구를 새로 정해야 하면 멈추고 더 큰 길을 제안한다.

## 깨 보기

새 subagent에게 사용자의 요청(있으면 goal.md도), 바꾼 diff, 아래 글을 그대로 넘긴다. 고친 이유나 내 결론은 넘기지 않는다.

> Break this change. Prove each finding with a run against the real code, such as a failing test, a repro script, or command output that shows the wrong behavior. For a design or plan, run a prototype or probe the current tree. Keep repros in your own worktree. Report each finding with a title, the exact command, the output it printed, and the output the intent requires. Leave out anything you did not run. That covers style, naming, structure, and risks that need a future change to matter. No findings is a valid result.

나온 것은 명령을 다시 돌려, 재현되고 요청의 뜻을 깨는 것만 남긴다.
- 이 변경 때문에 새로 생긴 문제, 요청한 문제가 다른 자리에 남은 것: 고친다. 드물다는 이유로 한계로 남기지 않는다.
- 요청하지 않았는데 달라진 동작: 되돌린다. 되돌릴 수 없으면 "사용자가 정할 것"에 올린다.
- 전부터 있던 다른 문제, 무엇이 맞는지 요청이나 goal.md로 알 수 없는 것: 고치지 않고 "사용자가 정할 것"에 올린다.

깨 보기는 한 작업에서 모두 합쳐 세 번까지만 한다. 사용자의 답을 받은 뒤에도 횟수를 이어서 센다.
1. 첫 번째에서 나온 것을 고치고 새 subagent로 다시 깨 본다.
2. 두 번째에서도 새로 생긴 문제가 나오면 방법이 틀렸다는 신호다. 그 위에 덧대지 않는다. 지금까지 나온 문제를 모두 늘어놓고, 한 번에 풀리는 더 단순한 방법으로 처음부터 다시 고친 뒤 마지막으로 깨 본다.
3. 세 번째에서도 나오면 멈춘다. 남은 문제와 고를 수 있는 방법을 "사용자가 정할 것"에 올린다. 답을 받아 고친 뒤에는 재현과 테스트만 다시 돌린다.

끝나면 subagent가 남긴 worktree와 임시 폴더를 지운다.

## 사용자가 할 일은 처음과 끝에 몬다

- 출발 확인: 전후 비교, 함께 정한 핵심 설계, 할 일과 크기, 일할 곳, 묻지 않고 정한 것, 사용자가 직접 할 일, 끝난 기준을 한 번에 보이고 go를 받는다. `workflow-grill`의 공동 이해 확인도 이것으로 한다. go를 받으면 goal.md에 적는다.
- 결과 보고: 사용자가 정할 것(하나마다 추천을 붙인다), 설계와 달라진 곳, 돌려 본 증거, 확인하지 못한 것 순서로 한 번 한다.

go 뒤에는 다음 경우에만 멈춘다. go가 필요 없는 일은 시작부터 이 규칙을 따른다.
- 되돌릴 수 없는 일: push, 배포, 삭제, 외부 메시지
- goal.md나 design.md의 결정, 또는 승인받은 글을 바꿔야 할 때
- 같은 생각의 고침이 두 번 실패했고, 그 고침들이 함께 믿은 가정을 한 문장으로 적어 직접 시험해도 풀리지 않을 때

검증에서 FAIL이 나오면 고치고 새 subagent로 다시 판정한다. UNKNOWN은 결과 보고에 올린다.

## 일하는 곳

- 기능과 go를 받은 버그는 새 worktree에서 한다. go를 받으면 `workflow-worktree`로 옮기고, 결과 보고 뒤 사용자가 합치라고 하면 그 스킬로 합치고 치운다.
- 나머지 길은 지금 폴더, 지금 브랜치에서 한다.
- 사용자가 다르게 고르면 따른다. 이미 worktree 안이면 그대로 이어 한다.
- 확인이 끝난 변경은 묻지 않고 commit한다. 브랜치를 따로 만들지 않는다.
