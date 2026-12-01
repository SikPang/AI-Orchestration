# Codex 외부 독립 리뷰 자동화 설계

## 1. 먼저 알아둘 기능과 명령

이 자동화는 구현을 마치려는 시점에 별도의 Codex 리뷰를 실행하고, 중요한 지적이 있으면 기존 구현 세션에 돌려보내는 구조다. Git은 검토할 변경분을 고정하고, Python은 각 단계의 실행 시점과 결과를 연결한다.

### Codex 리뷰와 비대화형 CLI

| 기능·명령 | 기본 의미와 이 프로젝트에서의 역할 |
|---|---|
| `/review`, `codex review` | Codex의 내장 코드 리뷰 기능이다. 지정한 Git 변경을 읽고 파일 위치와 우선순위가 붙은 지적을 돌려준다. `/review`는 대화 중에 입력하고, `codex review`는 터미널에서 비대화형으로 실행한다. |
| `codex exec`, `codex exec … review` | `exec`는 스크립트나 CI에서 Codex를 비대화형으로 실행하는 명령이다. 이 프로젝트는 `review` 하위 명령에 검토할 변경 범위와 원래 요청을 전달한다. 일반 작업을 시작하는 CLI 래퍼도 `exec`를 사용한다. |
| `-s read-only`, `--disable hooks` | 리뷰 실행의 샌드박스를 읽기 전용으로 선택하고, 그 실행에서 Hook을 끈다. 리뷰 턴이 종료될 때 같은 자동 리뷰가 다시 시작되는 일을 피한다. |
| `--json`, `-o <파일>`, `-` | 각각 실행 이벤트를 한 줄에 한 객체씩 출력하는 JSONL 형식, 마지막 메시지를 저장할 파일, 프롬프트를 표준 입력에서 읽겠다는 뜻이다. Python은 실행 이벤트와 리뷰 판정을 각기 읽는다. |
| `codex exec resume <세션 ID>` | 저장된 비대화형 세션을 이어 간다. CLI 래퍼는 구현 세션의 ID로 재개하고 리뷰 지적을 다음 요청으로 전달한다. |

