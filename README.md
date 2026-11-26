<div align="center">

<img src="docs/images/banner.png" alt="스테이션 N 스터디 — 버려지는 이동시간을 성장의 시간으로" width="100%" />

### 🚇 1호선톤 출품작

<sub>가톨릭대 · 경희대 · 광운대 · 서울과학기술대 · 성공회대 · 신한대 · 평택대 · 한국외대 연합 해커톤</sub>

# 🚇 스테이션 N 스터디 (SNS · Station N Study)

### 지하철에서 내리는 순간, 오늘 공부도 끝나 있게.

**내 강의 자료**를 올리면 AI가 단원별 요약과 문제로 바꾸고,<br/>
**내 통학 시간**에 맞춰 분량을 나눠 **도착하는 순간 한 단원이 끝나도록** 만들어 주는 통학 학습 앱

<br/>

[![서비스 바로가기](https://img.shields.io/badge/🚀_서비스_바로가기-commute--study--frontend.vercel.app-2F5BFF?style=for-the-badge)](https://commute-study-frontend.vercel.app/)

[![Beta](https://img.shields.io/badge/Beta-전체_무료-34C759?style=flat-square)](https://commute-study-frontend.vercel.app/)
![PWA](https://img.shields.io/badge/Platform-PWA-5A0FC8?style=flat-square)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres·Auth·Storage-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Railway](https://img.shields.io/badge/Deploy-Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)

[서비스 소개](#intro) · [핵심 기능](#features) · [앱 화면](#screens) · [비즈니스](#business) · [백엔드](#backend) · [팀](#team)

</div>

---

<a id="intro"></a>

## 💡 왜 만들었나요?

> **대학생은 하루 2시간을 통학에 써요.** 매일 오가는 그 길 위에 학습의 기회가 있습니다.

| 🕑 **2시간** | 🏠 **17.7%** | 🚆 **71분** | 📱 **82.3%** |
| :---: | :---: | :---: | :---: |
| 대학생 하루 왕복 통학 시간 | 수도권 대학 기숙사 수용률<br/><sub>73개교 · 대학알리미 2025</sub> | 경기·인천 → 서울 편도 평균<br/><sub>생활이동 데이터 2024</sub> | 이동 중 오락·음악·영상·SNS<br/><sub>공부·업무는 12.8% · 서울연구원 2023</sub> |

이동 시간에 공부를 하고 싶은 마음은 충분합니다. 막는 건 **의지가 아니라 상황**이에요.

- 🧍 **서서 가는 날이 많아요**: 약 5명 중 4명은 서서 이동하고, 최고 혼잡도는 163%예요.
- 📶 **자꾸 끊겨요**: 1호선 일부 구간은 통신 품질이 미흡해요.
- 📱 **화면이 작고 산만해요**: 모바일 학습의 대표적인 단점이에요.
- 🚉 **내릴 역이 정해져 있어요**: 하차역에 맞춰 끝나지 않으면 흐름이 끊겨요.

<details>
<summary><b>📊 IR 자료: 문제 정의 · 첫 사용자</b></summary>
<br/>

<img src="docs/images/ir-problem.png" alt="대학생은 하루 2시간을 통학에 써요" width="100%" />
<img src="docs/images/ir-target.png" alt="첫 사용자는 1호선 위 대학의 학생 약 9만 명" width="100%" />

</details>

### 우리가 푸는 질문

> **서 있는 지하철 안에서도, 내리는 순간에 맞춰<br/>내 강의 자료 한 단원을 끝낼 수 있을까?**

기존 서비스는 **'무엇을'** 공부할지는 도와주지만, **'언제 끝낼지'** 는 맞춰 주지 않아요.

| 서비스 | 잘하는 것 | 통학에서 남는 일 |
| --- | --- | --- |
| ChatGPT | 자료 요약 · 문제 생성 | 입력과 분량 조절을 사용자가 직접 해야 함 |
| NotebookLM | 내 자료 기반 오디오 · 퀴즈 | 통학이 끝나는 시점에 맞춘 학습 흐름이 없음 |
| 듀오링고 | 짧은 카드 반복 학습 | 내 강의 자료를 학습으로 연결할 수 없음 |
| 인프런 | 체계적인 강의 | 내 수업 자료, 통학 상황과 맞지 않음 |
| **SNS** | **내 자료 → 통학 시간에 딱 맞는 한 단원** | — |

---

<a id="features"></a>

## ✨ 핵심 기능

통학생이 막히는 네 곳에 기능을 하나씩 맞췄어요.

| 통학생이 막히는 곳 | SNS가 하는 일 |
| --- | --- |
| 🧍 **붐빌 땐 입석** | 🎧 **눈 감고 듣고 풀기**: 재생 한 번이면 도착할 때까지 귀로만 공부해요 |
| 📶 **지하철에선 잦은 끊김** | 💾 **끊겨도 그대로**: 답은 폰에 먼저 저장하고, 멈춘 문제부터 이어서 풀어요 |
| 📱 **작고 산만한 폰 화면** | 🤖 **AI 단원 정리**: PDF · PPT · 사진 · 족보를 단원별 요약 카드와 문제로 바꿔요 |
| 🚉 **정해진 하차역** | ⏱️ **도착 맞춤 분량**: 통학 시간에 맞춰 분량을 정하고 도착 5분 전에 알려 줘요 |

### 탑승하면 시작하고, 내리면 끝나요

<img src="docs/images/ir-flow.png" alt="통학 50분 예시: 개념 듣기 3분, 문제 풀이 47분, 도착 5분 전 음성 알림" width="100%" />

1. **탑승 · 요약 듣기**: 오늘 단원의 핵심 개념을 먼저 들어요.
2. **가는 동안 · 풀기**: O/X · 객관식 · 단답형 문제를 풀어요. 도착 5분 전에 음성으로 알려 줘요.
3. **도착 · 승차권으로 마무리**: 푼 문제 수, 정답률, 오답을 '승차권'으로 확인하고 틀린 문제는 오답노트에 자동으로 저장돼요.

### 🎧 서서 가는 날엔 손잡이만 잡으면 끝

화면을 손대는 건 **① 출발 ② 재생** 딱 두 번. 그다음은 도착할 때까지 이어폰으로만 공부해요.

```text
🔊 개념 듣기  "스택. 나중에 넣은 것이 먼저 나오는 구조예요."
               ↓ 요약 카드를 다 들으면 자동으로 문제로
🔊 문제       "OX 문제. 큐는 먼저 넣은 것이 먼저 나온다."
               ↓ 머릿속으로 답해 보는 시간
🔊 정답       "정답은 O입니다."
               ↓ 자동으로 다음 문제
🔊 5분 전     "학습 종료까지 5분 남았어요. 곧 끝나요."
               ↓ 시간이 다 되면 통학 후 요약으로 마무리
```

- 개념 듣기 속도 0.8 ~ 1.5배
- 영어 단어는 영어 발음으로 읽어 줘요
- 학습 중에는 화면이 꺼지지 않아요
- 듣기 문제는 O/X · 단답형으로 나와요

---

<a id="screens"></a>

## 📱 앱 화면

> 실제 앱 화면이며, 화면 속 데이터는 예시입니다.

### 처음 한 번: 자료 올리고 단원 고르기

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/images/screen-home.png" alt="홈" width="200" /></td>
    <td align="center" width="25%"><img src="docs/images/screen-upload.png" alt="자료 업로드" width="200" /></td>
    <td align="center" width="25%"><img src="docs/images/screen-unit.png" alt="단원 선택" width="200" /></td>
    <td align="center" width="25%"><img src="docs/images/screen-mode.png" alt="학습 방식 선택" width="200" /></td>
  </tr>
  <tr>
    <td align="center"><b>홈</b><br/><sub>오늘의 통학 구간과 학습 가능 시간,<br/>이어서 공부할 단원</sub></td>
    <td align="center"><b>강의 자료 · 족보 올리기</b><br/><sub>PDF · PPTX · PNG · JPG<br/>파일당 최대 30MB</sub></td>
    <td align="center"><b>단원 고르기</b><br/><sub>AI가 나눈 단원 중<br/>오늘 공부할 단원을 선택</sub></td>
    <td align="center"><b>학습 방식 선택</b><br/><sub>앉으면 보면서 풀기,<br/>서면 듣고 풀기</sub></td>
  </tr>
</table>

### 통학할 때마다: 듣고, 풀고, 확인하기

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/images/screen-listen.png" alt="개념 듣기" width="200" /></td>
    <td align="center" width="25%"><img src="docs/images/screen-quiz.png" alt="듣기 퀴즈" width="200" /></td>
    <td align="center" width="25%"><img src="docs/images/screen-wrongnote.png" alt="오답노트" width="200" /></td>
    <td align="center" width="25%"><img src="docs/images/screen-review.png" alt="오답 복습" width="200" /></td>
  </tr>
  <tr>
    <td align="center"><b>개념 듣기</b><br/><sub>내 자료를 음성으로 복습,<br/>0.8 ~ 1.5배속</sub></td>
    <td align="center"><b>듣기 퀴즈</b><br/><sub>문제 → 생각 → 정답,<br/>근거 쪽수까지 확인</sub></td>
    <td align="center"><b>오답 저장 · AI 질문</b><br/><sub>틀린 문제와 해설을 모아 보고<br/>AI 튜터에게 질문</sub></td>
    <td align="center"><b>단원별 오답 복습</b><br/><sub>틀린 문제부터 다시,<br/>통학 시간에 맞춰 출발</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/images/screen-report.png" alt="학습 리포트" width="200" /></td>
    <td width="75%">
      <b>📈 학습 리포트</b><br/><br/>
      최근 정답률 추이, 총 학습 시간, 정답률, 오답 수를 한눈에 보여 줘요.<br/>
      AI 피드백이 약한 개념을 짚어 주고, 오답노트로 바로 이어서 다시 풀 수 있어요.<br/><br/>
      <b>한 번 올리면, 매일 통학이 이어져요.</b><br/>
      자료 업로드 → 단원 선택 → <i>통학 중 듣고 · 풀고 · 도착</i> → 오답 저장 → 틀린 문제부터 다시
    </td>
  </tr>
</table>

---

<a id="business"></a>

## 💰 요금제와 비즈니스

> 🎉 **현재 베타 기간에는 모든 기능이 무료예요.**

| | 무료 | 플러스 |
| --- | :---: | :---: |
| 가격 | 0원 | **월 4,900원** |
| 자료 업로드 | 월 2개 | 월 10개 |
| AI 질문 | 하루 3회 | 하루 20회 |

- **플러스 1명이 한 달에 약 2,300원을 남겨요.** 부가세, 결제 수수료, AI 비용(팀 AI 서버 실측 기준)을 뺀 금액이에요.
- **매출은 두 갈래예요.** 학생이 직접 구독하거나, 대학이 제휴로 대신 내요.
- **노선을 따라 넓혀요.** 1호선 대학가(약 9만 명) → 수도권 대학생(67.8만 명) → 전국(307만 명), 이후 출퇴근 직장인과 자격증 수험생으로 이어 가요.

| 확장 단계 | 대상 인원 | 연 구독 매출 시나리오 |
| --- | ---: | ---: |
| 🚇 1호선 | 대학 9곳 학부생 약 9만 명 | 약 1.6억 원 |
| 🏙️ 수도권 | 수도권 대학 재학생 67.8만 명 | 약 12억 원 |
| 🇰🇷 전국 | 고등교육 재적 학생 307만 명 | 약 54억 원 |

<sub>가정: 인원 × 유료 전환 3% × 월 4,900원 × 12개월 · 출처: 대학알리미(2025·2026), 교육통계(2026)</sub>

<details>
<summary><b>📊 IR 자료: 경쟁 서비스 · 해결 방식 · 수익 구조 · 시장</b></summary>
<br/>

<img src="docs/images/ir-competitors.png" alt="기존 서비스 비교" width="100%" />
<img src="docs/images/ir-solution.png" alt="통학이 막히는 네 곳에 맞춘 기능" width="100%" />
<img src="docs/images/ir-voice.png" alt="눈 감고 들어도 도착하면 한 단원이 끝나요" width="100%" />
<img src="docs/images/ir-pricing.png" alt="플러스 1명 한 달 손익" width="100%" />
<img src="docs/images/ir-market.png" alt="학생 구독과 대학 제휴로 노선을 따라 확장" width="100%" />

</details>

---

<a id="backend"></a>

## ⚙️ 이 저장소: 백엔드 API 서버

이 저장소는 SNS의 **Spring Boot 백엔드**예요. 사용자 · 통학 설정 · 과목 · 자료 · 단원 · 문제 · 학습 세션 · 오답을 저장하고, 자료 단원화와 AI 질문은 AI 서버(FastAPI)를 호출해 중계해요.

### 시스템 구성

```mermaid
flowchart LR
    FE["📱 프론트 (PWA · Vercel)"] -->|"구글 로그인"| AUTH["🔐 Supabase Auth"]
    FE -->|"API 요청 (JWT)"| BE["⚙️ Spring 서버 (Railway)"]
    AUTH -->|"JWT 검증 키"| BE
    BE -->|"저장 · 조회"| DB[("🗄️ Supabase Postgres")]
    BE -->|"파일 저장 · 삭제"| ST["📦 Supabase Storage"]
    BE -->|"단원화 · 문제 생성 · AI 질문"| AI["🤖 AI 서버 (FastAPI)"]
```

### 기술 스택

| 분류 | 사용 기술 |
| --- | --- |
| Language · Build | Java 21, Gradle |
| Framework | Spring Boot 4.1.2 (Web MVC, Data JPA, Security, OAuth2 Resource Server, Validation, Actuator) |
| Database | PostgreSQL (Supabase), Flyway 마이그레이션 (`ddl-auto: validate`) |
| Auth | Supabase Auth 구글 로그인 → ES256 JWT 검증 |
| Storage | Supabase Storage (자료 7일 자동 만료 · 정리) |
| API Docs | springdoc-openapi (Swagger UI, Swagger 안에서 구글 로그인 지원) |
| Deploy | Railway |

### 백엔드가 맡는 일

- **통학 맞춤 분량 계산**: 사용자가 입력한 편도 탑승 시간으로 학습 가능 시간과 문제 수를 정하고, 11분 미만이면 복습 모드로 바꿔요.
- **자료 업로드와 비동기 단원화**: 형식 · 용량을 검사해 Storage에 저장하고, AI 서버로 단원화 · 문제 생성을 요청한 뒤 상태를 추적해요. 실패하면 재시도할 수 있어요.
- **학습 세션**: 세션 생성 · 시작 · 종료, 응답 저장, 단답형 판정, 이어하기를 처리해요.
- **리포트 · 오답노트**: 세션 요약, 날짜별(KST) 정답률, 단원별 진도, 오답 목록과 재풀이를 집계해요.
- **AI 질문**: SSE로 답변을 중계하고 하루 질문 횟수 제한을 서버에서 지켜요.

### 주요 API

| 영역 | 엔드포인트 |
| --- | --- |
| 인증 · 사용자 | `/api/auth/me`, `/api/users/me`, `/api/users/me/nickname`, `/api/users/me/settings`, `/api/users/me/ai-quota` |
| 과목 | `/api/subjects`, `/api/subjects/{id}/categories` |
| 자료 | `/api/materials`, `/api/materials/{id}/status`, `/api/materials/{id}/retry` |
| 학습 세션 | `/api/sessions`, `/api/sessions/current`, `/api/sessions/{id}/start`, `/api/sessions/{id}/end` |
| 풀이 · 해설 | `/api/attempts`, `/api/answers/judge`, `/api/questions/{id}/explanation` |
| 리포트 · 오답 | `/api/sessions/{id}/report`, `/api/subjects/{id}/report`, `/api/subjects/{id}/wrong-notes` |

전체 명세는 운영 서버의 [Swagger UI](https://commute-study-backend-production.up.railway.app/swagger-ui/index.html)에서 볼 수 있어요.

### 빠른 시작

```bash
# 1. 환경변수 준비 (.env.example 을 복사해 Supabase · AI 서버 값 채우기)
cp .env.example .env

# 2. 실행 (Flyway 마이그레이션이 자동 적용됨)
./gradlew bootRun

# 3. 테스트
./gradlew test
```

> 환경변수 표기 규칙, Railway 배포, Swagger 구글 로그인, DB 스키마 운영, 시드 데이터는 **[백엔드 개발 가이드](docs/개발_가이드.md)** 에 정리되어 있어요.

### 문서

| 문서 | 내용 |
| --- | --- |
| [백엔드 개발 가이드](docs/개발_가이드.md) | 로컬 실행, 배포, Swagger 로그인, 프록시 진단, DB 운영, 시드 데이터 |
| [백엔드 개발 명세서](docs/백엔드_개발_명세서.md) | 범위, 시스템 구성, 인증, 설정값, 데이터 모델, API, 핵심 로직 |
| [AI 서버 ↔ 백엔드 API 명세](docs/AI_서버_백엔드_API_명세.md) | AI 서버 호출 요청 · 응답, 에러, 타임아웃 |
| [Git 컨벤션](CONVENTION.md) | 브랜치 · 이슈 · 커밋 · PR 규칙 |

---

<a id="team"></a>

## 👥 팀 오늘의노선

| 역할 | 이름 |
| --- | --- |
| 🎨 프론트엔드 | [박성수](https://github.com/PArksEoNgsOU) · [한서연](https://github.com/seoyn95) |
| ⚙️ 백엔드 | [유소영](https://github.com/1028ragon) · [김동현](https://github.com/hy-1un) |
| ✏️ 디자인 | 박예주 |
| 🤖 AI | [박일하](https://github.com/ParkIlha) |

<div align="center">
<br/>

**버려지는 이동시간을 성장의 시간으로.**

[🚀 스테이션 N 스터디 시작하기](https://commute-study-frontend.vercel.app/)

<sub>통계 출처: 대학알리미(2025·2026), 서울연구원(2023), 코레일 혼잡도(2018), 과기정통부 통신품질평가(2025), 서울교통공사 혼잡도(2026 3분기), 서울시 승하차(2025.10), 수도권 생활이동(2024), 교육통계(2026)</sub>

</div>
