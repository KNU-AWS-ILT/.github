# 🏗️ ArchiMate, "나의 첫 간편 클라우드 서비스"

> 혼자서도 관리할 수 있는 서비스로 바꿔 주는 AI 클라우드 설계 플랫폼입니다!

## 📖 프로젝트 소개

바이브 코딩으로 서비스는 만들었지만,<br/>
서버 비용과 유지보수가 막막한 당신!
<br/>

**ArchiMate**는 몇 가지 질문만으로 팀 예산과 역량에 맞는 클라우드 서비스를 구성해 드립니다!
<br/>

나의 첫 서비스를 간편하게, 그리고 오랫동안 운영할 수 있도록<br/>
**AWS 구성도 3안(최소비용형·균형형·확장형), 월 예상 비용, 배포·운영 절차**를 한 번에!

---

## 🎯 문제 정의

바이브 코딩으로 서비스는 빠르게 만들 수 있지만,<br/>
배포·운영 단계에서 여전히 클라우드 지식이 필요!🫠
<br/>

우리 팀만의 예산에 맞게 역산해 주는 도구가 없어<br/>
먼저 클라우드 서비스를 설계해야 하고,<br/>
서비스 중 예상 밖의 청구서가 발생하는 상황!💀
<br/>

기존 서비스는 "무엇을 만들지 이미 아는 사람"을 전제로 운영하고 있었습니다.
<br/>

그래서 **ArchiMate**는 클라우드 서비스가 처음인 사용자도<br/>
몇 가지 질문만으로 클라우드 진입 장벽을 낮춥니다!

---

## 🎥 배포·시연 영상 링크

| 구분 | URL |
| :---: | :--- |
| **서비스 주소** | https://dclawjdtcvp1i.cloudfront.net (화면과 API를 CloudFront 한 주소에서 제공) |
| **시연 영상** | https://youtu.be/jE-e5oT6dxM |

## 📦 레포지토리

