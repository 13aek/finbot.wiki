# Langgraph 이해 및 적용

LangGraph는 단계별로 실행되는 작업들을 연결하는 도구. 마치 레고 블록을 연결하듯이, 각각의 작업(노드)을 화살표(엣지)로 연결해서 하나의 완성된 프로그램을 만들 수 있다.

## LangChain과의 차이
| 특징                | LangGraph                         | LangChain    |
| ------------------ | -------------------------- | ------------ |
| **주요 목적**         | 복잡한 워크플로우 및 의사결정 프로세스 구현      | LLM 통합 및 체인 구성 |
| **구조**         | 그래프 기반 | 체인 및 에이전트 기반      |
| **상태 관리**         | 명시적이고 세밀한 제어      | 암시적이고 자동화된 관리      |
| **유연성**      | 높음 (커스텀 로직 쉽게 구현)      | 중간 (미리 정의된 컴포넌트 중심)    |
| **학습 곡선** | 상대적으로 가파름     | 상대적으로 완만함       |
| **용도**       | 복잡한 AI 시스템, 다중 에이전트         | 간단한 LLM 애플리케이션, RAG        |

## 간단한 예제

```python
from langgraph.graph import StateGraph, START, END
from typing import TypedDict

# 1단계: 데이터 저장소 만들기 (State)
class MyState(TypedDict):
    message: str

# 2단계: 작업 함수 만들기 (Node)
def say_hello(state):
    return {"message": "Hello, LangGraph!"}

# 3단계: 그래프 만들기
graph = StateGraph(MyState)
graph.add_node("hello", say_hello)
graph.add_edge(START, "hello")
graph.add_edge("hello", END)

# 4단계: 실행하기
app = graph.compile()
result = app.invoke({"message": ""})
print(result)
```

### 1. 데이터 저장소(`State`) 만들기
- `TypedDict`로 `class`를 만들게 되면 클래스가 아니라 `Dict`로 저장하게 됨
- 호출(`클래스이름['변수명']`)
- TypedDict나 Pydantic BaseModel으로 구성함

### 2. 작업 함수(`Node`) 만들기 
- `State`를 입력 받아 구체적 기능을 하는 작업 함수 작성   

### 3. 그래프 만들기(`Edge`)
- `Node`를 연결하는 선(`Edge`)을 만들어 그래프를 구성
- `START`, `END`로 그래프의 시작과 끝을 만듦
 
### 4. 실행하기(`Compile`)

## 그래프 구조

`START → hello → END`

--------------------------



# 상태 그래프(`StateGraph`) 동작 방식


<img width="816" height="570" alt="image" src="https://github.com/user-attachments/assets/a213b352-7632-4d2b-b1f7-ede5600b2266" />

`상태 업데이트` --> `엣지를 통한 전송` --> `노드 작업 수행` --> 의 반복  

--------------------------

# State

## 왜 상태가 필요할까?

- 노드는 독립적인 처리 단위: 각 노드는 독립적으로 실행되며, 서로 직접 통신하지 않는다
- 상태를 통한 간접 통신: 노드들은 공유 상태를 통해 데이터를 주고받는다


## 상태의 역할
```python
# 간단한 상태 예시
class ChatState(TypedDict):
    user_message: str      # 현재 사용자 메시지
    chat_history: list     # 이전 대화 기록
    user_context: dict     # 사용자 정보
    system_status: str     # 시스템 상태
```

> TypedDict의 사용 이유
> > Python의 일반 dict와 달리, 각 키의 타입이 명시
> > IDE에서 자동완성과 타입 체크를 지원
> > 런타임에는 일반 dict처럼 동작하지만, 개발 시 타입 안정성을 제공

#### 필드의 역할
- user_message: 노드가 처리할 현재 메시지. 각 노드 실행 시 덮어쓰기
- chat_history: 대화의 연속성을 위해 누적되는 리스트
- user_context: 사용자별 설정, 선호도 등을 저장하는 유연한 구조
- system_status: 워크플로우의 현재 상태를 추적 (예: "processing", "waiting", "completed")

## 상태 관리의 중요성

### 일관성 유지
- 복잡한 대화 흐름에서 맥락을 일관되게 유지하여 사용자 경험을 향상
- **📚 개념 설명**: 일관성(Consistency)이란 대화나 작업의 전체 흐름에서 정보가 손실 되지않고 유지되는 것을 의미합니다. 예를 들어, 사용자가 "내 이름은 홍길동입니다"라고 한 후 "내 이름이 뭐라고 했죠?"라고 물으면 시스템이 이를 기억해야 합니다.

```python
# 대화 맥락 유지 예시
def conversation_node(state: ChatState):
    # 이전 대화 내용을 참조하여 일관된 응답 생성
    context = "\n".join(state["chat_history"][-3:])  # 최근 3개 대화
    response = generate_contextual_response(state["user_message"], context)
    return {"ai_response": response}
```

- `def conversation_node(state: ChatState):` : LangGraph의 모든 노드는 이런 형태의 함수, 첫 번째 인자로 `state`를 받음. 선택적으로 두 번째 인자로 `Config`를 받음

- 업데이트 : `return {"ai_response": response}`와 같이 상태의 key 값을 업데이트 함

### 맥락 이해 향상
- 축적된 정보를 바탕으로 더 정확하고 맥락에 맞는 응답을 생성

### 복잡한 작업 처리
- 다단계 작업이나 다주제 대화를 원활하게 관리

### 오류 복구 및 중단점 관리
- 시스템 장애 시 복구가 용이하며, 특정 지점에서 실행을 중단하고 재개 가능

- **📚 개념 설명**: 체크포인팅(Checkpointing)은 프로그램의 현재 상태를 저장하는 기술입니다. 마치 게임의 세이브 포인트처럼, 문제가 발생했을 때 마지막 체크포인트부터 다시 시작할 수 있습니다.

### 성능 최적화
- 불필요한 계산을 줄여 전반적인 시스템 성능을 향상시킵니다.

- **📚 개념 설명**: 상태에 계산 결과를 캐싱하면 동일한 계산을 반복하지 않아도 됩니다. 예를 들어, API 호출 결과를 상태에 저장하면 같은 요청에 대해 재호출할 필요가 없습니다.

