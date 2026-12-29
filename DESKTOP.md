# 인증 필터와 역할별 응답

## 2026-12-29 · 데스크톱 대조

### 인증과 인가의 경계

로컬 브랜치는 1ad0616에 머물러 있었다. 요청이 보안 필터에 들어왔을 때 인증 객체가 이미 존재하는지 확인하고 SecurityContext에 인증을 설정하는 흐름을 필터 코드에서 확인했다. 회원가입·로그인·로그아웃 변경은 본인 계정의 PR 4번으로 검토할 수 있다. REST API 발표는 ACT-018로 분리했다.

## 재현 기준
기존 README의 실행 환경과 버전을 따른다. 테스트의 존재와 실제 실행 기록을 구별한다. 공개 사본은 학습·기록용이다.


## 원본에서 확인한 PR

- [[User/Auth] JWT 기반 회원가입·로그인·로그아웃 인증 구조 구현](https://github.com/LikeLion-KNU/14th_BE_Study_Team2/pull/4) · 2026-05-20 병합
- [feat: week1 ERD 기반 jpa 엔티티 매핑](https://github.com/LikeLion-KNU/14th_BE_Study_Team2/pull/3) · 2026-05-01 병합
- [feat: week1 ERD 기반 jpa 엔티티 매핑](https://github.com/LikeLion-KNU/14th_BE_Study_Team2/pull/2) · 병합 미확인
