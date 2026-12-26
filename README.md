# OpsFit GEO · AEO · SEO & AI 자동화 실무 체크리스트 모음

네이버·NHN·카카오·야놀자·인터파크·레진코믹스 출신 시니어 개발진 스튜디오 **[OpsFit (옵스핏)](https://opsfit.kr/ko)**에서 실제 B2B 프로젝트와 라이브 크롤러 실측 데이터를 기반으로 정리한 오픈 체크리스트 저장소입니다.

- **공식 웹사이트:** https://opsfit.kr/ko
- **1분 무료 GEO · SEO 라이브 실측 체크기 (이메일 없이 1차 진단):** https://opsfit.kr/ko#geo-check
- **실측 기술 가이드 허브 (웹 원문 · 표 · FAQ):** https://opsfit.kr/ko/guides
- **카카오톡 채널:** [`@opsfit`](http://pf.kakao.com/_NxgukX)

---

## 포함 체크리스트 목록

| # | 주제 | 마크다운 체크리스트 | 웹 원문 (상세 비교표 · FAQ) |
|---|---|---|---|
| 01 | **아임웹(Imweb) ChatGPT · AI 검색(GEO) 5대 병목 점검** | [`01-imweb-geo-chatgpt-audit.md`](./checklists/01-imweb-geo-chatgpt-audit.md) | [가이드 원문 보기](https://opsfit.kr/ko/guides/imweb-geo-chatgpt-audit) |
| 02 | **커스텀 MCP 서버 구축 비용 & 사내 DB 4대 보안 아키텍처** | [`02-mcp-server-cost-security.md`](./checklists/02-mcp-server-cost-security.md) | [가이드 원문 보기](https://opsfit.kr/ko/guides/mcp-server-cost-architecture) |
| 03 | **바이브코딩(Cursor·Lovable·Bolt) 실배포 전 보안·RLS·결제 7대 점검** | [`03-vibecoding-production-checklist.md`](./checklists/03-vibecoding-production-checklist.md) | [가이드 원문 보기](https://opsfit.kr/ko/guides/vibecoding-production-checklist) |
| 04 | **카카오톡 채널 RAG AI 상담봇 환각 방지 · 5초 콜백 설계** | [`04-kakao-rag-chatbot-checklist.md`](./checklists/04-kakao-rag-chatbot-checklist.md) | [가이드 원문 보기](https://opsfit.kr/ko/guides/kakao-rag-chatbot-guide) |
| 05 | **n8n 셀프호스팅 비용 비교 & 무중단 Docker 운영 체크리스트** | [`05-n8n-self-hosting-checklist.md`](./checklists/05-n8n-self-hosting-checklist.md) | [가이드 원문 보기](https://opsfit.kr/ko/guides/n8n-self-hosting-automation) |
| 06 | **영수증·카드내역 AI 경비정리 구글시트 OCR·중복방지 설계** | [`06-ai-expense-sheet-automation.md`](./checklists/06-ai-expense-sheet-automation.md) | [가이드 원문 보기](https://opsfit.kr/ko/guides/ai-expense-sheet-automation) |

---

## AEO · GEO · SEO 빠른 점검 기준 (요약)

### 1. SEO (검색엔진 색인 기반)
- [ ] `https://` 단일 정식 도메인 + `www`/구경로 `308` 영구 리다이렉트
- [ ] 모든 페이지 초기 SSR HTML에 `H1` 1개, 고유 `title`(35~45자)·`description`(80~115자)·`canonical`·`og:image`(1200×630)
- [ ] `robots.txt` · `sitemap.xml` HTTP `200 OK` 및 Google Search Console · 네이버 서치어드바이저 등록

### 2. AEO (Google AI Overview · 네이버 AI 브리핑 답변 발췌)
- [ ] 핵심 글 상단에 3줄 결론 우선 요약(BLUF) 배치
- [ ] 가격·범위·전후 비교 데이터를 이미지가 아닌 시맨틱 HTML `<table>`로 작성
- [ ] `<details>` 등 초기 HTML에 답변이 포함된 SSR FAQ + 동일 문구의 `FAQPage` JSON-LD

### 3. GEO (ChatGPT · Perplexity · Gemini · Claude 인용)
- [ ] `OAI-SearchBot`, `GPTBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended` 전원 HTTP `200 OK`
- [ ] `/llms.txt` 공식 요약·핵심 가이드·서비스·연락처 구조화 제공
- [ ] `Organization` (`sameAs`, `legalName`, `address`, `logo`) + `WebSite` + `Article`/`Service` 스키마 정합성

---

## 라이선스 및 문의
- 본 저장소의 체크리스트는 실무 참고 및 사내 점검 목적으로 자유롭게 활용하실 수 있습니다 (출처 표기 권장: [OpsFit](https://opsfit.kr/ko)).
- 기술 진단·구축 문의: `hello@opsfit.kr` / https://opsfit.kr/ko#quote