## 상태 업데이트 메커니즘

#### 리듀서(Reducer)란?

- 리듀서는 함수형 프로그래밍에서 온 개념으로, "기존 값과 새 값을 어떻게 합칠 것인가"를 정의하는 함수
- 기본은 덮어쓰기! 말 그대로 상태의 값을 다른 값으로 대체 

> 하지만 리스트에 append 하거나 업데이트 방식을 커스텀 해야한다면,,?

### 커스텀 리듀서 (add를 사용한 누적)

```python
messages: Annotated[List[str], add]
processing_log: Annotated[List[str], add]
```

> 💡 Annotated 타입 상세 설명:

> > Annotated는 Python 3.9에서 도입된 타입 힌팅 기능

- 첫 번째 인자: 실제 타입 (List[str])
- 두 번째 인자: 메타데이터 (여기서는 리듀서 함수 add)
- LangGraph는 이 메타데이터를 읽어서 상태 업데이트 방식을 결정

##### operator.add 함수의 동작 및 실제 적용 예시

```python
from operator import add

# 리스트의 경우
result = add([1, 2], [3, 4])  # [1, 2, 3, 4]

# 문자열의 경우
result = add("Hello", " World")  # "Hello World"

# 숫자의 경우
result = add(5, 3)  # 8


# 초기 상태
state = {
    "messages": ["안녕하세요"],
    "processing_log": ["시작"]
}

# 노드 1 실행
def node1(state):
    return {
        "messages": ["어떻게 도와드릴까요?"],
        "processing_log": ["사용자 인사 감지"]
    }

# 업데이트 후 상태
# messages: ["안녕하세요", "어떻게 도와드릴까요?"]
# processing_log: ["시작", "사용자 인사 감지"]

# 노드 2 실행
def node2(state):
    return {
        "messages": ["무엇을 도와드릴까요?"],
        "processing_log": ["응답 생성 완료"]
    }

# 최종 상태
# messages: ["안녕하세요", "어떻게 도와드릴까요?", "무엇을 도와드릴까요?"]
# processing_log: ["시작", "사용자 인사 감지", "응답 생성 완료"]
```

--------------------------

# Node

## 노드의 역할

- 노드는 LangGraph에서 실제 작업을 수행하는 기본 실행 단위. 각 노드는 그래프의 한 단계를 나타내며, 데이터를 처리하고 변환하는 역할

- **상태 처리**: 노드는 현재 상태를 받아 필요한 작업을 수행
- **로직 실행**: 상태를 처리할 작업 수행
- **상태 업데이트**: 작업 결과를 바탕으로 새로운 상태를 생성하여 반환

## 기본 노드 구조

```python
from typing import TypedDict, Dict, Any
from langgraph.graph import StateGraph

# 상태 정의
class State(TypedDict):
    input_field: datatype

# 표준 노드 패턴
def standard_node(state: State) -> Dict[str, Any]:
    """
    표준 노드 패턴

    입력: 전체 상태
    출력: 업데이트할 필드만 포함한 딕셔너리
    """
    # 1. 상태에서 필요한 데이터 추출
    input_data = state.get("input_field", "default_value")

    # 2. 처리 로직 수행
    processed_data = process_data(input_data)

    # 3. 업데이트할 필드만 반환
    # 반환하지 않은 필드는 그대로 유지됨
    return {
        "output_field": processed_data,
        "processed": True
    }

def process_data(data):
    """데이터 처리 로직"""
    return f"Processed: {data}"

# 그래프 생성 및 노드 추가
graph = StateGraph(State)
graph.add_node("process", standard_node)  # 노드 이름과 함수 매핑
```

## 노드의 역할과 책임
- 노드는 애플리케이션의 핵심 구성 요소로, 그래프 내에서 특정한 작업을 수행하는 독립적인 처리 단위
- 입력 상태를 받아 특정 로직을 실행하고, 그 결과를 다시 상태로 반환하는 함수형 패러다임

### 노드의 책임
1.  데이터 변환 및 처리. 원시 데이터를 구조화하거나, 복잡한 계산을 수행하거나, 외부 API와의 통신을 담당
2. 상태 관리. 애플리케이션의 현재 상태를 읽고, 필요한 변경사항을 적용하며, 다음 단계로 전달할 정보를 준비
3. 흐름 제어. 조건부 로직을 통해 다음에 실행될 노드를 결정하거나, 특정 조건에서 그래프의 실행을 종료

### 노드의 특징

1. **상태 중심 설계**
- 모든 노드는 공통된 상태 스키마를 통해 데이터를 주고받으며, 이를 통해 복잡한 워크플로우에서도 일관성 있는 데이터 흐름을 보장
- 각 노드는 상태의 일부 또는 전체를 읽어들이고, 필요한 처리를 수행한 후, 업데이트된 상태를 반환

2. **모듈성과 재사용성**
- 각 노드는 명확한 입력과 출력을 가진 독립적인 단위로 설계되어, 다른 그래프나 워크플로우에서도 쉽게 재사용
- 타입 안전성을 제공하여 `TypedDict`를 활용한 상태 스키마를 통해 컴파일 시점에서 많은 오류를 방지

3. **유연성**
- 덮어쓰기 방식 외에도, `리듀서(reducer)`를 사용하여 복잡한 상태 병합 로직을 구현

4. **서브그래프와 Private State 개념을 통해 복잡한 아키텍처도 지원**
- 서브그래프는 독립적인 상태를 가지면서도 부모 그래프와 필요한 정보만을 공유할 수 있어, 대규모 멀티 에이전트 시스템이나 복잡한 워크플로우를 효과적으로 관리

5. **에러 처리와 복구**
- 각 노드에서 발생할 수 있는 예외 상황을 적절히 처리하고, 필요에 따라 재시도 로직이나 대안 경로를 제공 --> 전체 시스템의 안정성과 신뢰성 향상

6. **성능 최적화의 핵심 단위**
- 노드의 실행 시간을 모니터링하고, 병목 지점을 식별하여 최적화
- 필요에 따라 병렬처리와 캐싱도 가능
- 확장 가능하고 유지보수가 용이한 AI 애플리케이션 개발의 기반을 제공



