# Git 협업 Flow

# Team Workflow Guide

> 이 문서는 팀원들이 공통된 방식으로 Git을 사용하도록 정리한
> 
> 
> **프로젝트 Git 협업 표준 가이드**입니다.
> 
> 모든 개발 작업은 `develop` 브랜치를 기준으로 진행합니다.
> 

---

## ✅ 전체 Flow 요약

```bash
# 0. develop 최신화
git checkout develop
git pull origin develop

# git branch 업데이트 하는 방법 (다른 브랜치가 로컬에서 보이지 않는다면 해주세요)
git fetch origin

# 1. 새로운 브랜치 생성
git checkout -b feature/이슈번호-기능명

# 2. 코드 작업 및 커밋
git add .
git commit -m "feat: 기능 설명"

# 3. 원격 저장소에 push
git push origin feature/이슈번호-기능명

# 4. GitHub에서 PR 생성 → develop merge

# 5. 병합 완료 후 develop 최신화
git checkout develop
git pull origin develop

# 6. 불필요한 브랜치 삭제 (권장)
git branch -d feature/이슈번호-기능명
git push origin --delete feature/이슈번호-기능명

# 6.1 브랜치를 강제 삭제하고 싶을때 (주의)
# 강제 삭제 명령어라 로컬에서 작업 중이던 커밋이 사라질 수 있음 (되돌리기 어려움)
git branch -D feature/이슈번호-기능명

```

---
## 1. 브랜치 구조 (Branch Strategy)

| 브랜치 | 용도 | 설명 |
| --- | --- | --- |
| **master** | 배포용 | 최종 완성본 코드 (직접 커밋 금지) |
| **develop** | 통합 개발용 | 여러 기능(feature) 브랜치를 합치는 메인 개발 브랜치 |
| **feature/이슈번호-기능명** | 기능 개발용 | 각자 맡은 기능 단위로 생성하는 브랜치 |

📌 **기본 원칙**

- 모든 새로운 작업은 `develop`을 기반으로 시작합니다.
- `develop`에는 최신 개발 코드가 반영되어 있습니다.
- `master`는 배포용이므로 직접 작업하지 않습니다.

---

## 2. 작업 시작 전 — develop 최신화 (필수 단계)

```bash
# develop 브랜치로 이동
git checkout develop

# 원격 develop 최신 코드 가져오기
git pull origin develop

```

### 왜 develop으로 이동하고 최신화를 해야 할까?

1. **항상 최신 코드 기반으로 작업하기 위해**
    - 다른 팀원이 merge한 최신 코드가 `develop`에 반영되어 있기 때문에,
        
        그걸 기반으로 새 브랜치를 만들어야 충돌(conflict)이 최소화됩니다.
        
    - develop을 pull하지 않고 작업을 시작하면,
        
        나중에 merge 시 다른 사람의 코드와 충돌이 발생할 확률이 높아요.
        
2. **master를 보호하기 위해**
    - `master`는 배포용 브랜치이므로,
        
        실험적 코드나 개발 중인 코드를 직접 올리면 안 됩니다.
        
    - `develop`은 테스트용 완충지대 역할을 해요.
        
        (= 기능 통합과 검증이 이루어지는 “개발 전용” 공간)
        
3. **팀 전체 코드 일관성 유지**
    - 모두가 동일한 최신 `develop`에서 feature 브랜치를 따면,
        
        각자의 작업이 같은 기반에서 진행되므로 병합 시 예측이 쉬워집니다.
        

> 정리하자면,
> 
> 
> “`develop`은 팀 전체의 현재 개발 상태를 대표하는 브랜치이며,
> 
> 새 브랜치를 만들기 전에는 항상 이 코드를 최신으로 맞춰야 한다.”
> 

---

## 3. 새로운 기능 브랜치 생성

```bash
git checkout -b feature/이슈번호-기능명

```

예시:

```bash
git checkout -b feature/1-login

```

> 이렇게 하면 최신 develop 코드를 기반으로 한 새로운 작업 브랜치가 생성됩니다.
> 
> 
> (즉, 충돌 가능성이 적고, 최신 개발 환경이 반영된 상태)
> 

---

## 4. 코드 작업 및 커밋

```bash
git add .
git commit -m "feat: 로그인 기능 구현"

```

📌 커밋 메시지 컨벤션 예시:

- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `refactor`: 코드 구조 개선
- `docs`: 문서 수정
- `style`: 포맷팅 변경 (기능 영향 없음)

---

## 5. 작업 브랜치 원격에 Push

```bash
git push origin feature/1-login

```

> 이제 GitHub에 feature/1-login 브랜치가 올라가며,
> 
> 
> 이후 Pull Request(PR)를 통해 develop으로 병합할 수 있습니다.
> 

---

## 6. Pull Request (PR) 생성 및 merge

1. GitHub에서 “Compare & Pull Request” 클릭

2. `base: develop`, `compare: feature/login` 선택

3. 변경사항 및 설명 작성

4. 팀원 리뷰 후 “Merge Pull Request” 클릭

> ⚠️ develop에는 직접 push하지 말고
> 
> 
> 반드시 **PR(Pull Request)** 를 통해 병합합니다.
> 

---

## 7. merge 후 develop 최신화

> 팀원이 병합을 완료하면,
> 
> 
> 모든 팀원은 아래 명령으로 develop을 다시 업데이트해야 합니다 👇
> 

```bash
git checkout develop
git pull origin develop

```

> 이렇게 해야 다른 팀원의 최신 코드가 내 로컬에도 반영됩니다.
> 

---

## 8. 병합 완료 후 브랜치 정리

```bash
# 로컬 브랜치 삭제
git branch -d feature/1-login

# 원격 브랜치 삭제
git push origin --delete feature/1-login

```

> 병합이 완료된 feature 브랜치는 정리해두면 브랜치 목록이 깔끔해집니다.
> 

---

## 핵심 요약

| 단계 | 설명 |
| --- | --- |
| **1. develop 최신화** | 항상 최신 코드 기반 확보 |
| **2. 브랜치 생성** | 기능 단위로 분리 개발 |
| **3. 작업 후 push** | 원격에 업로드 |
| **4. PR로 merge** | 코드 리뷰 및 병합 |
| **5. develop pull** | 최신 코드 다시 반영 |
| **6. 브랜치 정리** | 협업 환경 정돈 |

---