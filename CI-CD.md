# CI/CD
## CI:Continuous Integration
- 개발자를 위한 자동화 프로세스인 지속적인 통합(빌드 및 테스트 자동화)
- 새로운 코드 변경 사항이 정기적으로 빌드 및 테스트 되어공유 레포지토리에 통합히는 것
- git에 코드만 올려놓으면 지속적으로 테스트와 빌드를 수행
- 자동화된 빌드&테스트는 원천 소스코드의 충돌 등을 방어하는 Benefit
### 목표 
- 버그를 신속하게 찾아 해결
- 소프트웨어의 품질을 개선하고,
- 새로운 업데이트의 검증 및 릴리즈의 시간을 단축시키는 것
### 환경
- 다수의 개발자, git으로 공유
- MSA 환경: Agile
## CD: Continuous Delivery&Deployment
- 지속적인 서비스 제공 및 지속적 베포(베포 자동화)
- Contiunous Delivery: 공유 repository로 자동 release
- Continuous Deployment: Production level까지 자동 deploy
- 개발자의 변경 사항이 레포지토리를 넘어, 고객의 프로덕션(Production) 환경까지 릴리즈 되는 것
### 서비스 사용자
- 서비스의 사용자는 최대한 빠른 시간 내에 최신 버전의 Production을 제공받을 필요
# CI/CD solutions
- AWS CodeCommit
- Jenkins

# DevOps 엔지니어
- CI/CD 파이프라인 구성
- 자동황 단계
- 모니터링 지표를 구성하여
- 개발자들의 개발 방향을 가이드
