# 띱 (DDIP) · 위치 기반 배달 주문·결제·배차 플랫폼 (KDT 정규프로젝트 2)

고객 앱에서 주문·결제하면 업주 웹에 실시간으로 주문이 뜨고, 접수·조리 완료가 고객 화면에 바로 반영되는 배달 플랫폼입니다.
백엔드는 고객·업주·배달·매장 관리 **Spring Boot 서버 4개**로 나눠 개발하고 있습니다.

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.11.25 ~ 진행 중 (Sprint 2) |
| 팀 | 5명 |
| 내 역할 | 업주 영역 백엔드 + 점주 웹 : **입점·가게 정보, 실시간 주문 접수·거절·조리 완료, 가게 소개·알림·임시 휴무, 고객 메뉴판 Redis 캐시(부하 테스트 Before/After)** |
| 백엔드 | Java 17 · Spring Boot 4.1 · Spring Data JPA · Spring Security · Flyway · MySQL · Redis · SSE |
| 프론트 | 업주 웹 React 19 · TypeScript · Vite / 고객 앱 Flutter |
| 외부 API | Toss Payments · FCM · Kakao 로컬(주소 → 좌표) |
| 측정·운영 | Prometheus · Grafana · k6 · Docker Compose · GitHub Actions |
| 협업 | Git / GitHub · Jira · Confluence · Figma |
| 원본 저장소 | [main2-delivery/backend](https://github.com/main2-delivery/backend) · [main2-delivery/owner-web](https://github.com/main2-delivery/owner-web) · [main2-delivery/customer-app](https://github.com/main2-delivery/customer-app) |

> 이 저장소는 세 팀 저장소의 `develop` 브랜치를 커밋 기록 그대로 `backend/` · `owner-web/` · `customer-app/` 폴더로 합친 사본입니다. 기록에 남아 있던 Firebase 웹 API 키는 기록에서 지웠습니다. 프로젝트가 진행 중이라 2026.12.08 시점 사본입니다.

![고객 앱(가게·주문 현황)과 업주 웹(새 주문 팝업)](backend/docs/images/main.png)

## 폴더 구성

```txt
backend/       Spring Boot 멀티 모듈 서버 4개 (원본 : main2-delivery/backend)
owner-web/     업주 웹 · React / TypeScript (원본 : main2-delivery/owner-web)
customer-app/  고객 앱 · Flutter (원본 : main2-delivery/customer-app)
```

## 시연

고객이 주문하면 업주 화면에 바로 뜨고, 업주가 접수·조리 완료를 누르면 고객 화면이 그 자리에서 바뀝니다. 왼쪽은 고객 앱, 오른쪽은 업주 웹입니다.

![주문 → 실시간 접수 → 조리 완료](backend/docs/images/demo.gif)

## 내가 맡은 것

| 기능 | 내용 |
| --- | --- |
| 입점·가게 정보 | 입점 신청(주소 → 좌표 자동 변환), 가게 정보 수정, 영업 상태 |
| 실시간 주문 접수 | 고객 주문 이벤트를 업주 웹에 SSE로 전달, 접수·거절·조리 완료, 접수 시 조리 예상 시간 |
| 가게 소개·알림·임시 휴무 | 소개·공지 저장, 기간을 정한 임시 휴무 등록·해제 (휴무 중 여부는 저장하지 않고 조회 시 계산) |
| 고객 메뉴판 캐시 | 메뉴판을 가게 단위로 Redis 캐시, 메뉴가 바뀌면 **DB 커밋 뒤** 그 가게 캐시 삭제 |
| 점주 웹 | 주문 접수 화면, 가게 정보·메뉴 화면 연동 |

## 기술적 고민과 해결

### 고객 메뉴판 조회 병목 — Redis 캐시로 커넥션 풀 대기 없애기

- **문제** 동시 사용자 600명이 메뉴판(메뉴 157개)을 조회하자 서버 p95가 **2.61초**까지 늘었습니다. 쿼리 자체는 13ms였고, 서버 시간의 약 95%가 **DB 커넥션 풀(10개)을 얻으려고 줄 서는 시간**이었습니다.
- **해결**
  - 고객 서버가 메뉴판을 `menu-board:{storeId}` 키로 Redis에 10분 저장하고, 캐시에 있으면 DB·커넥션을 전혀 쓰지 않습니다 (`@Transactional`을 빼서 커넥션을 미리 잡지 않음).
  - 업주 서버는 메뉴를 바꾸는 7곳(등록·수정·삭제·품절·숨김·대표·복사)에서 **트랜잭션 커밋 뒤에만** 캐시를 지웁니다. 커밋 전에 지우면 그 사이 요청이 옛 값을 다시 캐시할 수 있기 때문입니다. 롤백되면 지우지 않습니다.
  - Redis가 죽어도 예외 없이 DB로 응답하고, TTL 10분을 안전장치로 둡니다.
- **결과** (k6 600명, 3분 유지, 노트북 한 대 로컬 측정)

| 항목 | Before | After |
| --- | --- | --- |
| 초당 처리량 | 약 234 | **약 583** (2.5배) |
| 서버 평균 응답 | 854ms | **11.1ms** |
| 서버 p95 | 2.61s | **11.5ms** |
| DB 커넥션을 기다리는 요청 | 평균 187 | **0** |
| 5XX | 0 | 0 |

![메뉴판 캐시 Before / After (Grafana)](backend/docs/images/menu-board-cache-before-after.png)

> 인기 가게 하나를 계속 조회한 경우라 캐시에 가장 유리한 조건입니다.

## 시스템 구성

![띱 시스템 구성도](backend/docs/images/architecture.png)

| 모듈 | 역할 | 포트 |
| --- | --- | --- |
| `common` | 공통 응답·예외, 인증 필터, 서버 간 REST 호출 | - |
| `core-domain` | 공용 엔티티, Flyway 마이그레이션, 주문 이벤트 | - |
| `customer-server` | 고객 API (주소·가게·장바구니·주문·결제·리뷰·알림) | 8081 |
| `owner-server` | 업주 API (입점·가게·메뉴·주문 접수·리뷰 답글·휴무) | 8082 |
| `delivery-server` | 배차·배달 (로봇, 배달 단계) | 8083 |
| `store-server` | 매장 관리 시스템 (매장별 스키마, 재고·재료) | 8084 |

## 실행 방법

각 폴더의 README를 따릅니다.

- 백엔드 : [backend/README.md](backend/README.md) — `docker compose up -d` 후 서버별 `./gradlew :<서버>:bootRun`
- 업주 웹 : [owner-web/README.md](owner-web/README.md) — `npm install` → `npm run dev`
- 고객 앱 : [customer-app/README.md](customer-app/README.md) — `flutter pub get` → `flutter run -d chrome`
