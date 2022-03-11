# Git Convention

## Commit Message Structure

---

```
type: subject

body

footer (optional)
```

## Commit Type

---

**feat**: 새로운 기능을 추가할 경우

**fix**: 버그를 고친 경우

**docs**: 문서 수정한 경우

**style**: 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우

**refactor**: 프로덕션 코드 리팩터링

**test**: 테스트 추가, 테스트 리팩터링 (프로덕션 코드 변경 없음)

**chore**: 빌드 테스크 업데이트, 패키지 매니저 설정할 경우 (프로덕션 코드 변경 없음)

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

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bf6446c9-26e9-4a43-aa25-2df7b84ff235/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bf6446c9-26e9-4a43-aa25-2df7b84ff235/Untitled.png)

- Master  : 제품으로 출시가능한 브랜치
- Hotfix    : 버그 수정 브랜치
- Release : 배포/출시 전용 브랜치
- Develop : 기능 개발 통합 브랜치
- Feature  : 기능 개발 브랜치