### 1. 상태 처리
```python
class DataState(TypedDict):
    raw_data: str
    processed_data: dict
    metadata: dict

def data_processor_node(state: DataState) -> Dict[str, Any]:
    """
    상태 처리 노드
    원시 데이터를 받아 구조화된 데이터로 변환
    """
    raw_data = state["raw_data"]

    # 데이터 파싱
    lines = raw_data.strip().split('\n')

    # 구조화
    processed = {
        "total_lines": len(lines),
        "content": lines,
        "first_line": lines[0] if lines else "",
        "last_line": lines[-1] if lines else ""
    }

    # 메타데이터 생성
    metadata = {
        "processed_at": datetime.now().isoformat(),
        "processor_version": "1.0.0",
        "data_size": len(raw_data)
    }

    return {
        "processed_data": processed,
        "metadata": metadata
    }

```

### 2. 로직 실행
```python
class CalculationState(TypedDict):
    numbers: list[float]
    operation: str
    result: float
    history: list[dict]

def calculator_node(state: CalculationState) -> Dict[str, Any]:
    """
    비즈니스 로직 실행 노드
    수학 연산을 수행하고 결과를 저장
    """
    numbers = state["numbers"]
    operation = state["operation"]

    # 연산 수행
    if operation == "sum":
        result = sum(numbers)
    elif operation == "multiply":
        result = 1
        for num in numbers:
            result *= num
    elif operation == "average":
        result = sum(numbers) / len(numbers) if numbers else 0
    else:
        raise ValueError(f"Unknown operation: {operation}")

    # 히스토리 업데이트
    history_entry = {
        "operation": operation,
        "inputs": numbers,
        "result": result,
        "timestamp": datetime.now().isoformat()
    }

    return {
        "result": result,
        "history": [history_entry]  # 리듀서가 있다면 누적됨
    }

```


### 3. 상태 업데이트
```python
from typing import Annotated
import operator

class UpdateState(TypedDict):
    counter: int
    items: Annotated[list, operator.add]  # 리듀서 적용
    flags: dict

def update_node(state: UpdateState) -> Dict[str, Any]:
    """
    상태 업데이트 노드
    다양한 업데이트 패턴 시연
    """
    # 1. 단순 덮어쓰기
    new_counter = state["counter"] + 1

    # 2. 리스트에 추가 (리듀서 활용)
    new_items = ["new_item"]

    # 3. 딕셔너리 부분 업데이트
    updated_flags = state["flags"].copy()
    updated_flags["processed"] = True
    updated_flags["node_name"] = "update_node"

    return {
        "counter": new_counter,      # 덮어쓰기
        "items": new_items,          # 리듀서로 추가
        "flags": updated_flags       # 전체 교체
    }

```

## 노드 타입과 패턴

### 1. 동기 노드 (Sync Node)
- 작업이 순차적으로 실행되며 완료될 때까지 다음 단계로 진행하지 않는다
- 이는 간단한 계산이나 즉시 완료되는 작업에 적합하며, 코드가 직관적이고 디버깅이 용이한 장점
- 동기 노드는 CPU 집약적인 작업이나 로컬 데이터 처리에 주로 사용
> 함수 내에서 작업이 코드 순서대로 순차적으로 실행 된다는 뜻!

```python
def sync_node(state: State) -> Dict[str, Any]:
    """
    동기 노드 - 일반적인 노드 타입
    순차적으로 실행되며 결과를 즉시 반환
    """
    # 동기 작업 수행
    result = perform_sync_operation(state["input"])

    return {"output": result}

def perform_sync_operation(data):
    """동기 작업"""
    import time
    time.sleep(0.1)  # 시뮬레이션
    return f"Sync result: {data}"

```



### 2. 동기 노드 (Async Node)
- I/O 작업이나 외부 API 호출과 같이 대기 시간이 발생하는 작업에 효율적
- `async/await` 패턴을 활용하여 여러 작업을 동시에 실행할 수 있으며, `asyncio.gather()`를 통해 병렬 처리를 구현
- 네트워크 요청, 데이터베이스 쿼리, 파일 I/O 등에서 성능을 크게 향상
> `async / await` 공부 필요!

```python
async def async_node(state: State) -> Dict[str, Any]:
    """
    비동기 노드 - I/O 작업에 효율적
    동시에 여러 작업을 처리할 수 있음
    """
    # 비동기 작업 수행
    result = await perform_async_operation(state["input"])

    # 여러 비동기 작업 동시 실행
    results = await asyncio.gather(
        fetch_data_1(),
        fetch_data_2(),
        fetch_data_3()
    )

    return {
        "output": result,
        "additional_data": results
    }

async def perform_async_operation(data):
    """비동기 작업"""
    await asyncio.sleep(0.1)  # 시뮬레이션
    return f"Async result: {data}"

async def fetch_data_1():
    await asyncio.sleep(0.05)
    return "data_1"

async def fetch_data_2():
    await asyncio.sleep(0.05)
    return "data_2"

async def fetch_data_3():
    await asyncio.sleep(0.05)
    return "data_3"
```

**[코드 설명]**

- `async def`로 정의된 비동기 노드는 I/O 작업이나 API 호출 등에 효율적
- `await perform_async_operation`은 비동기 작업이 완료될 때까지 기다리지만, 다른 작업들은 동시에 실행될 수 있다
- `asyncio.gather()`를 사용하여 여러 비동기 작업을 동시에 실행하고 모든 결과를 기다립니다. 이는 성능을 크게 향상시킬 수 있다
- 각 `fetch_data_*` 함수는 독립적인 비동기 작업을 시뮬레이션하며, 동시 실행으로 전체 실행 시간이 단축

### 3. 조건부 노드 (Conditional Node)
- 상태나 입력에 따라 다른 처리 로직을 선택하는 유연한 패턴
- 비즈니스 로직의 복잡성을 효과적으로 관리하며, 런타임 조건에 따라 다양한 처리 경로를 제공
- 데이터 크기에 따라 빠른 처리 또는 정밀 처리를 선택하거나, 사용자 권한에 따라 다른 접근 방식을 적용

