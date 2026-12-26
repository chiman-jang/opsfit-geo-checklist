# n8n 셀프호스팅 비용 비교 & 무중단 운영 체크리스트

> **원문 (상세 비교표 · FAQ):** https://opsfit.kr/ko/guides/n8n-self-hosting-automation

## 핵심 요약
1. 워크플로 실행량이 늘수록 Zapier·Make·n8n Cloud 월 구독료가 급증하지만, 사내 VPS/클라우드에 Docker로 **n8n을 셀프호스팅**하면 월 1만~2만 원대 서버비로 사실상 무제한 실행이 가능합니다.
2. 단순 컨테이너 실행만으로는 인증서 만료·디스크 풀·웹훅 중복 장애가 발생하므로 설치 첫날 **자동 SSL · 일일 백업 · 전역 Error Workflow · 중복 방지**를 함께 세팅해야 합니다.

## 도입·운영 6대 체크리스트
- [ ] 월간 실행량 및 사내 보안 요건에 따라 VPS/AWS/NCP 셀프호스팅 여부 결정
- [ ] 전용 서브도메인 + 자동 SSL(Caddy/Nginx) 및 `N8N_ENCRYPTION_KEY` 안전 백업 확보
- [ ] 실행 로그 자동 정리(`EXECUTIONS_DATA_MAX_AGE`) 설정으로 디스크 고갈 방지
- [ ] 전역 에러 워크플로(`Error Trigger`)를 슬랙·이메일·텔레그램 알림에 연결
- [ ] 외부 API 실패·웹훅 중복 수신에 대비한 재시도 및 고유 키 검증 노드 포함
- [ ] 구축 완료 후 워크플로 JSON 백업본과 사내 담당자용 운영 매뉴얼 확보

- 관련 서비스 안내: https://opsfit.kr/ko/services/n8n-automation
