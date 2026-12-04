# DDD-14-SAMFFEINE-BE

## 기술스택

- Java 21
- Spring Boot 4.1.3
- Gradle
- MySQL
- Docker · Docker Compose
- AWS EC2 · ECR · S3
- Flyway
- Swagger
- Github Actions

## Branch

- `main` : 배포 서버
- `develop` : 개발 서버
- `<type>/*` : develop에서 파생하는 작업 브랜치 (유다시티 컨벤션 기반, ex. `feat/*`)

## Commit Convention

- 유다시티 커밋 컨벤션을 따른다.
- feat : 신규 기능 추가
- fix : 버그 및 오류 수정
- docs : 문서 작성 및 수정
- style : 코드 포맷팅 등 로직 변경 없는 수정
- refactor : 기능 변경 없는 코드 구조 개선
- test : 테스트 코드 추가 및 수정
- chore : 빌드 및 환경 설정 변경

## PR Convention

- 작업 시작 전 이슈를 생성한다.
- 브랜치명은 `<type>/<issue-number>-<summary>` 규칙을 따른다. (ex. `feat/1-create-profile`)
- 작업 브랜치는 develop을 대상으로 PR을 생성한다.
- PR 생성 시 관련 이슈를 연결한다.
- PR 생성 후 자율적으로 코드 리뷰를 진행한다.
- 주요 기능 및 공통 로직 변경 시 상대 개발자에게 리뷰를 요청한다.
- CI 테스트 통과 후 Merge를 진행한다.
- 작업 브랜치는 Squash Merge 방식을 사용하고, Merge 후 삭제한다.