```python
def conditional_node(state: State) -> Dict[str, Any]:
    """
    조건부 노드 - 상태에 따라 다른 처리 수행
    """
    mode = state.get("mode", "default")

    if mode == "fast":
        # 빠른 처리
        result = quick_process(state)
        execution_time = "fast"
    elif mode == "thorough":
        # 정밀 처리
        result = thorough_process(state)
        execution_time = "slow"
    else:
        # 기본 처리
        result = default_process(state)
        execution_time = "normal"

    return {
        "result": result,
        "execution_time": execution_time,
        "mode_used": mode
    }

def quick_process(state):
    return {"status": "quick", "data": state.get("input", "")[:10]}

def thorough_process(state):
    return {"status": "thorough", "data": analyze_deeply(state.get("input", ""))}

def default_process(state):
    return {"status": "default", "data": state.get("input", "")}

def analyze_deeply(data):
    # 심층 분석 로직
    return f"Deeply analyzed: {data}"

```


### 3. 검증 노드 (Validation Node)
- 검증 노드(Validation Node)는 데이터 품질과 시스템 안정성을 보장하는 중요한 역할
- 입력 데이터의 타입, 크기, 형식, 범위 등을 체계적으로 검증하며, 모든 오류를 수집하여 한 번에 반환함으로써 사용자 경험을 향상
- 검증 노드는 보안 취약점을 방지하고 다운스트림 노드의 안정성을 보장


```python
from typing import Optional

class ValidationState(TypedDict):
    input_data: Any
    validation_errors: list[str]
    is_valid: bool

def validation_node(state: ValidationState) -> Dict[str, Any]:
    """
    검증 노드 - 데이터 유효성 검사
    """
    input_data = state["input_data"]
    errors = []

    # 다양한 검증 수행
    if not input_data:
        errors.append("입력 데이터가 비어있습니다.")

    if isinstance(input_data, str):
        if len(input_data) < 3:
            errors.append("문자열이 너무 짧습니다 (최소 3자).")
        if len(input_data) > 1000:
            errors.append("문자열이 너무 깁니다 (최대 1000자).")
        if not input_data.isascii():
            errors.append("ASCII 문자만 허용됩니다.")

    elif isinstance(input_data, (int, float)):
        if input_data < 0:
            errors.append("음수는 허용되지 않습니다.")
        if input_data > 1000000:
            errors.append("값이 너무 큽니다 (최대 1,000,000).")

    elif isinstance(input_data, list):
        if len(input_data) == 0:
            errors.append("리스트가 비어있습니다.")
        if len(input_data) > 100:
            errors.append("리스트 항목이 너무 많습니다 (최대 100개).")

    # 검증 결과 반환
    return {
        "validation_errors": errors,
        "is_valid": len(errors) == 0
    }

```

> 노드의 특성을 이해하고 적절한 상황에서 올바른 패턴을 선택하는 것이 성공적인 애플리케이션 개발을 하자!


### RunnableConfig 활용

```python
from langchain_core.runnables import RunnableConfig

def configurable_node(state: State, config: RunnableConfig) -> Dict[str, Any]:
    """
    구성 가능한 노드
    런타임에 동작을 조정할 수 있음

    Args:
        state: 현재 상태
        config: 런타임 구성
    """
    # 구성에서 값 가져오기
    model_name = config.get("configurable", {}).get("model", "default")
    temperature = config.get("configurable", {}).get("temperature", 0.7)
    max_retries = config.get("configurable", {}).get("max_retries", 3)

    print(f"Using model: {model_name}, temperature: {temperature}")

    # 구성에 따른 처리
    result = None
    for attempt in range(max_retries):
        try:
            result = process_with_model(
                state["input"],
                model=model_name,
                temperature=temperature
            )
            break
        except Exception as e:
            print(f"Attempt {attempt + 1} failed: {e}")
            if attempt == max_retries - 1:
                result = "Failed after all retries"

    return {
        "output": result,
        "config_used": {
            "model": model_name,
            "temperature": temperature,
            "retries": max_retries
        }
    }

def process_with_model(input_data, model, temperature):
    """모델을 사용한 처리 (시뮬레이션)"""
    return f"Processed with {model} at temperature {temperature}: {input_data}"
```

## 노드 구성의 고급 패턴 유형


### 1. 클래스 기반 노드
- 노드가 내부 상태를 유지해야 하거나, 복잡한 로직을 캡슐화해야 하거나, 여러 메서드를 통해 기능을 분리해야 할 때 특히 유용
- 클래스 기반 노드는 생성자를 통해 초기 설정을 받고, __call__ 메서드를 구현하여 호출 가능한 객체로 만들어짐
- 캐싱, 통계 수집, 성능 모니터링 등의 기능을 노드 내부에서 자체적으로 관리할 수 있게 해줌

```python
class DataProcessorNode:
    """
    클래스 기반 노드
    상태를 가지고 복잡한 로직을 구현할 때 유용
    """

    def __init__(self, processor_type: str = "standard"):
        self.processor_type = processor_type
        self.processing_count = 0
        self.cache = {}

    def __call__(self, state: State) -> Dict[str, Any]:
        """
        노드 실행 메서드
        클래스 인스턴스를 호출 가능하게 만듦
        """
        input_data = state["input"]

        # 캐시 확인
        cache_key = f"{self.processor_type}:{input_data}"
        if cache_key in self.cache:
            print(f"Cache hit for {cache_key}")
            return {"output": self.cache[cache_key], "from_cache": True}

        # 처리 수행
        if self.processor_type == "standard":
            result = self._standard_process(input_data)
        elif self.processor_type == "advanced":
            result = self._advanced_process(input_data)
        else:
            result = self._default_process(input_data)

        # 통계 업데이트
        self.processing_count += 1

        # 캐시 저장
        self.cache[cache_key] = result

        return {
            "output": result,
            "processor_type": self.processor_type,
            "total_processed": self.processing_count,
            "from_cache": False
        }

    def _standard_process(self, data):
        return f"Standard processed: {data}"

    def _advanced_process(self, data):
        return f"Advanced processed: {data}"

    def _default_process(self, data):
        return f"Default processed: {data}"

# 사용 예시
processor = DataProcessorNode(processor_type="advanced")
graph.add_node("processor", processor)

```

