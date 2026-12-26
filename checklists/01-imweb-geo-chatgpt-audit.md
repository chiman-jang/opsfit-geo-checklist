---
platform: Velog / 티스토리 / 브런치
canonical_source: https://opsfit.kr/ko/guides/imweb-geo-chatgpt-audit
target_keywords: [아임웹 GEO, GEO 최적화, ChatGPT 검색 노출, AI 검색 최적화, robots.txt, JSON-LD]
---

# 아임웹 사이트가 ChatGPT·Perplexity 추천에 안 나오는 5가지 기술 원인 (실측 체크리스트)

네이버·구글 검색에는 그럭저럭 잡히는데, ChatGPT나 Perplexity에 우리 업종 추천을 물어보면 경쟁사만 나오고 우리 사이트는 아예 언급조차 되지 않는 경우가 많습니다.

실제 중소기업·인테리어·로컬 브랜드의 아임웹(Imweb) 사이트를 라이브 크롤러로 진단해 보면, **콘텐츠 분량보다 기술적 차단과 문서 구조 결함 때문에 AI가 아예 읽지 못하는 경우**가 대부분입니다.

> **3줄 요약**
> 1. AI 검색 누락의 1순위 원인은 `robots.txt` AI 크롤러 차단(HTTP 403/Disallow)과 `JSON-LD` 구조화 데이터 누락입니다.
> 2. 소개·가격·사례가 JPG/PNG 통짜 이미지로만 들어가 있으면 Googlebot·OAI-SearchBot·PerplexityBot 모두 핵심 스펙을 읽지 못합니다.
> 3. `robots.txt` 허용 → `/llms.txt` 구성 → HTML 비교표·FAQ 텍스트 보강 → `Organization`/`FAQPage` JSON-LD 삽입 순으로 정비하면 2~4주 내 색인·인용 기반이 잡힙니다.

---

## 1. 아임웹 사이트에서 반복 포착되는 5대 GEO 병목

| 병목 유형 | 실측 증상 | AI·검색 엔진 영향 | 우선 조치 |
|---|---|---|---|
| **AI 봇 차단 / 미허용** | `robots.txt` Disallow 또는 WAF 403 응답 | `OAI-SearchBot`·`ClaudeBot`·`PerplexityBot` 수집 불가 | 관리자 SEO 설정에서 AI 검색 허용 및 WAF 예외 확인 |
| **통짜 이미지 본문** | 소개·가격·시공 사례가 이미지로만 존재 | 크롤러가 읽을 HTML 텍스트·표 0건 | 핵심 스펙·가격·절차를 HTML 텍스트·표로 병기 |
| **JSON-LD 누락** | `Organization`·`FAQPage` 스키마 미삽입 | 브랜드 엔티티·업종·지역·FAQ 구조 식별 실패 | 헤더 코드 삽입으로 페이지별 JSON-LD 추가 |
| **메뉴별 메타 중복** | 하위 페이지 Title/Description이 메인과 동일 | 구글·네이버 색인 중복 및 클릭률(CTR) 저하 | 핵심 메뉴 5~8개 고유 슬러그·메타 분리 |
| **외부 엔티티 단절** | 공식 사이트 외 카카오·블로그·SNS 정보 불일치 | AI가 제3자 교차 검증 근거를 찾지 못함 | `sameAs` 연결 및 브랜드명·주소·연락처 통일 |

---

## 2. AI 검색 엔진이 출처(Citation)로 잘 발췌하는 3가지 블록

ChatGPT Search, Perplexity, Google AI Overview는 막연한 홍보 문구보다 **기계가 바로 인용할 수 있는 결론-근거 블록**을 우선 가져갑니다. 아임웹을 새로 개발하지 않아도 기존 페이지 하단에 아래 3가지만 추가하면 구조 점수가 크게 올라갑니다.

1. **결론 우선 요약 (BLUF)**: 소제목(`H2`) 바로 아래 2~3문장에 대상 고객, 범위, 기간, 기준 금액을 숫자로 명시합니다.
2. **HTML 비교표 (`<table>`)**: 패키지 차이·절차·전후 수치를 이미지가 아닌 실제 HTML 표로 작성합니다.
3. **초기 HTML 노출 FAQ + `FAQPage` JSON-LD**: 비용·기간·진행 방식 FAQ 5~6개를 원시 HTML에 노출하고 JSON-LD 문구와 일치시킵니다.

---

## 3. 적용 전 1분 자가 점검 체크리스트

- [ ] `내도메인/robots.txt`에서 `OAI-SearchBot`, `GPTBot`, `ClaudeBot`, `PerplexityBot`, `Googlebot`, `Yeti` 차단 여부 확인
- [ ] `내도메인/sitemap.xml` 및 `/llms.txt` HTTP 200 응답 확인 후 구글 서치콘솔·네이버 서치어드바이저 제출
- [ ] 핵심 메뉴별 고유 Title(35~45자) · Description(80~110자) 분리
- [ ] 이미지 상세페이지 하단에 HTML 텍스트 요약·비교표·FAQ 추가
- [ ] 헤더 코드에 `Organization(sameAs 포함)` + `FAQPage` JSON-LD 삽입
- [ ] 정비 후 2~4주 뒤 표준 질문 8~10종으로 ChatGPT·Perplexity·Gemini 인용 변화 재측정

---

### 원문 및 1분 무료 실측 도구
- **전체 체크리스트·FAQ 원문 (OpsFit 실측 가이드):** https://opsfit.kr/ko/guides/imweb-geo-chatgpt-audit
- **우리 사이트 AI 크롤러 차단 여부 1분 무료 실측 (이메일 없이 1차 점수 확인):** https://opsfit.kr/ko#geo-check
