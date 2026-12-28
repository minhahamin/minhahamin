<!-- [github-profile-README.md](https://github.com/user-attachments/files/36921769/github-profile-README.md) -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,100:06B6D4&height=200&section=header&text=Hong%20Minha&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=AI%20Agent%20%7C%20Full-Stack%20Developer&descAlignY=58" width="100%" alt="header" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=6366F1&center=true&vCenter=true&width=700&lines=Full-Stack+Developer+%28React+%C2%B7+Node.js+%C2%B7+Spring%29;Building+AI+Agents+with+LangGraph;LLM+%C2%B7+RAG+%C2%B7+Function+Calling;Tracing+logs+to+the+root+cause" alt="typing" />

</div>

# 👋 안녕하세요, 개발자 홍민하입니다

**LangGraph 기반 AI 에이전트를 만드는 풀스택 개발자**

로그 속의 단서를 추적해 문제의 뿌리를 해결하고,<br>
LLM · RAG · AI Agent로 실제로 동작하는 서비스를 만듭니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=vercel&logoColor=white)](https://portfolio-korit.vercel.app/)
[![Email](https://img.shields.io/badge/Email-03C75A?style=flat-square&logo=naver&logoColor=white)](mailto:hlkm1667haha@naver.com)

## 🙋 About Me

- 🎓 컴퓨터공학 전공
- 💼 풀스택 웹 개발자 2년차: 프론트엔드, 백엔드, 배포까지 서비스 전체 흐름 구현
- 🤖 개인 프로젝트 8개 개발 및 배포 (AI 에이전트 4개 포함)
- 📚 [이스트캠프] AI 휴먼 과정 수료 (2026.06 ~ 2026.11): 멀티모달 · TTS/STT · 프롬프트 엔지니어링 · RAG

## 🚀 Personal Projects

### 🤖 AI Agent

| 프로젝트 | 설명 | 핵심 기술 | 링크 |
|---|---|---|---|
| 🏢 **AI Agent Company** | 목표 한 줄을 입력하면 CEO · Planner · Developer · Reviewer · Reporter 5개 에이전트가 협업해 보고서를 작성하는 멀티에이전트 플랫폼 | LangGraph · FastAPI · Next.js · PostgreSQL | [Demo](https://ai-agent-company-production.up.railway.app/) · [Repo](https://github.com/minhahamin/ai-agent-company) |
| 💰 **PennyWise** | 카드 CSV · 영수증 사진을 LLM이 분류·분석해 예산 알림과 절약 팁을 제공하는 재무 에이전트 | LangGraph · FastAPI · Vision LLM · React · Recharts | [Demo](https://pennywise-production-9cf8.up.railway.app/) · [Repo](https://github.com/minhahamin/PennyWise) |
| 🏭 **ERPilot (SmartERP)** | 자연어로 ERP 데이터를 조회하고 사내 문서를 검색하는 AI Copilot 결합 B2B SaaS | NestJS · Prisma · PostgreSQL · Gemini Function Calling · RBAC | [Demo](https://smart-erp-fe-production.up.railway.app/) · [Repo](https://github.com/minhahamin/SmartERP) |
| 🧭 **LearnPath** | 실제 웹 검색 결과에만 근거해 학습 로드맵을 만드는 ReAct 기반 큐레이터 (환각 URL을 코드로 차단) | ReAct · Gemini · Tavily · FastAPI · React Query | [Demo](https://frontend-production-c5ba.up.railway.app/) · [Repo](https://github.com/minhahamin/LearnPath) |

### 🧩 Web Service

공통 스택: **FastAPI · SQLAlchemy · SQLite · React · TypeScript · Vite**

| 프로젝트 | 설명 | 구현 포인트 | 링크 |
|---|---|---|---|
| 🛒 **Mallo Shopping** | 말하듯 검색하는 쇼핑몰과 관리자 페이지 | 문장에서 가격·카테고리 추출 후 2-gram vector 유사도 정렬 (검색어 50개 평가: 가격 88%, 카테고리 90%), 조건부 UPDATE로 초과 판매 방지 | [Demo](https://mallo-shopping.onrender.com/) · [Repo](https://github.com/minhahamin/mallo-shopping) |
| 🏥 **새봄의원 예약·EMR** | 예약 → 접수 → 진료 기록 → 처방으로 이어지는 병원 시스템 | 부분 유니크 인덱스로 중복 예약 방지, 역할별 접근 제어와 감사 로그, AI SOAP 초안 (Claude API, 선택) | [Demo](https://saebom-hospital.onrender.com) · [Repo](https://github.com/minhahamin/saeBom-hospital) |
| 🏗️ **온결 ERP** | 발주·생산·출고·급여·회계를 하나로 이은 ERP | 말로 조회하고 발주 초안을 만드는 AI 도우미. AI는 해석만 하고 조회·권한·계산은 서버가 처리 | [Demo](https://ongyeol-erp.onrender.com) · [Repo](https://github.com/minhahamin/onGyeol-erp) |
| ✍️ **써봄** | 광고주와 블로거를 잇는 체험단 서비스 | 100명이 10자리에 동시 신청해도 10명만 선정되는지 테스트, 포인트 원장, AI 리뷰 1차 검수 | [Demo](https://sseobom-tssj.onrender.com) · [Repo](https://github.com/minhahamin/sseo-bom) |

> 💤 Web Service 데모는 무료 서버라 첫 접속에 1분쯤 걸릴 수 있습니다.

## 💼 Work Experience

### 🏭 MES 생산관리 시스템 (5개 제조사 납품)

기준정보 · 영업 · 생산 · 품질 · 자재를 통합 관리하는 제조 현장 MES

- **주요 기능:** 생산 계획, 작업 지시, 재고, HACCP 온도일지, KPI 불량률, LOT 발급, 권한 관리
- **Stack:** Java · Spring · MyBatis · Oracle · JSP / React · Node.js · NestJS · MariaDB

### 🦺 SafeWith 현장 안전관리 SaaS

현장 운영 · 안전 점검 · 근로자 · 협력사를 통합 관리하는 플랫폼

- **주요 기능:** 위성 GIS 관제 대시보드, 보호구 지급 관리, 위험성 평가, RBAC 권한 관리
- **Stack:** Next.js · React · Node.js · Express · PostgreSQL · REST API · JWT

## 📈 Impact

| 프로젝트 | 성과 | 해결 방법 |
|---|---|---|
| MES | ⚡ 대용량 생산 이력 조회 **5.2s → 0.28s** (95%↓) | 복합 인덱스, N+1 제거, 서버 페이징 |
| MES | 🚀 대시보드 로딩 **3.5s → 0.8s** (77%↓) | `Promise.all` 병렬 호출 |
| MES | 🔒 LOT 번호 중복 **0건** | DB 시퀀스 + UNIQUE 인덱스 + 재시도로 Race Condition 해결 |
| SafeWith | 🔑 점검 일지 작성 중 세션 단절 **0건** | Axios Interceptor로 401 감지 후 Refresh Token 자동 재발급 |

## 🛠 Tech Stack

**Frontend**<br>
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Backend**<br>
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Database**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

**AI / Agent**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-FF6F00?style=flat-square)
![Function Calling](https://img.shields.io/badge/Function_Calling-4285F4?style=flat-square)

**Infra**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

## 📚 Development Philosophy

> 좋은 개발자는 코드를 작성하는 사람이 아니라 문제를 해결하는 사람이라고 생각합니다.<br>
> 로그에서 단서를 찾고, 임시방편이 아닌 근본 원인을 해결해 사용자의 일상을 지킵니다.

<img src="./footer.svg" width="100%" alt="footer" />