### 1. 데코레이터 패턴 노드
- 기존 노드 함수에 추가 기능을 동적으로 부여하는 강력한 패턴
- 함수형 프로그래밍의 고차 함수 개념을 활용하여, 원본 노드 로직을 수정하지 않고도 새로운 기능을 추가할 수 있게 해
- 타이밍 측정, 에러 처리, 로깅, 캐싱, 권한 검사 등의 횡단 관심사(cross-cutting concerns)를 깔끔하게 분리
> 활용 가능성이 매우 높음!

- **관심사의 분리**와 **조합 가능성** :  비즈니스 로직과 인프라 관심사를 명확히 분리하여 코드의 의도를 더욱 명확하게 표현할 수 있으며, 여러 데코레이터를 조합하여 복합적인 기능을 구현

```python
from functools import wraps
import time

def timing_decorator(func):
    """노드 실행 시간 측정 데코레이터"""
    @wraps(func)
    def wrapper(state):
        start_time = time.time()
        result = func(state)
        execution_time = time.time() - start_time

        # 실행 시간 추가
        if isinstance(result, dict):
            result["execution_time"] = execution_time

        print(f"{func.__name__} executed in {execution_time:.3f} seconds")
        return result

    return wrapper

def error_handling_decorator(func):
    """에러 처리 데코레이터"""
    @wraps(func)
    def wrapper(state):
        try:
            return func(state)
        except Exception as e:
            print(f"Error in {func.__name__}: {e}")
            return {
                "error": str(e),
                "error_node": func.__name__,
                "status": "failed"
            }

    return wrapper

@timing_decorator
@error_handling_decorator
def decorated_node(state: State) -> Dict[str, Any]:
    """
    데코레이터가 적용된 노드
    자동으로 시간 측정과 에러 처리가 됨
    """
    # 의도적으로 느린 작업
    time.sleep(0.1)

    # 비즈니스 로직
    result = state["input"].upper() if isinstance(state["input"], str) else str(state["input"])

    return {"output": result}

```

### 1. 팩토리 패턴 노드
- 팩토리 패턴 노드는 런타임에 다양한 타입의 노드를 동적으로 생성하는 패턴
- 이는 설정이나 조건에 따라 다른 동작을 하는 노드들을 일관된 인터페이스로 생성
- 팩토리 함수는 노드 타입과 매개변수를 받아 해당하는 노드 함수를 생성하고 반환합니다. 이를 통해 코드 중복을 줄이고 노드 생성 로직을 중앙화
- **유연성과 확장성** : 새로운 노드 타입을 추가할 때 기존 코드를 수정하지 않고 팩토리 함수만 확장하면 되며, 설정 파일이나 사용자 입력에 따라 동적으로 그래프 구조를 구성, 비슷한 기능을 하는 노드들의 공통 패턴을 추상화하여 재사용

```python
def create_processing_node(node_type: str, **kwargs):
    """
    노드 팩토리 함수
    다양한 타입의 노드를 동적으로 생성
    """

    if node_type == "transformer":
        def transformer_node(state: State) -> Dict[str, Any]:
            transform_func = kwargs.get("transform_func", lambda x: x)
            input_field = kwargs.get("input_field", "input")
            output_field = kwargs.get("output_field", "output")

            transformed = transform_func(state[input_field])
            return {output_field: transformed}

        return transformer_node

    elif node_type == "filter":
        def filter_node(state: State) -> Dict[str, Any]:
            filter_func = kwargs.get("filter_func", lambda x: True)
            items_field = kwargs.get("items_field", "items")

            filtered = [item for item in state[items_field] if filter_func(item)]
            return {items_field: filtered}

        return filter_node

    elif node_type == "aggregator":
        def aggregator_node(state: State) -> Dict[str, Any]:
            agg_func = kwargs.get("agg_func", sum)
            values_field = kwargs.get("values_field", "values")
            result_field = kwargs.get("result_field", "result")

            aggregated = agg_func(state[values_field])
            return {result_field: aggregated}

        return aggregator_node

    else:
        raise ValueError(f"Unknown node type: {node_type}")

# 팩토리로 노드 생성
uppercase_node = create_processing_node(
    "transformer",
    transform_func=lambda x: x.upper(),
    input_field="text",
    output_field="uppercase_text"
)

positive_filter = create_processing_node(
    "filter",
    filter_func=lambda x: x > 0,
    items_field="numbers"
)

sum_aggregator = create_processing_node(
    "aggregator",
    agg_func=sum,
    values_field="scores",
    result_field="total_score"
)

# 그래프에 추가
graph.add_node("uppercase", uppercase_node)
graph.add_node("filter_positive", positive_filter)
graph.add_node("calculate_sum", sum_aggregator)

```


-----------

# 엣지(Edge)
- 실행 순서 정의 : LangGraph에서 노드 간의 연결을 나타낸다 (**단방향**)
- 흐름 제어 :그래프의 실행 흐름을 결정하는 중요한 요소
- 상태 전달 :엣지를 통해 한 노드에서 다음 노드로 상태가 전달
- 병렬 실행: 여러 엣지가 동시에 활성화 가능
> 조건부 엣지를 사용하여 특정 조건에 따라 다른 노드로 이동하거나, 루프를 만들어 반복적인 작업을 수행할 수 있다

## 엣지 타입 개요

```python
# 1. 일반 엣지 (Normal Edge)
graph.add_edge("node_a", "node_b")

# 2. 시작 엣지 (Start Edge)
graph.add_edge(START, "first_node")

# 3. 종료 엣지 (End Edge)
graph.add_edge("last_node", END)

# 4. 조건부 엣지 (Conditional Edge)
graph.add_conditional_edges(
    "decision_node",
    routing_function,
    {
        "option_a": "node_a",
        "option_b": "node_b"
    }
)
```

### 조건부 엣지 예제

- 조건부 엣지의 핵심은 `**라우팅 함수**`. 이 함수는 현재 상태를 분석하여 다음에 실행할 노드를 결정하는 로직을 담고 있다. Literal 타입을 사용하여 가능한 경로들을 명시적으로 정의함으로써 타입 안전성을 보장. 라우팅 함수는 단순한 값 비교부터 복잡한 알고리즘까지 다양한 형태로 구현될 수 있음
- `Literal` : 변수가 가질 수 있는 값의 범위를 한정시킴. 조건문을 쓰지 않아도 변수의 범위를 명시적으로 정해줄 수 있음. 예제에서는 `high`, `medium`, `low`만 나오도록 했다


