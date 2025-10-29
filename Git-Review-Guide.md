# Git PR Review 가이드

## ✅ 전체 Flow 요약

```
# 0. requirements.txt 설치 (이미 한번 진행했었다면 하지 않아도 괜찮음)
pip install -r requirements.txt

# 1. 최신 상태 업데이트
git pull origin develop

# 2. 브랜치 업데이트
git fetch origin

# 2.1 브랜치 확인 (해도 되고 안해도 됨)
git branch -a

# 3. 테스트용 브랜치 생성 및 이동
git checkout -b {테스트용 브랜치 이름} {테스트할 브랜치 이름}

# 예시:  git checkout -b pr-100 origin/feature/100-check

# 4. 요청사항 확인 

# 5. 확인 후 테스트용 브랜치 삭제
git checkout develop
git branch -D pr-100

# 6. 요청사항 정상 확인 후 merge commit 작성 형식
merge: {해당 브랜치 이름(이슈번호 앞에 # 붙여야 함)} -> develop

# 예시: merge: feature/#99-example -> develop
```

## 다른 방법 (종민님 Discussion)

- [PR Review](https://github.com/13aek/finbot/discussions/16)
