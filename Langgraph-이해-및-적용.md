# Langgraph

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

2. ****


****
****
****
****





