```python
from typing import Literal

class ControlFlowState(TypedDict):
    value: int
    path_taken: str
    result: str

def evaluate(state: ControlFlowState) -> dict:
    """값을 평가하는 노드"""
    value = state["value"]

    if value > 100:
        path = "high"
    elif value > 50:
        path = "medium"
    else:
        path = "low"

    return {
        "path_taken": path,
        "result": f"Value {value} is {path}"
    }

def handle_high(state: ControlFlowState) -> dict:
    """높은 값 처리"""
    return {"result": f"HIGH: Special handling for {state['value']}"}

def handle_medium(state: ControlFlowState) -> dict:
    """중간 값 처리"""
    return {"result": f"MEDIUM: Standard handling for {state['value']}"}

def handle_low(state: ControlFlowState) -> dict:
    """낮은 값 처리"""
    return {"result": f"LOW: Basic handling for {state['value']}"}

# 라우팅 함수
def route_by_value(state: ControlFlowState) -> Literal["high", "medium", "low"]:
    """상태에 따라 경로 결정"""
    return state["path_taken"]

# 그래프 구성
control_graph = StateGraph(ControlFlowState)
control_graph.add_node("evaluate", evaluate)
control_graph.add_node("handle_high", handle_high)
control_graph.add_node("handle_medium", handle_medium)
control_graph.add_node("handle_low", handle_low)

# 조건부 엣지로 흐름 제어
control_graph.add_edge(START, "evaluate")
control_graph.add_conditional_edges(
    "evaluate",
    route_by_value,
    {
        "high": "handle_high",
        "medium": "handle_medium",
        "low": "handle_low"
    }
)
control_graph.add_edge("handle_high", END)
control_graph.add_edge("handle_medium", END)
control_graph.add_edge("handle_low", END)
```

### 복잡한 조건부 엣지

```python
from typing import Union, List

class ComplexRoutingState(TypedDict):
    priority: int
    data_size: int
    processing_mode: str
    routes_taken: list

def initial_assessment(state: ComplexRoutingState) -> dict:
    """초기 평가 및 라우팅 준비"""
    # 복합 조건 평가
    if state["priority"] >= 8 and state["data_size"] < 1000:
        mode = "express"
    elif state["priority"] >= 5 and state["data_size"] < 10000:
        mode = "standard"
    elif state["data_size"] > 100000:
        mode = "batch"
    else:
        mode = "economy"

    return {
        "processing_mode": mode,
        "routes_taken": ["assessment"]
    }

def express_processing(state: ComplexRoutingState) -> dict:
    """고속 처리"""
    return {
        "routes_taken": state["routes_taken"] + ["express"],
        "processing_mode": "express_complete"
    }

def standard_processing(state: ComplexRoutingState) -> dict:
    """표준 처리"""
    return {
        "routes_taken": state["routes_taken"] + ["standard"],
        "processing_mode": "standard_complete"
    }

def batch_processing(state: ComplexRoutingState) -> dict:
    """배치 처리"""
    return {
        "routes_taken": state["routes_taken"] + ["batch"],
        "processing_mode": "batch_complete"
    }

def economy_processing(state: ComplexRoutingState) -> dict:
    """경제 처리"""
    return {
        "routes_taken": state["routes_taken"] + ["economy"],
        "processing_mode": "economy_complete"
    }

# 복잡한 라우팅 로직
def complex_router(state: ComplexRoutingState) -> Union[str, List[str]]:
    """
    복잡한 라우팅 로직
    단일 노드 또는 여러 노드로 라우팅 가능
    """
    mode = state["processing_mode"]

    # 단일 라우팅
    if mode in ["express", "standard", "batch", "economy"]:
        return mode

    # 다중 라우팅 (병렬 실행)
    if state["priority"] == 10:
        return ["express", "standard"]  # 두 경로 모두 실행

    # 기본값
    return "economy"

# 복잡한 라우팅 그래프
complex_graph = StateGraph(ComplexRoutingState)
complex_graph.add_node("assessment", initial_assessment)
complex_graph.add_node("express", express_processing)
complex_graph.add_node("standard", standard_processing)
complex_graph.add_node("batch", batch_processing)
complex_graph.add_node("economy", economy_processing)

complex_graph.add_edge(START, "assessment")
complex_graph.add_conditional_edges(
    "assessment",
    complex_router,
    {
        "express": "express",
        "standard": "standard",
        "batch": "batch",
        "economy": "economy"
    }
)
# 모든 처리 노드는 종료로
for node in ["express", "standard", "batch", "economy"]:
    complex_graph.add_edge(node, END)

```

## Command !
- Command는 LangGraph에서 "다음에 어디로 갈지"와 "상태를 어떻게 바꿀지"를 한 번에 결정할 수 있는 혁신적인 기능으로, 기존 조건부 엣지의 한계를 뛰어넘어 더욱 유연한 워크플로우 제어를 가능하게 함
- 전통적인 방식에서는 라우팅 결정과 상태 업데이트가 별도의 단계로 분리되어 있어 중간 상태의 불일치나 복잡한 동기화 문제가 발생
- Command는 이 두 작업을 하나의 원자적 연산으로 통합하여 데이터 일관성을 보장하고 시스템의 안정성을 크게 향상

##### Command의 핵심 기능

- `goto`: 다음에 실행할 노드 지정
- `update`: 상태 업데이

