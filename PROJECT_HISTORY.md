# 멋쟁이사자처럼 14기 백엔드 스터디 2팀

- 활동 ID: ACT-006
- 분류: 동아리·교육 팀 프로젝트
- 기간: 2026-04-27 ~ 2026-05-27 (팀 Git), 본인 05/01~05/20
- 상태: 역할 분담 문서·본인 PR/커밋 확인
- 본인 역할·공동 작업: 5인 역할 분담 문서에서 본인은 인증/보안 담당. 팀 이력 40개 중 본인 명의 13개. 회원가입·로그인·로그아웃, JWT 발급/검증, SecurityConfig 및 권한/세션 처리 담당. 팀의 마이페이지·게시글·관리자·공통 통합 역할은 공동 산출물.
- 기술 스택: Java, Spring Boot, Spring Security, JPA, JWT, MySQL, Gradle, 테스트 코드, GitHub PR

## 문제와 프로젝트 목적

대학 인증 익명 커뮤니티의 API를 설계하고 역할별 구현·PR 리뷰·병합으로 팀 백엔드 개발을 경험.

## 의사결정과 작업 흐름

1. 05/01 Notion ERD에 기반한 JPA 엔티티 매핑 b8ac1e1. 공통 API 응답·HTTP 상태·회원 상태(PENDING/APPROVED/REJECTED/BANNED)를 설계.
2. 05/12 인증용 repository/Entity 생성 5dfb87a. 05/13 비밀번호 암호화 설정, DTO·회원가입 서비스 05ad2b8, 회원가입 API d681bff. 등록 흐름부터 구성.
3. 05/13 로그인 서비스/JWT 발급 a7521cf, 로그인 Controller 2436742, JWT 인증 필터와 SecurityContext 연동 dc5c88a. 보호 API와 인증 없는 API 경계를 코드로 표현.
4. 05/13 로그아웃 시 JWT 세션 무효화 2d2ad0e. 토큰을 발급했을 때 생기는 재사용/권한 문제를 세션 상태와 함께 다루는 설계.
5. 05/15 테스트 추가와 JWT 설정 확장 b092b8f, 로컬 검증용 HTML/Controller 1ad0616. 05/20 본인 브랜치 PR #4 병합 e3df38c. 이후 공통 예외와 관리 기능 팀 통합 기록까지 확인.

## 결과와 증빙 범위

AuthController, AuthService, JwtAuthenticationFilter, JwtTokenProvider, SecurityConfig 및 로그인/회원가입/로그아웃/통합 테스트 클래스 존재. PR #4 병합 확인. 새로 실행한 테스트 결과 수는 없음. Notion 역할 증빙은 개인 기록용으로 연결.

## 미확인 및 다음 검증

실제 스터디 발표·기능 시연, 테스트 실행 기록, 권한 정책 최종 결론과 회고 확인.

## 코드·원본 기록

- 새 아카이브: [backend-study-archive](https://github.com/b-jongwon/backend-study-archive)
- [LikeLion-KNU/14th_BE_Study_Team2](https://github.com/LikeLion-KNU/14th_BE_Study_Team2) → `community/`, 기준 커밋 `3301329b4d83b877c7c005f52ae84f820e66cce8` (2026-05-27)


## 2026-12-29 · 추가 확인
## 2026-12-29 · 데스크톱 대조

### 인증과 인가의 경계

로컬 브랜치는 1ad0616에 머물러 있었다. 요청이 보안 필터에 들어왔을 때 인증 객체가 이미 존재하는지 확인하고 SecurityContext에 인증을 설정하는 흐름을 필터 코드에서 확인했다. 회원가입·로그인·로그아웃 변경은 본인 계정의 PR 4번으로 검토할 수 있다. REST API 발표는 ACT-018로 분리했다.
