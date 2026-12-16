# いただきっこ (Itadakko)

> 일본 현지인과 한국인 여행객이 함께 식사하며 교류할 수 있도록 연결하는 **1:1 식사 동행 모바일 웹 서비스**

<!-- 배포 주소가 있다면 여기에 추가 -->
<!-- 🔗 배포 링크: https://... -->

## 프로젝트 소개

일본을 여행하다 보면 혼자 밥을 먹기 아쉬운 순간이 있고, 현지인 중에도 여행객과 교류하고 싶은 사람이 있습니다.
いただきっこ는 이 두 사용자가 **식사**라는 일상적인 활동으로 만날 수 있도록 연결합니다.

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | いただきっこ (Itadakko) |
| 서비스 형태 | 모바일 웹 |
| 주요 사용자 | 일본을 여행하는 한국인, 여행객과 교류하고 싶은 일본 현지인 |
| 매칭 인원 | 현지인 1명 + 여행객 1명 |
| 화면 언어 | 한국어, 일본어 |
| 개발 기간 | 2026.11.09 ~ 2026.11.23 |

## 주요 기능

### 1. 게시글 기반 매칭
- 현지인이 식사 모집 게시글을 작성합니다.
- 여행객이 게시글에서 **참여하기**를 누르면 별도 승인 없이 **첫 번째 신청자와 즉시 매칭**됩니다.
- 매칭이 확정되면 게시글은 마감되고 추가 신청은 차단됩니다. (1:1 정원 관리)

### 2. 빠른 매칭
- 음식 카테고리를 선택하면 조건에 맞는 상대를 자동으로 연결합니다.
- **매칭 조건**
  - 서로 다른 사용자 유형 (여행객 ↔ 현지인)
  - 동일 연령대 (10대 / 20~30대 / 40~50대 / 60~70대 / 80~90대)
  - 음식 카테고리가 같거나, 한쪽 이상이 `상관없음`을 선택
  - 먼저 요청한 순서(FIFO)로 매칭
- 최대 5분간 대기하며, 대기 중 직접 취소할 수 있습니다.

### 3. 1:1 채팅
- 매칭이 확정되면 두 사용자만 이용하는 새 채팅방이 생성됩니다.
- 채팅으로 식사 장소와 시간을 조율합니다.
- 채팅방 비활성화 후 24시간이 지나면 대화 내역이 삭제됩니다.

### 4. 기타
- 회원가입 / 로그인 / 프로필 조회·수정
- 한국어 · 일본어 언어 선택

## 음식 카테고리

| 카테고리 | 포함 음식 |
| --- | --- |
| 면 요리 | 라멘, 츠케멘, 우동, 소바 |
| 해산물·스시 | 스시, 카이센동, 회, 해산물 요리 |
| 고기·구이 | 야키니쿠, 야키토리, 스테이크, 호르몬 |
| 밥·정식 | 덮밥, 정식, 돈카츠, 튀김, 카레, 양식 |
| 전골·철판 | 나베, 샤브샤브, 스키야키, 오코노미야키, 몬자야키 |
| 술·안주 | 이자카야, 타치노미, 가볍게 한잔 |
| 카페·디저트 | 킷사텐, 와가시, 케이크, 파르페 |
| 상관없음 | 어떤 음식이든 괜찮아요 |

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Frontend | React, Vite |
| Backend | Spring Boot (Gradle) |
| Database | MySQL |
| Design | Figma, Illustrator |
| Deploy | Vercel (Frontend) |

## 프로젝트 구조

```
.
├── backend/     # Spring Boot 서버
├── frontend/    # React (Vite) 클라이언트
└── init_db.sql  # DB 초기 설정 스크립트
```

## 데이터베이스

| 테이블 | 설명 |
| --- | --- |
| user | 회원 정보 (현지인/여행자 구분 포함) |
| category | 음식 카테고리 |
| board | 모집 게시글 |
| match | 빠른 매칭 요청(대기열) |
| match_log | 매칭 기록 |
| chat_room | 채팅방 (매칭 1건당 1개) |
| chat_message | 채팅 메시지 |

```mermaid
erDiagram
    user ||--o{ board : writes
    user ||--o{ match : requests
    category ||--o{ board : classifies
    category ||--o{ user : prefers
    category ||--o{ match_log : classifies
    user ||--o{ match_log : participates
    board ||--o| match_log : creates
    match_log ||--|| chat_room : opens
    chat_room ||--o{ chat_message : contains
    user ||--o{ chat_message : sends
```

## 실행 방법

### 사전 준비
- JDK, Node.js, MySQL이 설치되어 있어야 합니다.

### 1. 데이터베이스
`init_db.sql`을 MySQL에서 실행합니다. (`japan_mini_project` DB와 테이블, 카테고리 초기 데이터가 생성됩니다.)

```bash
mysql -u root -p < init_db.sql
```

### 2. 백엔드
`backend/src/main/resources/application-local.yml`을 만들고 본인의 DB 정보를 입력합니다.
이 파일은 개인 정보가 들어가므로 **Git에 올리지 않습니다.**

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/japan_mini_project
    username: <DB 사용자명>
    password: <DB 비밀번호>
```

서버를 실행합니다. (기본 포트 8080)

```bash
cd backend
./gradlew bootRun --args='--spring.profiles.active=local'
```

Windows PowerShell에서는 `.\gradlew bootRun --args='--spring.profiles.active=local'`

### 3. 프론트엔드

```bash
cd frontend
npm install
npm run dev
```

개발 서버에서는 `/api` 요청이 `http://localhost:8080`으로 프록시됩니다.

## 테스트 계정으로 시연하기

| 역할 | 용도 |
| --- | --- |
| 현지인 계정 A | 모집 게시글 작성 |
| 여행객 계정 B | 게시글 참여 → 즉시 매칭 확인 |
| 여행객 계정 C | 이미 매칭된 게시글에 추가 참여가 차단되는지 확인 |

## 팀원

| 이름 | 역할 |
| --- | --- |
| 최예린 | Design |
| 정서윤 | Design |
| 이예지 | Frontend |
| 신홍명 | Backend |