| 구분 | 레포지토리 | 내용 |
| :---: | :--- | :--- |
| **프론트엔드** | [ArchiMate-Frontend](https://github.com/KNU-AWS-ILT/ArchiMate-Frontend) | Next.js 정적 웹. 인터뷰, 3안 비교, 구성도 캔버스, 설정 가이드, 로그인 |
| **백엔드** | [ArchiMate-Backend](https://github.com/KNU-AWS-ILT/ArchiMate-Backend) | Python API. AI 3안 생성, 노드 설명, 월 비용 계산, 단가 동기화 |
| **인프라** | [ArchiMate-InfraStructure_IaC](https://github.com/KNU-AWS-ILT/ArchiMate-InfraStructure_IaC) | AWS CDK. 서버리스 인프라 전체를 코드로 관리 |

---

## ✨ 핵심 기능 (Key Feature)

### 1. 채팅형 요구사항 인터뷰

* **기능 소개**

   > 빈 입력창 대신 AI가 질문을 하나씩 건네고, 사용자는 보기를 골라 답합니다.<br/>
   > 서비스 종류, 동시 접속자 수, 월 예산, AWS 사용 경험, 저장할 데이터, 트래픽 패턴, 가용성, 자유 서술까지 총 8개 질문이고, 선택 질문은 건너뛸 수 있습니다.<br/>
   > 답을 마치면 요약표에서 확인하고, "여기부터 다시 답하기"로 이전 답을 고칠 수 있습니다.

* **UI 디자인**

   > ![채팅형 요구사항 인터뷰 화면](https://raw.githubusercontent.com/KNU-AWS-ILT/ArchiMate-Frontend/main/docs/images/readme/interview.png)

### 2. AI 아키텍처 3안 생성과 비교

* **기능 소개**

   > AI가 요구사항을 **최소비용형 / 균형형 / 확장형** 3가지 AWS 구성으로 바꾸고, 끝난 안부터 하나씩 화면에 보여 줍니다.<br/>
   > AI 출력은 JSON 스키마와 의미 검증(노드 연결, 그룹 계층 등)을 통과해야 하며, 실패하면 오류 내용을 알려 주고 자동으로 다시 만듭니다.<br/>
   > "3안 비교"에서는 월 비용(원·달러·환율), Free Tier 적용, 운영 난이도, 장단점, 성장 로드맵(사용자 1만 → 10만 명)을 한 표로 비교합니다.<br/>
   > 일부 안만 실패하면 그 안만 다시 시도할 수 있고, 하루 생성 횟수를 넘으면 내일 다시 시도하도록 안내합니다.

* **UI 디자인**

   > ![3안 생성 진행 상태](https://raw.githubusercontent.com/KNU-AWS-ILT/ArchiMate-Frontend/main/docs/images/readme/generating.png)
   >
   > ![3안 비교 모달](https://raw.githubusercontent.com/KNU-AWS-ILT/ArchiMate-Frontend/main/docs/images/readme/compare.png)

### 3. 월 예상 비용과 Free Tier 판별

* **기능 소개**

   > **AI는 가격을 추정하지 않습니다.** AI는 월 사용량만 정하고, 금액은 AWS 공식 단가로 계산합니다.<br/>
   > 단가는 매일 새벽 AWS Price List API에서 받아 오고, 받아 온 값이 이상하면 전날 단가를 그대로 씁니다.<br/>
   > 계산 대상은 Lambda, S3, DynamoDB, RDS, EC2, CloudFront, API Gateway, ALB, NAT Gateway, ElastiCache, ECS Fargate 11종이고, 예산을 넘는 안은 따로 표시합니다.

### 4. 구성도 캔버스와 설정 가이드

* **기능 소개**

   > 선택한 안을 AWS 서비스 아이콘으로 그린 구성도로 보여 줍니다. 리전·VPC·서브넷은 상자로 묶이고, 연결 흐름에 따라 자동으로 배치됩니다.<br/>
   > 오른쪽 설정 가이드는 배포 단계(계정 준비 → 데이터 저장소 → 화면 배포 → 운영)별로 할 일, 주의할 점, AWS 콘솔 경로를 알려 주고, 완료 체크와 진행률을 저장합니다.<br/>
   > 예산 알람(AWS Budgets)을 가장 먼저 설정하도록 안내해, 예상 밖의 청구서를 막습니다.<br/>
   > 구성도에서 서비스를 누르면 "왜 이 서비스인가요?", "대안은 무엇인가요?", 주의할 점, 서비스별 월 비용을 쉬운 한국어로 설명합니다.<br/>
   > 빈 캔버스에 서비스를 직접 놓고 연결해 보는 "새 캔버스"도 제공합니다.

* **UI 디자인**

   > ![구성도 캔버스와 설정 가이드, 서비스 설명](https://raw.githubusercontent.com/KNU-AWS-ILT/ArchiMate-Frontend/main/docs/images/readme/canvas-guide.png)
   >
   > ![새 캔버스(직접 구성) 화면](https://raw.githubusercontent.com/KNU-AWS-ILT/ArchiMate-Frontend/main/docs/images/readme/custom-canvas.png)

### 5. 로그인

* **기능 소개**

   > Amazon Cognito 호스팅 로그인 페이지로 로그인합니다(Authorization code + PKCE).<br/>
   > 생성 결과는 30일 동안 보관되어, 같은 주소로 다시 열어 볼 수 있습니다.

* **UI 디자인**

   > ![로그인 화면](https://raw.githubusercontent.com/KNU-AWS-ILT/ArchiMate-Frontend/main/docs/images/readme/login.png)

---

## 🖼️ 전체 서비스 UI

> ![3안 생성 직후 구성도 화면](https://raw.githubusercontent.com/KNU-AWS-ILT/ArchiMate-Frontend/main/docs/images/readme/overview.png)

---

## ⚙️ 전체 시스템 아키텍처

> ![ArchiMate 전체 시스템 아키텍처](images/architecture.png)

> 시드니 리전(`ap-southeast-2`)에 VPC 없이 **서버리스**로 구성하고, 인프라 전체를 AWS CDK 스택 하나로 관리합니다.<br/>
> (AWS 무료 플랜 계정은 시드니 리전만 쓸 수 있어서 서울 대신 시드니를 사용했습니다.)

<details>
<summary>텍스트로 보기</summary>

```text
브라우저
   │ HTTPS
   ▼
CloudFront ─┬─ /*     ─▶ S3 (프론트 정적 파일, 비공개)
            └─ /api/* ─▶ API Gateway (Cognito 로그인 확인)
                           ├─ 3안 생성·조회, 운영 절차 ─▶ generate Lambda ─┬─▶ DynamoDB (designs, prices)
                           │                                              └─▶ Amazon Bedrock (설계용 모델)
                           └─ 노드 설명               ─▶ explain Lambda  ─┬─▶ DynamoDB (designs, explanations)
                                                                          └─▶ Amazon Bedrock (설명용 소형 모델)

EventBridge (매일 새벽) ─▶ sync_prices Lambda ─▶ AWS Price List API ─▶ DynamoDB (prices)
AWS Budgets (월 30 USD) ─▶ 50%·80%·100% 이메일 알림
```

</details>

* **Frontend**: TypeScript, Next.js 16(정적 내보내기), React 19, React Flow, TanStack Query, Zustand, Tailwind CSS, Radix UI, zod, oidc-client-ts, Vitest
* **Backend**: Python 3.12, FastAPI(로컬·개발 서버), AWS Lambda, Pydantic v2, Amazon DynamoDB, Amazon Bedrock(Converse API), Google Gemini API(개발용), AWS Price List API, pytest, Ruff
* **Infra·IaC**: AWS CDK v2(TypeScript), CloudFront, S3, API Gateway, Lambda(ARM64), DynamoDB, Cognito, EventBridge, AWS Budgets, GitHub Actions(CI), Jest

---

## 🧑‍🤝‍🧑 기여자(Contributors)

| 이름(Name) | GitHub | Role |
| :---: | :--- | :--- |
| 허진수 | [HJTN](https://github.com/HJTN) | **PM, Web Front-End Engineer**<br/>• 일정·범위 관리, 팀 의사결정 정리, 발표·데모 준비<br/>• HTML 프로토타입으로 화면 디자인 결정<br/>• Next.js 화면 구현: 채팅형 인터뷰, 3안 선택·비교, 구성도 캔버스, 설정 가이드, 새 캔버스, 로그인<br/>• API 응답 검증(zod), 백엔드 계약 기반 타입 생성, 프론트 CI |
| 박소현 | [dev-sohyeon](https://github.com/dev-sohyeon) | **Back-End Engineer (API·비용)**<br/>• 3안 생성 작업·조회 API, 3안 비교 데이터 가공<br/>• 월 비용·Free Tier 계산, AWS Price List API 단가 동기화<br/>• DynamoDB 데이터 모델과 저장소, 사용자별 하루 생성 횟수 제한 |
| 신서연 | [syd348](https://github.com/syd348) | **Back-End Engineer (AI 생성)**<br/>• 인터뷰 질문과 아키텍처 JSON 스키마 설계<br/>• LLM 3안 생성 파이프라인: 프롬프트, 스키마·의미 검증, 재시도, 운영 절차 생성<br/>• 노드 설명 생성, LLM 제공자 분리(Mock·Gemini·Bedrock)<br/>• 대표 시나리오 5종 평가 |
| 지기석 | [jikiseok](https://github.com/jikiseok) | **Infra · IaC Engineer**<br/>• AWS CDK로 서버리스 인프라 전체 구성(CloudFront, S3, API Gateway, Lambda, DynamoDB, Cognito)<br/>• IAM 최소 권한, 단가 동기화 스케줄, AWS Budgets 비용 알람<br/>• IaC CI(타입 검사·테스트·synth)와 AWS 배포·삭제 |
