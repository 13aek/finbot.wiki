## ✅ **1. 브랜치 전략 (Branch Strategy)**

### 브랜치 네이밍 규칙 (Branch Naming Convention)

> 모든 브랜치는 다음 규칙에 따라 생성합니다.  
> **`[브랜치타입]/[이슈번호]-[작업내용]`**  
> 예시: `feature/12-login`, `fix/34-login-bug`

---

### 브랜치 종류별 가이드

| 브랜치 이름 | 용도 | 설명 | 예시 |
|--------------|------|------|------|
| `master` | 배포용 | 완성된 코드만 들어가는 메인 브랜치. 배포 시점마다 업데이트됨. | `master` |
| `develop` | 개발용 | 각자 작업이 합쳐지는 통합 브랜치. 기능 테스트 후 master로 병합. | `develop` |
| `feature/이슈번호-기능명` | 기능 개발용 | 새로운 기능 추가나 기능 단위 작업용 브랜치. | `feature/12-login`, `feature/18-dashboard` |
| `fix/이슈번호-버그명` | 버그 수정용 | 기존 기능의 오류를 수정하는 브랜치. | `fix/25-login-error`, `fix/31-api-bug` |
| `refactor/이슈번호-대상명` | 리팩토링용 | 코드 구조나 로직을 개선하는 브랜치 (기능 변화 없음). | `refactor/27-auth-logic`, `refactor/42-service-layer` |
| `docs/이슈번호-문서명` | 문서 수정용 | README, 위키, 컨벤션 등 문서 관련 변경 작업. | `docs/10-readme`, `docs/19-convention` |
| `style/이슈번호-대상명` | 스타일 변경용 | 코드 포맷팅, 공백, 세미콜론 등 기능과 무관한 스타일 변경. | `style/22-black-format`, `style/29-indent` |
| `test/이슈번호-테스트명` | 테스트용 | 유닛테스트, 통합테스트 추가 및 수정용 브랜치. | `test/17-user-api`, `test/23-ai-model` |
| `hotfix/이슈번호-긴급수정명` | 긴급 수정용 | 배포 후 발생한 심각한 오류나 긴급 수정 작업. | `hotfix/30-deploy-bug`, `hotfix/33-api-crash` |

---

### 브랜치 생성 예시

```bash
# 기능 개발 (로그인)
git checkout -b feature/12-login

# 버그 수정 (API 응답 오류)
git checkout -b fix/25-api-response

# 리팩토링 (인증 모듈)
git checkout -b refactor/27-auth

# 문서 수정 (README)
git checkout -b docs/10-readme
```

---

## ✅ **네이밍 규칙 요약**

| 항목 | 규칙 |
|------|------|
| 기본 구조 | `{브랜치타입}/{이슈번호}-{작업명}` |
| 구분자 | `/` → 브랜치 구분, `-` → 단어 구분 |
| 이슈번호 | GitHub Issue 번호 사용 (없을 경우 생략 가능) |
| 작업명 | 가능한 짧고 직관적으로 작성 (`login`, `user-api`, `readme`) |

---

### 주의 사항

- 브랜치명에는 **띄어쓰기, 한글, 대문자, 특수문자**를 사용하지 않습니다.  
  → `feature/12-login` ✅ / `Feature/Login` ❌  
- 브랜치명은 짧고 명확하게 — 한눈에 목적이 드러나야 합니다.  
- `#` 기호는 CLI 환경에서 escape 문자로 인식될 수 있으므로,  
  브랜치명에는 `#12` 대신 **`12`만 사용하는 것을 권장**합니다.

---

### 예시 흐름 (이슈 연동까지)

| 단계 | 예시 |
|------|------|
| Issue 생성 | #12 로그인 기능 구현 |
| 브랜치 생성 | `feature/12-login` |
| 작업 후 커밋 | `feat: 로그인 기능 구현 (Closes #12)` |
| PR 생성 | base: develop, compare: feature/12-login |
| Merge 완료 시 | Issue #12 자동 닫힘 |

---

## ✅ **2. 커밋 메시지 규칙 (Commit Message Convention)**

> 커밋 메시지는 변경 이유와 내용을 기록하는 문장
> 
> 
> 한 줄만 봐도 무슨 작업을 했는지 파악 가능하게
> 

**형식**

```markdown
<타입>: <내용>
```

