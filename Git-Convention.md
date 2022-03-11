# Git Convention

## Commit Message Structure

---

```
[#{issue number}] type: subject

body

footer (optional)
```

## Commit Type

| commit message |     설명        |
| ---------------| ---------------|
| feat:           | 새로운 기능 추가 |
| style:          | 코드 스타일 or 포맷 변경 |
| refactor:       | 코드 리팩토링 |
| fix:            | 버그 수정 | 
| docs:           | 문서 수정 |
| test:           | 테스트 코드 수정 |
| chore:          | package, build 수정 | 


## Subject

---

- 제목은 50자를 넘기지 않고, 대문자로 작성하고 마침표를 붙이지 않는다.
- 과거시제를 사용하지 않고 명령어로 작성한다.
    - "Fixed" ⇒ "Fix"
    - "Added" ⇒ "Add"

## Body

---

- 선택사항이기 때문에 모든 커밋에 본문내용 작성할 필요는 없다.
- 부연설명이 필요하거나 커밋의 이유를 설명할 경우 작성해준다.
- 72자를 넘기지 않고 제목과 구분되기 위해 한칸을 띄워 작성한다.

## Footer

---

- 선택사항이기 때문에 모든 커밋에 꼬리말을 작성할 필요는 없다.
- issue tracker id 를 작성할 때 사용한다.

## Example


## Branch Structure

---
<img src="https://user-images.githubusercontent.com/22341312/157868319-3bcc4257-ae35-46a8-a72e-6a7f32806045.png" width=500 height=500/>

- Master  : 제품으로 출시가능한 브랜치
- Hotfix    : 버그 수정 브랜치
- Release : 배포/출시 전용 브랜치
- Develop : 기능 개발 통합 브랜치
- Feature  : 기능 개발 브랜치