```python
from typing import Literal
from langgraph.graph import StateGraph, START, END
from langgraph.types import Command
from typing import TypedDict

class OrderState(TypedDict):
    customer_name: str
    item: str
    quantity: int
    price: float
    status: str
    messages: list

def check_inventory(state: OrderState) -> Command[Literal["process_payment", "out_of_stock", END]]:
    """재고 확인 후 다음 단계 결정"""
    item = state["item"]
    quantity = state["quantity"]

    # 간단한 재고 확인 (실제로는 DB 조회)
    available_stock = {"사과": 10, "바나나": 5, "오렌지": 0}
    stock = available_stock.get(item, 0)

    if stock >= quantity:
        # 재고 충분 - 결제 처리로 이동
        return Command(
            goto="process_payment",
            update={
                "status": "재고 확인 완료",
                "messages": state["messages"] + [f"{item} {quantity}개 재고 확인됨"]
            }
        )
    else:
        # 재고 부족 - 품절 처리로 이동
        return Command(
            goto="out_of_stock",
            update={
                "status": "재고 부족",
                "messages": state["messages"] + [f"{item} 재고 부족 (요청: {quantity}개, 보유: {stock}개)"]
            }
        )

def process_payment(state: OrderState) -> Command[Literal["send_confirmation", END]]:
    """결제 처리"""
    total_price = state["quantity"] * state["price"]

    return Command(
        goto="send_confirmation",
        update={
            "status": "결제 완료",
            "messages": state["messages"] + [f"결제 완료: {total_price}원"]
        }
    )

def out_of_stock(state: OrderState) -> Command[Literal[END]]:
    """품절 처리"""
    return Command(
        goto=END,
        update={
            "status": "주문 취소됨",
            "messages": state["messages"] + ["죄송합니다. 품절로 인해 주문이 취소되었습니다."]
        }
    )

def send_confirmation(state: OrderState) -> Command[Literal[END]]:
    """주문 확인 메시지 발송"""
    customer = state["customer_name"]

    return Command(
        goto=END,
        update={
            "status": "주문 완료",
            "messages": state["messages"] + [f"{customer}님께 주문 확인 메시지를 발송했습니다."]
        }
    )

# 쇼핑몰 주문 처리 그래프
order_graph = StateGraph(OrderState)
order_graph.add_node("check_inventory", check_inventory)
order_graph.add_node("process_payment", process_payment)
order_graph.add_node("out_of_stock", out_of_stock)
order_graph.add_node("send_confirmation", send_confirmation)

order_graph.add_edge(START, "check_inventory")
order_app = order_graph.compile()

```

- `Command(goto="process_payment", update={...})`로 "결제 처리로 가면서 동시에 상태 메시지 업데이트"를 한 번에 수행
- 각 단계마다 사용자에게 보여줄 메시지를 업데이트하여 진행 상황을 추적할 수 있음


## 조건부 엣지 vs Command 비교

```python
class StudentState(TypedDict):
    name: str
    score: int
    grade: str
    feedback: str
    retry_count: int

# 조건부 엣지 방식
def evaluate_score_traditional(state: StudentState) -> dict:
    """전통적인 방식 - 점수만 평가"""
    score = state["score"]

    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    else:
        grade = "F"

    return {"grade": grade}

def route_by_grade(state: StudentState) -> Literal["excellent", "good", "average", "need_help"]:
    """조건부 엣지용 라우터"""
    grade = state["grade"]
    if grade == "A":
        return "excellent"
    elif grade == "B":
        return "good"
    elif grade == "C":
        return "average"
    else:
        return "need_help"

# Command 방식
def evaluate_score_smart(state: StudentState) -> Command[Literal["excellent", "good", "average", "need_help", END]]:
    """Command 방식 - 평가와 동시에 피드백까지 생성"""
    score = state["score"]
    name = state["name"]
    retry_count = state.get("retry_count", 0)

    if score >= 90:
        return Command(
            goto="excellent",
            update={
                "grade": "A",
                "feedback": f"{name}님, 훌륭합니다! {score}점은 정말 대단해요!",
                "retry_count": 0  # 성공하면 재시도 카운트 리셋
            }
        )
    elif score >= 80:
        return Command(
            goto="good",
            update={
                "grade": "B",
                "feedback": f"{name}님, 잘했어요! {score}점이네요.",
                "retry_count": 0
            }
        )
    elif score >= 70:
        return Command(
            goto="average",
            update={
                "grade": "C",
                "feedback": f"{name}님, 괜찮아요. {score}점입니다.",
                "retry_count": retry_count
            }
        )
    else:
        # F학점이면서 재시도가 3번 미만이면 재도전 기회 제공
        if retry_count < 3:
            return Command(
                goto="need_help",
                update={
                    "grade": "F",
                    "feedback": f"{name}님, 다시 도전해보세요! (재시도 {retry_count + 1}/3)",
                    "retry_count": retry_count + 1
                }
            )
        else:
            return Command(
                goto=END,
                update={
                    "grade": "F",
                    "feedback": f"{name}님, 추가 도움이 필요해 보입니다. 선생님과 상담하세요.",
                    "retry_count": retry_count
                }
            )

def excellent_handler(state: StudentState) -> dict:
    """우수 학생 처리"""
    return {"feedback": state["feedback"] + " 상장을 받으세요!"}

def need_help_handler(state: StudentState) -> Command[Literal["evaluate_score_smart", END]]:
    """도움이 필요한 학생 처리"""
    retry_count = state["retry_count"]

    if retry_count < 3:
        return Command(
            goto="evaluate_score_smart",
            update={
                "score": state["score"] + 10,  # 도움을 받아 점수 향상
                "feedback": state["feedback"] + " 추가 공부 후 재시험!"
            }
        )
    else:
        return Command(goto=END, update={})

```

- 조건부 엣지 방식: 단계가 나뉘어져 있어 단순하지만, 여러 함수를 거쳐야 합니다.
- Command 방식: 평가와 피드백 생성, 재시도 로직을 한 번에 처리할 수 있어 더 효율적입니다.

## 언제 Command를 사용할까?
#### Command를 사용하면 좋은 경우:
- 다음 단계로 가면서 동시에 여러 상태를 업데이트해야 할 때
- 재시도나 복구 로직이 복잡한 경우
- 동적으로 조건을 판단하여 다른 경로로 보내야 할 때
- 비즈니스 로직이 복잡하고 여러 요소를 동시에 고려해야 할 때

#### 조건부 엣지를 사용하면 좋은 경우:

- 간단한 분기만 필요한 경우
- 라우팅 로직과 비즈니스 로직을 명확히 분리하고 싶은 경우
- 여러 노드로 병렬 실행이 필요한 경우

-------------------------


# 그래프 컴파일 및 실행

### 주요 과정 요약
- 상태 기반 계산: LangGraph는 상태를 중심으로 동작한다. 각 노드는 현재 상태를 입력으로 받아 새로운 상태를 출력한다.

- 그래프 구조: 노드와 엣지로 구성된 그래프 구조를 통해 복잡한 워크플로우를 모델링할 수 있다.

