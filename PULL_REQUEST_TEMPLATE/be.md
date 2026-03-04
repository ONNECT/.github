<!-- 제목 : feat(pay): ... / fix(webhook): ... / refactor(settlement): ... -->
<!-- 관련 이슈는 반드시 연결: "Closes #123" 또는 "Refs #123" -->

## 1) 관련 이슈
- Closes #
- Refs #

## 2) 작업 내용
- 

## 3) 변경 범위
### 포함(In)
- 

### 제외(Out)
- 

## 4) 변경 파일/모듈
- 

## 5) 설계/구현 메모
- 트랜잭션 경계:
- 동시성/락(해당 시): optimistic/pessimistic, unique constraint, 경쟁 조건
- 멱등성/중복처리(해당 시): idempotency key / unique index / outbox 적용 여부
- 외부 연동(해당 시): timeout / retry / backoff+jitter / circuit breaker 사용 여부(있으면 설정값)
- 성능 영향: 쿼리/인덱스 변경, 예상 QPS/latency 영향

## 6) 호환성 체크 (필수)
- API 계약: backward/forward compatible 여부, 변경점 요약
- DB 스키마: online 변경 여부, 롤백 가능성(DDL 포함 시 상세)
- 설정/시크릿: 신규 키 추가 여부(키 이름만 명시)

## 7) 테스트 증적 자료

### 테스트
- [ ] [시나리오 제목]
- 절차:
  1)
  2)
- 결과(로그/스크린샷 등):

### 성능(해당 시)
- [ ] 부하/프로파일링 결과 요약(전/후)

## 8) 배포/롤백 플랜
- 배포 타겟: Prod / PoC
- 배포 방식: manual / canary / blue-green / rolling (CI/CD 구성 전까지 manual 고정)
- 배포 예상일:
- 롤백 절차: 롤백 image tag 명시(DB 포함)

## 9) 최종 체크리스트
- [ ] 요구사항 반영
- [ ] 예외 처리/에러코드 정의
- [ ] 문서 업데이트(Runbook/README)