Codex의 내장 리뷰는 Git 변경을 읽어 결함 후보를 보고한다. 결함 재현과 코드 수정, 관련 테스트는 지적을 전달받은 구현 세션의 역할이다. [Codex 코드 리뷰](https://learn.chatgpt.com/docs/code-review) · [Codex CLI 명령과 옵션](https://learn.chatgpt.com/docs/cli/reference#codex-exec)

### Hook과 `Stop` 이벤트

Hook은 Codex가 지정된 이벤트를 만났을 때 설정된 외부 명령을 호출하는 기능이다. 명령형 Hook은 표준 입력으로 이벤트 JSON을 받고, 필요하면 표준 출력으로 응답한다. 이 프로젝트에서는 Python 스크립트가 다음 이벤트를 처리한다.

| 이벤트 | 언제 호출되는가 | 이 프로젝트에서 하는 일 |
|---|---|---|
| `UserPromptSubmit` | 사용자 요청을 처리하기 직전 | `[심층]` 요청인지 확인하고 작업 전 Git 스냅샷을 저장한다. |
| `Stop` | Codex가 현재 응답을 마치려는 시점 | 구현 결과를 리뷰한다. `decision: "block"`과 `reason`을 반환하면 Codex가 `reason`을 다음 요청으로 사용해 같은 작업을 이어 간다. |
| `Interrupt` | 사용자가 진행 중인 메인 턴을 중단할 때 | 작업을 중단 상태로 기록하고, 진행 중이던 리뷰 결과가 나중에 돌아와도 추가 수정으로 이어지지 않게 한다. |

Hook 응답의 `systemMessage`는 사용자에게 알릴 내용을 담는다. 리뷰 지적을 보여 주면서 `reason`에는 구현 세션에 전달할 수정 요청을 따로 담을 수 있다. [Codex Hook 이벤트와 응답](https://learn.chatgpt.com/docs/hooks#stop)

### Git 스냅샷과 변경분

Git **트리**는 한 시점의 파일 상태를 나타내는 객체다. **인덱스**는 다음 커밋에 담을 파일 상태를 준비하는 스테이징 영역이다. Python은 임시 인덱스에서 현재 파일 상태를 트리로 만들어 두 시점의 트리 ID를 비교한다. 리뷰용 저장소에서는 두 트리를 부모·자식 커밋으로 만들어, `git diff HEAD^ HEAD`로 작업 전 상태에서 제출본까지의 차이를 확인할 수 있게 한다. [Git 스냅샷과 리뷰용 커밋 구현](./review_gate.py#L26)

## 2. Python을 연결하는 지점

작업 시작에 비교 기준을 저장하고, 구현 종료에 제출본을 고정한다. 리뷰가 돌아오면 Python이 결과의 형식과 변경분의 일치 여부를 확인한 뒤 보고 또는 수정 요청을 결정한다. 구현 세션이 수정하면 직전 제출본과 비교해 변화 여부를 확인하고, 변화가 있을 때 작업 시작점부터 수정본까지의 전체 변경을 새로 검토한다.

작은 자동화에서는 이 역할을 한 스크립트에 둘 수 있다. 이 저장소는 Hook의 이벤트 처리와 공통 리뷰 로직을 모듈로 나눈다. CLI 래퍼는 이벤트 없이도 같은 리뷰 함수를 직접 호출한다. CI에 연결한다면 기준·제출 리비전을 실행 시점에 넘기고, 리뷰 지적과 테스트 결과를 파이프라인 결과로 남기는 방식으로 이 구조를 적용할 수 있다.

| 파일 | 맡는 일 |
|---|---|
| [deep_review_hook.py](./deep_review_hook.py) | 이벤트 수신, 턴 상태 저장, 사용자 알림과 수정 요청 반환 |
| [review_gate.py](./review_gate.py) | Git 스냅샷, 리뷰 호출, 지적 검증, CLI 구동과 최종 검증 |
| [review_usage.py](./review_usage.py) | CLI 실행에 해당하는 리뷰 로그 찾기, 선택적인 사용량 집계 |

## 3. 코드로 보는 자동화 단계

아래 Python 예제는 각 단계의 동작을 보여 주는 실제 코드 발췌다. 앞뒤 설명에 코드에서 사용하는 값과 그 단계가 남기는 결과를 함께 적었다.

### 3.1 이벤트를 받아 작업 상태를 연결한다

Codex가 보낸 JSON을 표준 입력에서 읽어 `event`로 사용한다. 이벤트가 `UserPromptSubmit`이면 사용자 요청의 앞 공백과 탭을 제거한다. `TAG`는 `[심층]`이다. 하위 에이전트에서 온 이벤트이거나 요청이 이 태그로 시작하지 않으면 빈 응답으로 끝난다. [이벤트 분기](./deep_review_hook.py#L127) · [표준 입력과 출력](./deep_review_hook.py#L162)

```python
kind = event.get("hook_event_name")
if kind == "UserPromptSubmit":
    prompt = event.get("prompt", "").lstrip(" \t")
    if event.get("agent_id") or not prompt.startswith(TAG):
        return {}
```

선택된 요청은 계획 모드나 Git 작업 트리 밖의 요청을 건너뛴 뒤 저장소 루트, 태그를 뺀 원래 요청, 시작 트리, 리뷰 횟수, 진행 상태를 `status.json`에 저장한다. 세션 ID와 턴 ID를 함께 해시해서 저장 위치를 고르므로 같은 대화에서도 턴마다 상태가 분리된다. 아래에서 `path`는 `status.json`의 경로이고 `state`는 저장할 상태다. 같은 디렉터리의 임시 파일을 먼저 쓴 뒤 상태 파일을 교체하면 다른 프로세스가 쓰다 만 JSON을 읽을 가능성을 줄일 수 있다. [턴별 저장 위치와 파일 교체](./deep_review_hook.py#L22) · [시작 상태](./deep_review_hook.py#L43)

```python
temporary = path.with_name("pending.json")
temporary.write_text(json.dumps(state, ensure_ascii=False), encoding="utf-8")
temporary.replace(path)
```

첫 `Stop`은 `status.lock`을 잡고 `pending`을 `reviewing`으로 바꾼다. 리뷰가 진행되는 동안 다른 `Stop`이 들어오면 현재 상태를 읽고 바로 반환한다. 리뷰 호출 중에는 잠금을 풀어 `Interrupt`가 `interrupted`를 기록할 수 있게 한다. 결과가 돌아온 뒤 상태가 여전히 `reviewing`일 때만 결과와 수정 요청을 반영한다. 성공적으로 처리한 회차의 트리는 `last_reviewed`에 남기고, 턴을 종료할 때는 상태 파일에서 원래 요청을 제거한다. [종료와 중단의 상태 전이](./deep_review_hook.py#L140) · [완료 상태와 직전 리뷰 기록](./deep_review_hook.py#L89)

### 3.2 Git으로 작업 전후의 비교 대상을 고정한다

`root`는 작업 저장소 루트다. 현재 파일 상태를 비교 기준으로 삼으려면 기존 인덱스를 임시 디렉터리에 복사한 다음 해당 복사본에 `git add -A`를 실행한다. `GIT_INDEX_FILE`은 이 두 Git 명령이 사용할 인덱스 경로다. 마지막 `git write-tree`가 반환하는 트리 ID가 작업의 스냅샷이 된다. CLI에서 기준 리비전을 직접 받는 경우에는 그 리비전의 트리 ID를 사용한다. [Git 스냅샷 구현](./review_gate.py#L26)

```python
with tempfile.TemporaryDirectory(prefix="codex-review-index-") as scratch:
    source_index = Path(git(root, "rev-parse", "--path-format=absolute", "--git-path", "index"))
    index = Path(scratch) / "index"
    if source_index.is_file():
        shutil.copyfile(source_index, index)
    env = dict(os.environ, GIT_INDEX_FILE=str(index))
    git(root, "-c", "core.splitIndex=false", "add", "-A", "--", ".", env=env)
    return git(root, "write-tree", env=env)
```

추적 파일의 수정·삭제와 Git이 새로 추가할 수 있는 파일이 스냅샷에 반영된다. 작업 전에 있던 미커밋 파일도 시작 상태에 포함할 수 있고, 기존 스테이징은 보존된다. 여러 작업이 같은 작업 트리를 쓰면 그사이 다른 작업에서 바뀐 파일도 포함될 수 있다. 작업별 작업 트리를 쓰면 비교 범위를 분리할 수 있다.

아래에서 `base`는 작업 시작 트리, `current`는 검토할 제출 트리다. 회차별 리뷰 저장소에 시작 커밋을 만들고, `-p start`로 그 커밋을 제출 커밋의 부모로 지정한다. 이 구조로 `git diff HEAD^ HEAD`가 작업 시작점부터 제출본까지의 전체 변경을 보여 준다. 리뷰용 저장소는 원본 Git 객체를 `objects/info/alternates`를 통해 읽고, 새 커밋은 리뷰용 저장소에 쓴다. [리뷰용 체크아웃 구현](./review_gate.py#L39)

```python
start = git(repository, *identity, "commit-tree", base, "-m", "Workspace before the task", env=env)
tip = git(repository, *identity, "commit-tree", current, "-p", start, "-m", "Patch to review", env=env)
git(repository, "checkout", "--quiet", "--detach", tip, env=env)
```

### 3.3 별도 리뷰를 실행하고 결과를 읽는다

Python은 원본 저장소를 가리킬 수 있는 Git 환경 변수를 자식 프로세스에서 제외하고, 리뷰용 체크아웃에서 코드 리뷰를 실행한다. 프롬프트는 `HEAD^`와 `HEAD` 사이의 변경을 원래 요청과 함께 검토하라고 지시한다. 실제 호출에는 회차의 최종 메시지 경로(`-o`)와 표준 입력으로 프롬프트를 받는 인자(`-`)도 들어간다. 리뷰 프로세스 제한은 회차당 540초다. [별도 리뷰 호출](./review_gate.py#L105)

```text
codex exec -s read-only review --disable hooks --json
```

아래에서 `cwd`는 리뷰용 체크아웃, `directory`는 회차 기록 폴더, `prompt`는 Codex에 전달할 요청이다. Python은 실행 이벤트와 오류를 별도 파일에 기록한다. 종료 코드가 0이고 마지막 종료 이벤트가 `turn.completed`일 때 실행이 완료된 것으로 본다. [프로세스 실행과 완료 확인](./review_gate.py#L55)

```python
with (directory / "events.jsonl").open("w") as events, (directory / "stderr.txt").open("w") as stderr:
    process = subprocess.run([executable, *arguments], cwd=cwd, env=env, input=prompt, text=True,
                             stdout=events, stderr=stderr, timeout=timeout)
stream = list(read_events(directory / "events.jsonl"))
terminal = [event["type"] for event in stream if event["type"] in ("turn.completed", "turn.failed")]
if process.returncode != 0 or terminal[-1:] != ["turn.completed"]:
    raise RuntimeError(f"Codex did not complete successfully. See {directory}")
```

이후에는 부모의 `thread.started`에서 스레드 ID를 읽고, 자식 로그의 리뷰 출처와 부모 ID를 확인한다. 시작 시각 이후 수정된 로그 중 정확히 한 개가 맞아야 해당 리뷰 결과를 사용한다. 아래 `ending`은 그 자식 로그의 마지막 `task_complete` 이벤트에 담긴 내용이다. 여기서 지적 목록과 전체 판정을 꺼내고, 패치가 잘못됐다는 판정에 지적이 하나도 없으면 오류 처리한다. [부모와 자식 로그 연결](./review_usage.py#L14) · [결과 형식 검사](./review_gate.py#L80)

```python
result = json.loads(ending["last_agent_message"])
findings = result["findings"]
correct = result["overall_correctness"]
if not isinstance(findings, list) or correct not in ("patch is correct", "patch is incorrect"):
    raise ValueError("Unexpected built-in review verdict")
if not findings and correct == "patch is incorrect":
    raise ValueError("The reviewer marked the patch incorrect without identifying a finding")
```

각 지적은 제목과 설명이 문자열이고, 파일 경로가 리뷰 저장소 안의 상대 경로로 변환될 수 있으며, 줄 범위가 양의 정수로 시작해 끝 번호보다 크지 않아야 한다. 우선순위는 0부터 3까지 받는다. 숫자가 빠지면 제목의 `[P1]` 같은 접두사를 쓰고, 두 값이 맞지 않으면 오류가 된다. 결과를 저장한 뒤에는 리뷰용 체크아웃이 바뀌지 않았는지 확인하고, 원래 작업 트리도 다시 찍어 검토한 제출본과 같은지 확인한다. [지적 위치와 형식](./review_gate.py#L90) · [우선순위 검사](./review_gate.py#L69) · [두 작업 트리 확인](./review_gate.py#L122) · [원래 작업 트리 확인](./deep_review_hook.py#L102)

### 3.4 지적을 보고하거나 기존 세션에 수정을 요청한다

`findings`는 형식과 우선순위를 확인한 지적 목록이다. Python은 P0·P1을 수정 요청에 넣고 P2·P3을 사용자에게 보고한다. 수정 요청에는 상대 경로, 시작 줄, 제목과 본문을 담는다. 구현 세션에는 문제를 재현하고 확인된 사항을 원래 작업 범위 안에서 수정한 뒤 관련 테스트를 실행하라고 요청한다. [우선순위 분기](./review_gate.py#L181) · [수정 지시 구성](./review_gate.py#L131)

```python
urgent = [finding for finding in findings if finding["priority"] <= 1]
report_only = [finding for finding in findings if finding["priority"] >= 2]
```

Hook은 `reason`을 다음 요청으로 전달하고 `systemMessage`를 사용자에게 보여 준다. 예를 들어 한 회차에 P1과 P2가 함께 나오면 다음과 같은 응답을 반환한다. Hook의 기본 한도는 수정 요청 3회, 리뷰 4회다. [Hook 반환값과 반복 한도](./deep_review_hook.py#L109)

```json
{
  "decision": "block",
  "reason": "P1 지적의 위치와 근거를 바탕으로 재현하고 수정한다.",
  "systemMessage": "[심층] P2 지적 요약과 전체 리뷰 결과 경로"
}
```

CLI 래퍼는 `codex exec resume`에 원래 구현 세션 ID를 넘기고 반환된 ID가 같은지 확인한다. `--acceptance-file`을 받으면 수용 조건을 리뷰와 수정 양쪽에 전달한다. `--check`는 P0·P1이 남아 있지 않은 회차에 별도 검증 명령을 실행하는 옵션이다. 리뷰한 패치를 `candidate.patch`에 써서 검증 명령에 경로를 넘기고, 실행 출력과 종료 코드를 기록한다. 검증 후에는 작업 트리가 리뷰 당시와 일치하는지 확인한다. [CLI 재개와 반복 검수](./review_gate.py#L162) · [별도 검증 명령](./review_gate.py#L147)

| 종료 조건 | 코드의 처리 |
|---|---|
| 처음부터 변경분이 없음 | 두 흐름 모두 `no-changes`로 끝난다. |
| 수정했지만 직전 검토본과 같음 | `no-progress`를 기록한다. 같은 패치를 재검토하지 않는다. |
| 수정으로 작업 전 상태까지 돌아옴 | Hook은 `no-changes`, CLI는 `changes-reverted`를 기록한다. |
| 지적 없음 또는 P2·P3만 남음 | 각각 `review-clear`, `report-only`를 기록한다. CLI에서 선택한 별도 검증 명령이 실패하면 `check-failed`를 기록한다. |
| 수정 한도에 도달함 | `repair-limit`와 마지막 회차의 지적을 남긴다. |
| 리뷰 중 원래 작업 트리가 달라짐 | Hook은 `worktree-changed`, CLI는 `error`로 종료한다. |
| 중단 또는 리뷰 처리 실패 | Hook은 사용자 중단을 `interrupted`로 기록한다. 프로세스나 파싱의 오류는 실패로 기록하고 수정 요청을 이어 가지 않는다. |

### 3.5 실행 기록을 남기고 필요하면 사용량을 집계한다

작업별 `status.json`에는 종료 상태가, 회차별 디렉터리에는 고정 체크아웃과 실행 근거가 남는다. 지적과 판정은 `findings.json`, 원본 리뷰 이벤트는 `reviewer-rollout.jsonl`, 프로세스 이벤트와 오류는 `events.jsonl`과 `stderr.txt`에서 확인할 수 있다. CLI의 별도 검증을 실행했다면 `verification/`에 패치와 검증 출력이 남는다. [리뷰 결과와 원본 로그 저장](./review_gate.py#L122) · [검증 기록](./review_gate.py#L147)

사용량 집계는 별도로 실행한다. 아래 `events`는 자식 리뷰 로그의 이벤트 목록이다. 마지막 누적 사용량과 회차에서 가장 큰 단일 요청의 입력 토큰 수를 뽑는다. 여기에 모델과 추론 강도를 함께 담아 `usage.json`을 만든다. 비용은 코드에 정의된 모델 및 토큰 조건에서만 추정하고, 그 밖의 경우 `estimated_usd`에 `null`을 기록한다. [사용량 집계 구현](./review_usage.py#L38)

```python
counts = [event["payload"]["info"] for event in events
          if event["type"] == "event_msg" and event["payload"]["type"] == "token_count"
          and event["payload"].get("info")]
usage = counts[-1]["total_token_usage"]
max_input = max(count["last_token_usage"]["input_tokens"] for count in counts if count["last_token_usage"])
```
