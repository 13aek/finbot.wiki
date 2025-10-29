# Black Formatter & isort 사용 이유와 기능
## ✅ 1. Black Formatter란?

> Black은 Python 공식 스타일 가이드(PEP8) 에 따라
> 
> 
> 코드를 자동으로 정리해주는 **자동 포매터(formatter)** 도구입니다.
> 

---

### 주요 기능

| 기능 | 설명 | 예시 |
| --- | --- | --- |
| **코드 자동 정렬** | 들여쓰기, 공백, 괄호 등을 자동으로 정리 | `if( a==b):print("ok")` → `if a == b:\n    print("ok")` |
| **라인 길이 조정** | 한 줄의 글자 수를 제한 (`--line-length`) | 너무 긴 코드를 자동 줄바꿈 |
| **불필요한 공백/세미콜론 제거** | 문법적으로 불필요한 요소를 자동 삭제 | `x = 3;` → `x = 3` |
| **문자열 통일** | 따옴표(`'` → `"`) 자동 변환 (옵션 설정 가능) | `'hello'` → `"hello"` |

---

### 왜 써야 할까?

1. **개인 스타일 차이를 없앰**
    - 누군가는 `'`를 쓰고, 누군가는 `"`를 쓰면 코드리뷰 때 불필요한 차이만 생김.
    - Black이 자동으로 통일시켜줌.
2. **코드 리뷰 집중도 향상**
    - “띄어쓰기 맞춤” 같은 피드백 대신, **로직 자체**에 집중할 수 있음.
3. **시간 절약**
    - 일일이 포맷 맞출 필요 없이, `black .` 한 번으로 전체 정리 가능.
4. **PEP8(파이썬 공식 스타일 가이드) 완벽 준수**
    - 스타일 논쟁을 없애고, 깔끔하고 예측 가능한 코드로 유지 가능.

---

### 한 줄 요약

> Black은 “스타일 논쟁을 없애주는 자동 코드 미용사”입니다.
> 
> 
> → “개인 스타일” 대신 “팀 스타일”로 통일시켜줍니다.
> 

---

## ✅ 2. isort란?

> isort는 import 구문을 자동 정렬해주는 Python 도구입니다.
> 
> 
> “import 순서가 뒤죽박죽인 코드”를 정리해주는 역할을 합니다.
> 

---

### 주요 기능

| 기능 | 설명 | 예시 |
| --- | --- | --- |
| **import 정렬** | 알파벳 순서 및 그룹별 정렬 | `import os, sys` → `import os\nimport sys` |
| **그룹별 분리** | 표준 라이브러리 / 외부 라이브러리 / 내부 모듈을 구분 | `import os`(표준), `import numpy`(외부), `from app import models`(내부) |
| **중복 import 제거** | 동일 모듈이 여러 번 import된 경우 자동 제거 | `import os; import os` → `import os` |
| **Black과 호환 가능** | Black과 함께 사용해도 포맷 충돌 없음 | `isort → black` 순으로 실행 |

---

### 왜 써야 할까?

1. **import 순서 통일**
    - 팀원마다 import 순서가 다르면 충돌이 발생하기 쉬움.
    - isort는 자동으로 정렬해주어 merge conflict 감소.
2. **코드 가독성 향상**
    - 어떤 라이브러리를 사용하는지 한눈에 보기 쉬워짐.
    - 예: 상단의 표준 라이브러리 / 외부 패키지 / 내부 모듈이 깔끔히 구분됨.
3. **자동화와 궁합 좋음**
    - CI 단계에서 “isort 안 지켜지면 실패” 같은 체크도 쉽게 추가 가능.

---

### 예시

```python
# Before
import pandas as pd
import os
import mymodule
import sys
from django.db import models

# After (isort 실행)
import os
import sys

import pandas as pd
from django.db import models

import mymodule
```

---

### 한 줄 요약

> isort는 “import 문을 자동 정렬하고 깔끔하게 분류해주는 도우미”입니다.
> 
> 
> → “어디서 온 코드인지” 한눈에 보이게 해줍니다.
> 

---

## Black vs isort 비교 정리

| 구분 | Black | isort |
| --- | --- | --- |
| **기능** | 코드 전체 포맷팅 | import 문 자동 정렬 |
| **주요 영역** | 들여쓰기, 괄호, 공백, 따옴표 | import 순서, 그룹 정리 |
| **PEP8 준수 여부** | 완전 준수 | import 관련 규칙 준수 |
| **실행 순서** | 2번째 (`isort → black`) | 1번째 (`isort → black`) |
| **팀에 미치는 효과** | 코드 스타일 통일 | import 구조 통일 |

---

## 함께 사용하면 좋은 이유

- **isort → black** 순서로 실행하면
    
    → import 문 정리 → 전체 포맷 정리까지 한 번에 끝남
    
- 둘 다 **자동화 가능**:
    - VSCode에서 저장 시 자동 실행
    - 또는 GitHub Actions / pre-commit hook으로 적용 가능

---