- 컴파일 과정: 컴파일은 정의된 그래프를 효율적으로 실행할 수 있는 형태로 변환. 이 과정에서 그래프의 일관성 검사도 이루어 짐.

- 실행 흐름: 그래프 실행은 초기 상태에서 시작하여 정의된 노드들을 순차적으로 처리하며, 각 노드는 상태를 업데이트.


## 1. 동기 실행 (invoke)

### 1.1 기본 실행

```python
result = app.invoke({
    "input_data": "Hello LangGraph",
    "processing_stage": "initial",
})
print(f"최종 상태: {result}")
print(f"처리 단계: {result['processing_stage']}")
print(f"결과: {result['results']}")

```

### 1.2 매개변수 활용
```python
config = {
    "configurable": {
        "model_name": "gpt-4",        # 사용할 LLM 모델 지정
        "temperature": 0.7,           # 모델의 창의성 수준 조절
        "thread_id": "user_123"       # 세션 식별자
    }
}
result_with_config = app.invoke(
    {"counter": 0, "messages": []},
    config=config
)
```

### 1.3 재귀 제한 설정
```python
result_with_limit = app.invoke(
    {"counter": 0},
    {"recursion_limit": 10}  # 최대 10회 슈퍼스텝으로 제한
)
```


## 2. 스트리밍 실행(stream)

### 2.1 기본 스트리밍

```python
for chunk in app.stream({"counter": 0, "messages": []}):
    print(f"청크: {chunk}")
    # 각 노드 실행 완료 시마다 결과 수신
```

### 2.2 스트림 모드별 관찰 방식

```python
for state in app.stream(
    {"counter": 0, "messages": []},
    stream_mode="values"
):
    print(f"현재 상태: {state}")


for update in app.stream(
    {"counter": 0, "messages": []},
    stream_mode="updates"
):
    print(f"업데이트: {update}")
```
`stream_mode="values"
- `stream_mode="values"`는 각 노드 실행 후의 전체 그래프 상태를 반환 
- 상태의 완전한 스냅샷을 제공하여 디버깅과 모니터링에 적합 
- 각 단계에서 그래프의 전체적인 변화를 추적할 수 있다.
`stream_mode="updates"
- `stream_mode="updates"`는 각 노드가 상태에 추가한 변경사항만을 반환
- 네트워크 대역폭을 절약하고 처리 오버헤드를 최소화
- 차분 업데이트 방식으로 효율적인 상태 동기화를 지원

## 3. 비동기 실행: 동시성 구현

### 3.1 비동기 노드 정의
```python
import asyncio

async def async_execution():
    """비동기 그래프 실행 데모"""

    # 비동기 노드 정의
    async def async_node(state: MyState) -> dict:
        await asyncio.sleep(0.1)  # I/O 작업 시뮬레이션
        return {"counter": state["counter"] + 1}

    # 그래프 구성
    async_graph = StateGraph(MyState)
    async_graph.add_node("async_node", async_node)
    async_graph.add_edge(START, "async_node")
    async_graph.add_edge("async_node", END)

    # 컴파일
    async_app = async_graph.compile()
```

- `async def`로 정의된 노드는 코루틴 객체를 반환하여 비동기 실행을 지원
- `await asyncio.sleep(0.1)`은 실제 I/O 작업을 대체하는 시뮬레이션으로, 이 시간 동안 다른 작업이 실행될 수 있다
- 비동기 노드는 동기 노드와 동일한 인터페이스를 유지하여 호환성을 보장

### 3.2 단일 비동기 실행

```python
    # 비동기 실행
    result = await async_app.ainvoke({"counter": 0})
    print(f"비동기 실행 결과: {result}")
```

- `ainvoke()`는 `invoke()`의 비동기 버전으로 코루틴을 반환
- `await` 키워드는 현재 코루틴을 일시 중단하지만 이벤트 루프는 계속 실행
- 단일 스레드에서 협력적 멀티태스킹을 통해 높은 동시성을 달성

### 3.3 병렬 실행
```python
    # 다중 그래프 병렬 실행
    results = await asyncio.gather(
        async_app.ainvoke({"counter": 0}),
        async_app.ainvoke({"counter": 10}),
        async_app.ainvoke({"counter": 20})
    )
    print(f"병렬 실행 결과: {results}")

# 실행
asyncio.run(async_execution())
```

- `asyncio.gather()`는 여러 코루틴을 동시에 실행하여 전체 처리 시간을 단축
- 각 `ainvoke()` 호출은 독립적인 상태를 가지므로 서로 간섭하지 않는다
- 결과는 입력 순서대로 반환되지만, 실제 완료 순서는 각 작업의 처리 시간에 따라 달라집니다.
- `asyncio.run()`은 이벤트 루프를 생성하고 관리하는 진입점


## 4. 실행 방법별 특성 비교
### 4.1 성능 특성
- invoke: 순차 실행으로 예측 가능한 성능, 단순한 디버깅
- stream: 실시간 응답성 확보, 약간의 오버헤드 발생
- async: I/O 집약적 작업에서 뛰어난 처리량, 복잡한 에러 처리 필요
### 4.2 메모리 사용 패턴
- invoke: 전체 상태를 메모리에 보관하는 버퍼링 방식
- stream: 부분적 상태만 유지하는 효율적 메모리 사용
- async: 코루틴 스택 최적화를 통한 낮은 메모리 오버헤드
## 5. 적용 시나리오별 권장사항
### 5.1 실행 방법 선택 기준
#### invoke 권장 사용 사례:

- 배치 처리 시스템의 완전한 결과 처리
- 단순한 API 엔드포인트의 요청-응답 패턴
- 개발 및 테스트 환경에서의 디버깅 작업

#### stream 권장 사용 사례:

- 웹 인터페이스의 실시간 사용자 피드백
- 장시간 실행 작업의 진행 상황 모니터링
- 대화형 AI 시스템의 점진적 응답 생성

#### async 권장 사용 사례:

- 높은 동시성이 요구되는 서버 환경
- 외부 API 호출이 많은 I/O 집약적 워크플로우
- 마이크로서비스 아키텍처의 비동기 통신


























-------------------------
참고 사이트 : [Langgraph 가이드북](https://wikidocs.net/book/16723)
-------------------------