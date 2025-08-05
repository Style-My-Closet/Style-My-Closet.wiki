## 1. PR 번호 확인
- GitHub PR 페이지에서 번호 확인 (예: `#24`)


## 2. PR 브랜치 가져오기
- **PR 원본 코드(head)** 가져오기:
> - PR 작성자가 올린 원본 브랜치의 최신 상태
> ```bash
> git fetch origin pull/24/head:{만들자고 하는 로컬 브랜치 이름}
> git checkout {만들자고 하는 로컬 브랜치 이름}
> ```

- **머지 결과 코드(merge)** 가져오기:
> - Base 브랜치와 작성자 브랜치를 자동 병합한 가상 결과물
> ```bash
> git fetch origin pull/24/merge:{만들자고 하는 로컬 브랜치 이름}
> git checkout {만들자고 하는 로컬 브랜치 이름}
> ```

```text
        PR 가져오기
             │
      어떤 목적인가?
   ┌─────────┴─────────┐
   │                   │
원본 그대로 보고 싶다?    병합 후 상태 보고 싶다?
   │                   │
   ▼                   ▼
pull/번호/head     pull/번호/merge
   │                   │
git fetch ...      git fetch ...

```

## 작성자가 올린 원본상태를 보고싶다면 head로 가져와서 보는 것을 추천합니다!