# Common Rules

- 정규 회의는 월요일
- 회의가 필요한 경우 요청
- 문제나 제안은 Issues로 공유 (긴급한 경우 urgent 라벨 추가)
- 기본적으로 논의는 Comment 활용
- 기타 공유 사항은 디스코드 혹은 채팅방에 공유

# Common Convention

### Case
| Type | Case |
| --- | --- |
| 컴포넌트 | PascalCase |
| 변수 | camelCase(명사) *배열: -(e)s, listOf- |
| 함수 | camelCase(동사) |
| 상수 | UPPER_DELIMITER_CASE |
| 패키지, 모듈 | lowercase |
| 클래스(CSS) | kebab-case, B__E(요소)—M(속성) |
| 테이블(DB) | PascalCase |
| 컬럼(DB) | snake_case |

### Prefix
| Prefix | Description |
| --- | --- |
| is | Boolean 값|
|check|Boolean 값을 반환하는 함수|
| prev / next | 이전 / 이후 |
| min / max | 최소 / 최대 |
| init | 초기값 할당 |
| set | 값 할당 |
| get | 값 취득 |
| create | 레코드 추가 |
| update | 컬럼 내용 수정 |
| delete | 레코드 삭제 |

### Client Import

1. 패키지, 라이브러리
2. api, styles, utils
3. components
4. Etc(Ex. types, image)

\*각 순서마다 개행으로 구분

### Etc.
- var 사용 금지, const 우선 사용
- 기명 함수 컴포넌트 사용

# Git Convention

### Git Flow

1. 공용 원격 저장소에서 개인 원격 저장소로 Fork
2. 개인 원격 저장소에서 개인 로컬 저장소로 Clone
3. 개인 로컬 저장소의 dev 브랜치에서 feat|hotfix 브랜치 생성
4. 개인 로컬 저장소의 feat|hotfix 브랜치에서 작업
5. 개인 원격 저장소의 feat|hotfix 브랜치에 Push
6. 공용 원격 저장소의 dev 브랜치에 Pull Request (직접 Push X)
    ```md
    # PR Convention
    제목의 경우 [Type] 사용하지 않기
    변경 사항을 개조식으로 작성
    변경 사항이 여러 개일 경우 "-"로 구분
    "어떻게" 보다는 "무엇을", "왜"를 설명
    결과물에 대한 Screenshot 및 Gif 추가 가능
    Reviewers 등록
    Assignees 등록
    포함되는 Commit의 Label 등록
    ```
7. Merge
- 새로운 기능은 코드 리뷰 후 병합
- 병합 후 feat|hotfix 브랜치 삭제 가능

### Git Message

```bash
[Type] Title
# ----------
# [Add] 기능 추가 / Ex. 로그인 기능 추가
# [Update] 기능 개선 / Ex. 로그인 기능에 유효성 검사 추가
# [Delete] 기능 삭제 / Ex. 로그인 기능 삭제
# [Change] 기능 수정 / Ex. 유효성 검사 조건 변경
# [Modify] 오타 수정 및 코드 정돈 / Ex. 로그인 기능 코드 정돈
# [Fix] 문제 해결 / Ex. 로그인 기능에 중복 아이디 생성 문제 해결
# [Setting] 설정 / Ex. Redux-toolkit 초기 설정
# [Style] 스타일 관련 작업 / Ex. 로그인 버튼 스타일 적용
# [Docs] 문서 관련 작업 / Ex. README 문서에 변경 사항 추가
# [Test] 테스트 관련 작업 / Ex. 로그인 기능 테스트 코드 변경
# ----------
# 개조식으로 작성
# 내용이 필요할 경우 제목에서 한 줄 띄우고 작성
# 내용이 여러 줄일 때는 "-"로 구분
# "어떻게" 보다는 "무엇을", "왜"를 설명
```

### Branch

| Type | Pattern | Description |
| --- | --- | --- | 
| main | main | 배포 된 버전 |
| development | dev | 개발 중인 버전 |
| feature | feat/branch-name | 개발 중인 기능 | 
| hotfix | hotfix/branch-name | 긴급 수정 사항 |