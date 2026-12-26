---
platform: Velog / 티스토리 / 브런치
canonical_source: https://opsfit.kr/ko/guides/vibecoding-production-checklist
target_keywords: [바이브코딩 배포, 바이브코딩 보안, Cursor 배포 에러, Lovable Supabase RLS, 결제 웹훅 검증]
---

# 바이브코딩(Cursor·Lovable·Bolt) 앱 출시 직전 터지는 5대 보안·배포 결함과 7가지 체크리스트

Cursor, Claude Code, Lovable, Bolt로 80%까지 빠르게 만든 MVP를 막상 실제 서비스로 배포하려 하면 로컬에서는 멀쩡하던 앱이 프로덕션 빌드·보안·결제 단계에서 멈추는 경우가 매우 많습니다.

실제 바이브코딩 프로젝트들을 실배포 직전에 감사(Audit)하면서 가장 반복적으로 발견한 **5대 결함 패턴**과 **출시 전 7가지 필수 체크리스트**를 공유합니다.

> **3줄 요약**
> 1. 로컬 `npm run dev` 통과와 상용 배포(`next build` + 보안)는 전혀 다른 단계입니다.
> 2. 가장 위험한 사고는 프론트 번들에 OpenAI/Supabase Service Role 키가 노출되거나, DB RLS(Row Level Security)가 꺼져 타인 데이터가 그대로 열리는 결함입니다.
> 3. 기존 UI 코드를 처음부터 갈아엎지 않아도 보안·결제·빌드 경계 7개 항목만 격리 보강하면 1~3일 내 안전 출시가 가능합니다.

---

## 1. 바이브코딩 프로젝트 5대 반복 결함 패턴

| 결함 영역 | 대표 증상 | 방치 시 위험 | 실무 해결 기준 |
|---|---|---|---|
| **API 키 프론트 노출** | `NEXT_PUBLIC_*` 또는 브라우저 코드에 비밀키 하드코딩 | 타인이 키를 탈취해 LLM 요금 폭탄·DB 장악 | 서버 Route Handler 이전 + 기존 키 즉시 재발급 |
| **DB 권한(RLS) 미설정** | Supabase RLS OFF 또는 `using(true)` 전체 허용 | 브라우저 콘솔 한 줄로 전체 회원·결제 조회 | 테이블별 `auth.uid()` 기반 RLS 정책 및 테스트 |
| **결제 검증 부재** | 프론트 결제 성공 콜백만 믿고 DB 결제 완료 처리 | 금액 변조·위조 요청으로 무료 결제 통과 | 서버 PG 승인 API + DB 가격 대조 + 웹훅 멱등 처리 |
| **프로덕션 빌드 실패** | `dev`는 되지만 `next build` 타입·하이드레이션 에러 | Vercel 배포 불가 또는 모바일 화면 깨짐 | `tsc --noEmit` · strict 빌드 통과 및 SSR/CSR 분리 |
| **API 무방비 노출** | AI 호출 API에 인증·Rate Limit 없음 | 봇 무한 호출로 토큰 과금 폭발 | 세션 검증 + IP/계정당 `429` 제한 + 입력 길이 상한 |

---

## 2. 출시 전 필수 7대 체크리스트

1. 브라우저 번들(`Network`/`Sources`)에 OpenAI·Supabase Service Role·PG 시크릿 키가 **0건**인지 검사
2. 모든 사용자·결제·주문 테이블에 **RLS 또는 서버 세션 소유권 검증** 활성화 확인
3. PG 결제 금액이 프론트 요청값이 아닌 **서버 DB 상품 가격**과 대조되는지 검증
4. AI API·폼 엔드포인트에 **IP/사용자별 Rate Limit(429)** 및 입력값 검증 적용
5. `npx tsc --noEmit && npm run build` 에러 0건 통과 확인
6. 커스텀 도메인 HTTPS, 개인정보처리방침·이용약관·사업자 푸터, `og:image` 확인
7. 에러 로그 수집(Vercel Logs/Sentry) 및 환경변수 목록·DB 백업 인수 문서 확보

---

### 원문 및 상세 안내
- **전체 체크리스트·FAQ 원문 (OpsFit 실측 가이드):** https://opsfit.kr/ko/guides/vibecoding-production-checklist
- **OpsFit 바이브코딩 오류수정·배포·보안 마감 안내:** https://opsfit.kr/ko/services/vibecoding