| 타입 | 의미 | 예시 |
| --- | --- | --- |
| `feat` | 새로운 기능 추가 | `feat: 로그인 기능 구현` |
| `fix` | 버그 수정 | `fix: 크롤링 시 오류 수정` |
| `docs` | 문서 수정 | `docs: README 업데이트` |
| `refactor` | 코드 리팩터링 | `refactor: 중복 코드 정리` |
| `style` | 코드 스타일 변경 (포맷, 세미콜론 등) | `style: 불필요한 공백 제거` |
| `test` | 테스트 코드 추가 | `test: 유저 모델 테스트 추가` |
| `design`  | CSS 등 사용자 UI 디자인 변경 | `design: css 수정` |
| `chore` | 기타 설정 변경 | `chore: .gitignore 수정` |

**예시**

```makefile
feat: 주식 검색 기능 구현
fix: DB 연결 오류 해결
docs: 프로젝트 README 추가
```

🔹 **규칙**

- 한 커밋에는 **하나의 목적**만 담기
- 커밋 메시지는 **명확하고 간결하게**
- 한글로 써도 괜찮지만 **일관성 유지**

- 🔹 **커밋 메시지 예시**
    - 안 좋은 커밋 메시지
        - feat: 로그인
        - feat: 업데이트
        - fix: 버그 수정
        - fix: 최종 수정 완료
    
    - 좋은 커밋 메시지
        - feat: 로그인 기능 추가
        - fix: 유저 데이터 페칭 오류 수정
        - feat: add login functionality
        - fix: correct user data fetching error
- 🔹 **CLI에서 커밋 메시지 여러 줄로 작성하는 방법**
    
    <aside>
    **쌍따옴표를 닫지 말고 개행하며 작성 → 다 작성한 후에 쌍따옴표를 닫으면 작성 완료**
    
    ```bash
    git commit -m "feat: wandb 실험
    
    - batch size 조정"
    ```
    
    </aside>
    

---

## ✅ **3. Pull Request (PR) 규칙**

> PR은 “내 코드를 팀에 합치는 요청”
> 

**PR 제목 형식**

```css
[타입] 작업 내용
```

**예시**

```css
[feat] 주식 상세 페이지 구현
[fix] 데이터 저장 오류 수정
```

**PR 내용 예시**

```markdown
### 작업 내용
- 주식 이름으로 검색 기능 추가
- 관련 주식 데이터 DB 저장 기능 구현

### 확인 요청
- 데이터 중복 저장 여부 한 번 확인 부탁드립니다!
```

🔹 **규칙**

- 최소 1명 이상 코드 리뷰 후 머지
- 작업 전 반드시 `develop` 최신 버전 pull

---

## ✅ **4. 코드 리뷰 규칙**

> 서로의 코드를 리뷰하면서 품질 상승
> 
- 리뷰어는 코드 확인 후 **approve** 또는 **수정 요청**
- 피드백은 간결하게 (`변수명 명확하면 좋겠어요!` 정도로)
- 리뷰는 하루 이내로 확인

---

## ✅ **5. 파일 / 폴더 네이밍 규칙**

| 구분 | 규칙 | 예시 |
| --- | --- | --- |
| Python 파일 | 소문자 + 언더바(_) | `user_model.py` |
| HTML / CSS | 소문자 + 대시(-) | `user-profile.html` |
| 폴더 | 소문자 | `templates`, `static`, `data` |

🔹 **규칙**

- 대문자 대신 소문자 사용
- 띄어쓰기 대신 `_` 또는  사용

---

## ✅ **6. 기타 규칙**

- `.env` 파일이나 개인정보 파일은 깃에 올리지 않기
- 커밋하기 전 항상 `git pull`로 최신 코드 받아오기
- 큰 파일(`.csv`, `.pkl`, 이미지 등)은 `data/` 폴더에 두고 `.gitignore`에 추가

---

## 🧾 **정리 요약**

| 항목 | 규칙 핵심 |
| --- | --- |
| **브랜치** | master / develop / feature-기능명 |
| **커밋 메시지** | `feat: ~`, `fix: ~` 형식 |
| **PR 제목** | `[feat] 기능 내용` |
| **리뷰** | 1명 이상 승인 후 병합 |
| **네이밍** | 소문자 + `_` 또는 `-` |

---

## 체크리스트

- [ ]  브랜치 규칙에 맞게 생성했나요?
- [ ]  커밋 메시지가 규칙에 맞나요?
- [ ]  PR 제목과 내용이 명확한가요?
- [ ]  `.env` 파일 등은 깃에 올리지 않았나요?
- [ ]  최신 코드를 pull 받은 후 push 했나요?

---