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
--------------------------


# 상태 그래프(`StateGraph`) 동작 방식


<img width="816" height="570" alt="image" src="https://github.com/user-attachments/assets/a213b352-7632-4d2b-b1f7-ede5600b2266" />

`상태 업데이트` --> `엣지를 통한 전송` --> `노드 작업 수행` --> 의 반복  













