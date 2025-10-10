# Code Convention

## ☑️ 코드 포맷팅 도구

### 1. Black Formatter

코드 정렬과 포맷은 **Black Formatter**를 사용합니다.

모든 팀원이 동일한 포맷 기준을 적용해 일관된 스타일을 유지합니다.

```bash
# black 설치
pip install black

# black 실행
black {file or folder name}

# 주요 옵션
-l : 한 라인에 최대 글자 수 지정 (기본 88)
--diff : 파일을 변경하지 않고 변경 내용을 콘솔에 출력
--color : diff 출력에 색상 추가

# 예시
black . -l 80 --diff --color
```

**VSCode 자동 포맷 설정 예시**

```json
{
  "editor.formatOnSave": true,
  "python.formatting.provider": "black"
}
```

---

### 2. isort

`isort`를 사용해 import 구문을 자동 정렬합니다.

import 순서를 통일해 가독성을 높입니다.

```bash
# isort 설치
pip install isort

# 단일 파일 정렬
isort {file_name}.py

# 전체 프로젝트 정렬
isort .
```

**Black + isort 통합 실행 순서 (권장)**

```bash
isort .
black .
```

> isort가 import를 정리한 뒤 black이 전체 코드 포맷팅을 수행하도록 합니다.
> 

---

## ☑️ 기본 스타일 규칙 (Python 중심)

### 문자열

문자열은 **쌍따옴표("")** 를 사용합니다.

```python
name = "Baek"
```

### 연산자 공백

연산자 사이에는 공백을 추가하여 가독성을 높입니다.

```python
# Bad
a+b+c

# Good
a + b + c
```

### 한 줄에는 한 문장만 작성

```python
# Bad
if x > 0: print("Positive")

# Good
if x > 0:
    print("Positive")
```

### 주석

주석은 설명하려는 코드 블록과 들여쓰기를 맞춥니다.

```python
def process_data():
    # 데이터 로딩
    load_data()
    # 전처리 수행
    preprocess()
```

### 콤마 뒤 공백

```python
# Bad
arr = [1,2,3,4]

# Good
arr = [1, 2, 3, 4]
```

### 네이밍 규칙

- 함수명, 변수명: **snake_case**
- 클래스명: **PascalCase**

```python
def calculate_average():
    total_score = 0

class UserProfile:
    ...
```

### 라인 길이

한 줄은 **80자 이하**로 작성합니다.

필요할 경우 괄호나 백슬래시(`\`)로 줄을 나눕니다.

### Docstring

함수 및 클래스에는 **Docstring**을 작성하여 코드의 목적을 명확히 합니다.

```python
def calculate_total(price, tax):
    """
    총 금액 계산 함수

    Args:
        price (int): 상품 가격
        tax (float): 세율

    Returns:
        float: 세금이 포함된 총 금액
    """
    return price * (1 + tax)
```

---

## ☑️ 코드 컨벤션이 필요한 이유

- 팀원 간 코드 스타일을 통일하여 **가독성과 협업 효율**을 높인다.
- 자동 포맷팅 도구를 통해 **불필요한 스타일 충돌을 방지**한다.
- “프로젝트에서 직접 코드 컨벤션을 만들고 지켰다”는 것은 **협업 역량을 보여주는 좋은 근거**가 된다.

---

## 📚 참고 자료

- [VSCODE에서 Black Formatter 사용하기](https://soypablo.tistory.com/entry/VSCODE%EC%97%90%EC%84%9C-Black-formatter%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0)
- [Python:) Black으로 코드 스타일 자동화](https://velog.io/@gyuseok-dev/Python.-Black-the-Code-Formatter)
- [isort: 파이썬 import 문 자동 정렬](https://wikidocs.net/236791)
- [PEP8 공식 문서](https://peps.python.org/pep-0008/)

---

## ☑️ 요약 표

| 항목 | 규칙 |
| --- | --- |
| **Formatter** | Black 사용 |
| **Import 정렬** | isort 사용 |
| **문자열** | 쌍따옴표("") 사용 |
| **이름 규칙** | 함수·변수: snake_case / 클래스: PascalCase |
| **공백 규칙** | 연산자, 콤마 뒤 공백 추가 |
| **라인 길이** | 80자 이하 권장 |
| **주석** | 들여쓰기 맞춤, Docstring 사용 |
| **포맷 실행 순서** | `isort → black` |

---