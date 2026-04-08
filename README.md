# KioPass
창의설계프로젝트 키오패스
📝 협업 규칙 (Convention)
🌿 브랜치 전략
main: 최종 배포 및 제출 (항상 실행 가능해야 함)

develop: 각 기능 브랜치를 합치는 중심 브랜치

feature/[기능]: 기능별 작업 브랜치 (ex: feature/login, feature/board-api)

💬 커밋 메시지 규칙
[Feat]: 새로운 기능 추가

[Fix]: 버그 수정

[Docs]: 문서 수정 (README 등)

[Style]: 코드 의미에 영향을 주지 않는 수정 (포맷팅 등)

[Refactor]: 코드 리팩토링

[Chore]: 빌드 설정, 패키지 관리 수정

예시: [Feat] Spring Security 로그인 필터 구현

⚙️ 실행 방법 (Setup)
Backend
backend/src/main/resources/application.yml 설정 확인

./gradlew bootRun

Frontend
flutter pub get

flutter run
