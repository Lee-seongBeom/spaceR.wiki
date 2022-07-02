## Git branch 전략
|브랜치|역활|규칙|
|:--|:--|:--
|main|주요 브랜치(운영 환경)|단일 브랜치. 삭제하지 않는다.|
|develop|개발 환경|최신 main 브랜치에서 만든다. 버전 완성이 된 경우에만 main 브랜치에 머지한다.|
|그 외|[type 별]|최신 develop 브랜치에서 만든다. develop 브랜치에 머지하면 삭제한다|

## Commit Convention
### type
* feat: 새로운 기능 추가
* fix: 버그 수정
* refactor: 코드 리팩토링
* docs: 문서 관련
* test : 테스트 추가 및 수정
* etc: 빌드 관련, CI 설정, 스타일 설정, 그 외 (되도록 자제)