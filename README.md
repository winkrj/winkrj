<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="홍승준 · Backend Developer — Java, Kotlin, Spring, SQL, Kafka" width="100%">
</picture>

서비스의 요구를 데이터 모델과 코드로 옮기고, 성능과 정합성을 실험으로 확인합니다.  
반복되는 개발 문제는 원인을 기록하고, 다시 사용할 수 있는 도구로 정리합니다.

## 프로젝트

### [Game History Lab](https://github.com/winkrj/game-history-lab)

게임 이력 조회의 병목을 줄이고, 조회용 데이터의 생성·복구·동기화를 검증한 프로젝트입니다.

- 100만 건의 게임 데이터로 JOIN 조회와 Read Model을 비교했습니다.
- Batch 중단 후 재시작, 부분 재처리, CDC 전환 중 변경 누락을 실험했습니다.
- 주기 작업의 한계를 확인한 뒤 Debezium과 Kafka를 도입했습니다.

`Kotlin` `Spring Boot` `MySQL` `Spring Batch` `Debezium` `Kafka`  
[설계와 실험 결과](https://github.com/winkrj/game-history-lab/blob/master/docs/final-comparison.md) · 로컬 비교 실험

### [카츠랭](https://github.com/winkrj/katsurank)

한 사람이 한 가게에 투표하고, 표를 옮길 수 있는 서울 돈카츠 랭킹 서비스입니다.

- 1인 1표 규칙을 DB 제약과 트랜잭션으로 구현했습니다.
- 인증, 투표 이력, 지도 UI, 배포까지 제품의 흐름을 연결했습니다.
- 반복 조회의 병목을 측정하고 캐시와 SSE를 실험하고 있습니다.

`Java` `Spring Boot` `PostgreSQL` `React` `AWS`  
[서비스](https://www.katsurank.kr) · [기술적 의사결정](https://github.com/winkrj/katsurank/blob/main/docs/10_technical_decisions.md) · [V1 통합 진행 현황](https://github.com/winkrj/katsurank/blob/main/docs/09_current_status.md)

## 개발 도구

레거시 이관과 반복 개발에서 확인한 문제를 작은 도구로 정리합니다.

| 도구 | 역할 |
| --- | --- |
| [AI Legacy Migration Kit](https://github.com/winkrj/ai-legacy-migration-framework-kit) | 레거시 분석, 스펙 승인, 구현과 검증을 연결하는 개발 플러그인 |
| [Migration Validator CLI](https://github.com/winkrj/legacy-migration-validator-cli) | 이관 문서의 구조와 승인 기록의 일관성을 검사하는 TypeScript CLI |
| [Agent Engineering Kit](https://github.com/winkrj/agent-engineering-kit) | 구현·리뷰·프로젝트 준비 절차를 재사용하는 개인 개발 플러그인 |

## 일하는 방식

- 기술을 선택한 이유와 감수한 비용을 함께 기록합니다.
- 정상 동작뿐 아니라 실패 후 복구와 데이터 일치를 확인합니다.
- 확인한 결과와 아직 검증하지 못한 범위를 구분합니다.

---

[Email](mailto:ghdgn22@gmail.com)
