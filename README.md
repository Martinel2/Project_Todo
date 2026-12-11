# 할 일 관리 웹 애플리케이션

Spring Boot와 React로 할 일 관리를 만들고, 로그인과 테스트부터 Docker 기반 AWS 배포까지 진행한 개인 프로젝트입니다.

## 사용 화면

로컬에서 시연 계정과 할 일 데이터를 넣어 실행한 화면입니다.

### 로그인 화면

일반 로그인 입력란과 Google·Naver·Kakao 로그인 버튼을 한 화면에 배치했습니다.

![일반 로그인과 소셜 로그인 선택 화면](docs/screenshots/login.png)

### 내 할 일 확인

인증된 사용자의 할 일을 불러와 목록으로 보여줍니다. 각 항목을 클릭하면 해당 내용을 편집할 수 있는 상태로 바뀝니다.

![인증된 사용자의 할 일 세 개를 불러온 화면](docs/screenshots/notes.png)

### 항목 선택과 사용자 정보

항목을 클릭하면 해당 메모가 편집 상태로 바뀝니다. 프로필 화면에서는 사용자 이름과 로그인한 플랫폼을 확인합니다.

![선택한 할 일을 편집하는 상태](docs/screenshots/note-edit.png)

<details>
<summary>사용자 정보 화면 보기</summary>

![사용자 이름과 로그인 플랫폼을 표시한 프로필](docs/screenshots/profile.png)

</details>

### 할 일 API

할 일은 사용자 이메일과 로그인 제공자를 기준으로 구분합니다. 로컬 시연 계정으로 아래 API를 호출해 생성, 내용 수정, 조회 결과 반영, 삭제까지 확인했습니다.

| 기능 | API | 전달하는 내용 |
| --- | --- | --- |
| 목록 조회 | `GET /api/todos/user` | 쿼리: `email`, `provider` |
| 추가 | `POST /api/todos/create` | JSON: `email`, `provider`, `content` |
| 수정 | `POST /api/todos/update` | 쿼리: `email`, `provider` / JSON: `id`, `content` |
| 삭제 | `POST /api/todos/delete` | JSON: `id`, `email`, `provider` |
| 로그인 사용자 조회 | `GET /api/auth/me` | JWT 인증 토큰 |

### 화면 밖에서 구현한 부분

JWT와 OAuth 로그인 처리, JUnit·Mockito 테스트, GitHub Actions를 통한 CI/CD를 구성했습니다. AWS EC2에서 Spring Boot와 MySQL, nginx를 Docker Compose로 실행하고 역방향 프록시를 연결했습니다. 작업 과정은 아래 개발 기록에 남겼습니다.

## 개발 기록

chaGPT와 다음과 같이 일정을 짜서 수행

# 🔥 4주 완성 백엔드 심화 커리큘럼
## ⏳ 목표: API 설계 및 운영을 위한 백엔드 완성 + 배포까지 경험
📌 전제 조건: 이미 기본적인 스프링 백엔드 프로젝트 경험 있음

## ✅ 1주차 (기본기 다지기 + JWT, OAuth 학습)
### 🎯 목표: 인증/인가 학습 및 적용

~~DAY 1-2: JWT 인증 개념 이해 + 간단한 로그인 API 구현~~

~~DAY 3-4: OAuth 2.0 개념 학습 + Google OAuth 연동~~

~~DAY 5-6: Spring Security 정리 + JWT + OAuth 통합~~

~~DAY 7: 프로젝트 리팩토링 (보안 강화 + 클린 코드 적용)~~

✅ 결과물: JWT + OAuth 인증이 적용된 API 서버

##1주차를 진행하며 배운 것 따로 글로 정리하기##

## ✅ 2주차 (테스트 & 리팩토링)
### 🎯 목표: 안정적인 코드 작성 & 유지보수성 개선

#### 2주차 진행 전에 Todo 사이트에 걸맞게 기본 기능을 구현 
- ++2025/2/19) 추가 수정 삭제 기능 추가, 이를 Notion형식과 유사하게 빈 공간을 클릭 시 입력할 수 있는 칸이 등장하도록 함
#### 구현하면서 테스트 코드를 작성하는 방식으로 진행해보자!

~~DAY 8-9: JUnit, Mockito로 단위 테스트 작성~~

~~DAY 10-11: API 테스트 (Postman, RestAssured)~~

~~DAY 12-13: 코드 리팩토링 (SOLID 원칙 적용)~~

~~DAY 14: CI/CD 개념 학습 (GitHub Actions, Jenkins 기초) - CI 적용 완료!~~

✅ 결과물: 테스트 코드 80% 이상 커버 + 리팩토링된 백엔드 코드

## ✅ 3주차 (배포 및 운영 경험 쌓기)
### 🎯 목표: 실제 배포 경험 & 운영 관리

~~DAY 15-16: AWS, Docker 기본 개념 학습~~

- ++2025/3/1)AWS EC2 인스턴스를 생성하고 Github Action에 CD작업 추가

~~DAY 17-18: Docker로 프로젝트 컨테이너화 + MySQL 연동~~

~~DAY 19-20: AWS EC2에 배포 + Nginx 설정~~
- ++2025/3/11) Docker compose를 통해 같은 네트워크에 MySQL,Spring,Nginx 컨테이너를 올림
- ++2025/3/16) Nginx reverse proxy 설정 및 Oauth가 배포 후에도 동작하도록 함
   
~~DAY 21: 실제 배포 테스트 (Postman으로 API 테스트)~~
- ++2025/3/17) create를 postman을 통해 보내어 201 Created 응답이 온 것과 db에 todo가 저장됨을 확인함

✅ 결과물: 실제 서버에 배포된 API 서비스

## ✅ 4주차 (확장성 + 고급 개념 학습)
### 🎯 목표: 대규모 트래픽 대비 아키텍처 학습

~~DAY 22-23: 대규모 트래픽을 위한 확장성 개념 학습 (로드 밸런싱, 캐싱)~~
- ++2025/3/20) 개념 학습 - 클라우드 컴퓨팅에서 배운 내용 일부 존재

✅ 결과물: 확장성을 고려한 API + 배포된 서비스


## 📌 최종 결과
✅ JWT + OAuth 인증된 API

✅ 단위 테스트 & 리팩토링 완료

✅ AWS + Docker 배포 성공

✅ 최적화된 API 문서 작성
