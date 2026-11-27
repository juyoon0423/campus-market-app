# Campus Market

> 대학교 이메일로 인증한 학생끼리만 거래하는 교내 중고거래 서비스입니다.
>
> 상품 등록과 검색, 카카오맵 거래 장소 지정, 실시간 채팅, 거래 완료까지 혼자 설계하고 구현했습니다.
> 기능을 만든 뒤에는 AI 코드 리뷰로 나온 동시 요청, 캐시, 보안 문제를 테스트로 재현해 확인하고 고쳤습니다.

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.04 ~ 2026.05 기능 개발, 이후 리팩토링과 보안 점검 |
| 인원 | 1인 (백엔드, 프론트엔드 전체) |
| 백엔드 | Java 21, Spring Boot 4, Spring Data JPA, QueryDSL, Spring Security, JWT, OAuth2(카카오), WebSocket(STOMP, SockJS), Redis, MySQL |
| 프론트엔드 | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, Axios, STOMP.js, SockJS |
| 외부 연동 | 카카오 로그인, 카카오맵, Google Gemini API, Gmail SMTP |
| 테스트 | JUnit 5 (17개 클래스, 50개 케이스. 그중 진단과 측정용 2개 클래스는 평소 건너뜀), Vitest, k6 |
| 실행 환경 | 배포 환경 없음, 로컬 실행 기준 |

### 핵심 결과

| 문제 | 수정 전 | 수정 후 |
| --- | --- | --- |
| 거래 완료 동시 요청 2건 | 둘 다 성공, 구매자가 조용히 바뀜 | 정확히 1건만 성공, 나머지는 거부 |
| 좋아요 동시 20건 (로컬 재현, 3회 반복) | `likeCount` 1, 저장 row 2~3건, 17~18건 데드락 실패 | 20건 모두 반영 |
| 좋아요 동시 20건 × 50라운드 (Docker MySQL 9.1, 3회 중앙값) | 데드락 1,971건, 응답 p95 195.7ms | 데드락 0건, 응답 p95 56.0ms |
| 동시 조회 100건 (서비스 계층) | 93~94건 실패 | 0건 |
| 채팅방 동시 생성 10건 | 중복 생성 가능 | 정확히 1개 |
| 상품 변경 직후 홈 목록 캐시 테스트 50회 반복 | 12/50회 실패 | 0/50회 |
| 모바일 메인 LCP (Lighthouse 3회 중앙값) | 13.51초 | 3.46초 |
| 보안 점검 | 채팅 메시지 위조, 타인 채팅 열람 등 7개 항목 | 항목별 수정과 테스트 ([4번](#4-보안-취약점-점검과-수정)) |

<br>

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| **대학 이메일 인증** | 학교 도메인 이메일로 인증 코드를 보내고 5분이 지나면 만료. 재학생만 가입 |
| **카카오 로그인** | 백엔드가 카카오와 직접 통신해 JWT를 발급하므로 프론트엔드에 카카오 토큰이 노출되지 않음 |
| **상품 등록, 수정, 검색** | 이미지 여러 장 업로드, 키워드와 카테고리, 판매 상태 필터, 페이지네이션 |
| **거래 희망 장소** | 판매자가 카카오맵에서 장소를 찍으면 주소가 자동 입력되고, 구매자는 상세 페이지 지도에서 확인 |
| **실시간 1:1 채팅** | WebSocket(STOMP), 연결할 때 JWT로 사용자 인증 |
| **찜하기, 거래 완료** | 동시 요청에서 데이터가 틀어지지 않도록 락 적용 ([1번](#1-동시-요청에서-거래-좋아요-조회수-데이터가-틀어지는-문제)) |
| **AI 판매글 도우미** | Gemini API로 판매글 초안 작성과 부적절한 게시글 필터링. API 키를 지키려고 서버에서만 호출 |
| **리뷰와 신뢰 점수** | 거래 완료 후 구매자가 판매자를 평가하고, 평균 평점은 DB 집계 쿼리로 계산 |

<br>

## 아키텍처

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
    FE["Next.js 16 프론트엔드<br/>(브라우저에서 실행)"]
    API["Spring Boot 4 API"]
    DB[("MySQL")]
    R[("Redis<br/>홈 목록 캐시")]
    FS[("로컬 디스크<br/>업로드 이미지")]
    K["카카오<br/>로그인, 지도"]
    G["Gemini API"]
    M["Gmail SMTP"]

    FE -- "REST + JWT" --> API
    FE -- "STOMP over SockJS" --> API
    FE -- "지도 JS SDK" --> K
    API -- JPA --> DB
    API -- "캐시 조회" --> R
    API -- "파일 저장" --> FS
    API -- OAuth2 --> K
    API -- REST --> G
    API -- SMTP --> M
```

- **인증**: HTTP 요청은 `JwtAuthenticationFilter`, WebSocket은 `StompAuthChannelInterceptor`가 CONNECT 때 JWT를 검증합니다.
- **외부 API는 서버에서 호출**: Gemini, Gmail, 카카오 OAuth는 백엔드가 호출해서 키가 브라우저로 나가지 않습니다. 브라우저에서 직접 불러오는 건 카카오맵 JS SDK뿐입니다.
- **Redis**: 홈 목록(검색 첫 페이지) 캐시에만 씁니다. TTL은 10분입니다.
- **예외 응답**: `GlobalExceptionHandler`가 락 충돌은 409, 입력값 검증 실패는 400으로 돌려줍니다.

<br>

## 핵심 문제 해결

### 1. 동시 요청에서 거래, 좋아요, 조회수 데이터가 틀어지는 문제

**문제**

- `completeTrade`(거래 완료)가 락이나 상태 확인 없이 구매자를 덮어썼습니다. 두 구매자가 동시에 누르면 둘 다 성공하고, 나중에 커밋된 사람으로 구매자가 바뀌었습니다.
- 좋아요 20건을 동시에 보내면 `likeCount`는 1, `product_like` row는 2~3건만 남고 17~18건이 InnoDB 데드락으로 실패했습니다(로컬 MySQL, 3회 반복).
- 같은 상품의 상세 조회를 동시에 호출하면 대부분 낙관적 락 충돌로 실패했습니다.

`ExecutorService`와 `CountDownLatch`를 쓴 동시 요청 테스트로 셋 다 재현했습니다.

**원인**

- 좋아요 INSERT의 **FK 검사가 부모인 상품 행에 공유 락(S)** 을 걸고, 이어지는 `like_count` UPDATE가 같은 행에 배타 락(X)을 요청합니다. 두 트랜잭션이 각자 S를 쥔 채 X를 기다려 데드락이 납니다.
  - `SHOW ENGINE INNODB STATUS`에 남은 데드락 약 516건이 모두 이 패턴이었습니다.
  - `performance_schema.data_locks`에서 S 락이 FK 검사에서 생긴다는 것이 드러났고, 두 세션 재현은 5/5회 데드락, FK 검사만 끈 대조군은 3/3회 정상이었습니다.
  - 락을 얻는 단계에서 막히기 때문에 `@Version` 비교까지 가지 못합니다. INSERT 뒤에 원자적 UPDATE(`like_count = like_count + 1`)를 써도 데드락은 그대로입니다.
- 조회수는 엔티티를 수정하는 방식이라 좋아요가 쓰는 `Product.version`까지 올리고 있었습니다.

**해결**

| | 거래 완료 | 좋아요 |
| --- | --- | --- |
| 특징 | 호출 빈도 낮음, 실패하면 다시 누르라고 하기 어려움 | 호출 빈도 높음, FK 검사가 상품 행에 S 락을 검 |
| 방법 | 비관적 락(`SELECT ... FOR UPDATE`)과 이미 판매완료면 거부하는 상태 가드 | 트랜잭션 첫 문장에서 상품 행을 `SELECT ... FOR UPDATE`로 잠가 락 순서를 "X 먼저"로 통일. 재시도 루프 삭제. 중복은 `(user_id, product_id)` 유니크 제약으로 막음 |

- 좋아요는 처음에 "경합이 낮다"고 보고 낙관적 락과 재시도를 유지하려 했습니다. 데드락 원문을 다시 분석한 결과 같은 상품 좋아요 두 건만 겹쳐도 생기는 구조적인 문제로 드러나 비관적 락으로 바꿨습니다. 바뀐 과정은 [`docs/like-deadlock/`](docs/like-deadlock/README.md)에 있습니다.
- 조회수는 `version`을 올리지 않는 벌크 UPDATE로 분리했습니다. 벌크 UPDATE만 넣었을 때는 좋아요의 엔티티 UPDATE가 `view_count`를 옛 값으로 덮어써 조회수가 유실돼서(조회 100건 성공, `viewCount` 44~56), `viewCount`에 `updatable = false`를 추가했습니다.

**결과**

- 거래 완료는 정확히 1명만 성공하고 나머지는 거부됩니다.
- 좋아요 측정(Docker MySQL 9.1, 동시 20건 × 50라운드 = 1,000건, 수정 전후 각 3회 실행의 중앙값과 범위):

| 시나리오 | 데드락 (전 → 후) | 재시도 소진 (전 → 후) | 응답 p50 (전 → 후) | 응답 p95 (전 → 후) |
| --- | --- | --- | --- | --- |
| 상품 1개 (상품당 동시 20건) | 1,971 (1,950~1,974) → **0** | 14 (14~15) → **0** | 84.3 (81.8~86.5) → 31.0 (30.6~31.3)ms | 195.7 (186.8~202.7) → 56.0 (55.9~58.7)ms |
| 상품 5개 (상품당 동시 4건) | 402 (400~430) → **0** | 0 → 0 | 22.3 (22.2~23.1) → 16.9 (16.5~17.0)ms | 56.7 (56.1~60.1) → 25.3 (24.5~25.6)ms |
| 상품 20개 (상품당 1건) | 0 → 0 | 0 → 0 | 12.9 (12.4~13.6) → 13.7 (13.4~13.9)ms | 19.5 (17.6~19.5) → 20.2 (19.2~20.6)ms |

  경합이 없으면 락 하나를 더 잡는 만큼 1ms 안쪽으로 느려지고, 경합이 있으면 데드락과 재시도가 사라져 빨라졌습니다. 위 로컬 재현 수치와는 측정 환경이 달라 직접 비교하지 않습니다.

- 조회 실패 건수(서비스 계층 테스트):

| 시나리오 | 수정 전 | 수정 후 |
| --- | --- | --- |
| 조회 20건 동시 | 19건 | 0건 |
| 조회 100건 동시 | 93~94건 | 0건 |
| 좋아요 20건 + 조회 100건 동시 | 75~88건 | 0~1건 |

- 회귀 테스트: `ProductConcurrencyTest`, `ProductLikeDeadlockTest`, `ProductViewLikeConcurrencyTest`

<br>

### 2. 상품을 바꿔도 홈 목록에 옛 데이터가 보이는 캐시 문제

**문제**

홈 목록은 Redis 캐시(첫 페이지, TTL 10분)에서 나옵니다. 상품 등록, 수정, 삭제, 상태 변경, 거래 완료 때 캐시를 비우지 않아 새 상품이 안 보이거나 판매완료 상품이 판매중으로 보였습니다. `@CacheEvict`를 넣은 뒤에도 반복 테스트에서 옛 목록이 가끔 보였습니다.

**원인**

- 바깥 트랜잭션이 커밋되기 전에 캐시를 비우면, 그 사이 들어온 조회가 옛 목록을 다시 캐시에 넣었습니다.
- Spring Data Redis 4.0 캐시 writer의 기본값(`immediateWrites=false`)에서는 Lettuce가 삭제를 비동기로 보내고 기다리지 않습니다. `redis-cli MONITOR`로 보면 SCAN과 UNLINK 사이에 다음 조회의 GET이 먼저 도착했습니다.

**해결**

`transactionAware()`로 커밋 직후에만 캐시를 비우고, `immediateWrites()`로 삭제가 끝날 때까지 기다리게 했습니다. 전체 삭제는 Redis를 막는 KEYS 대신 SCAN을 씁니다.

**결과**

`ProductListCacheEvictionTest`를 50회 반복 실행했을 때 `immediateWrites` 적용 전 12/50회 실패, 적용 후 0/50회 실패. MONITOR 출력과 앱 로그, 반복 결과는 [`docs/cache-eviction/`](docs/cache-eviction/README.md)에 있습니다.

<br>

### 3. 같은 채팅방이 여러 개 생기는 레이스 컨디션

**문제**

`createOrGetRoom`이 "조회해서 없으면 생성"하는 구조라, 같은 상품과 구매자로 요청이 동시에 들어오면 채팅방이 여러 개 생길 수 있었습니다.

**해결**

1. `(product_id, buyer_id)` 유니크 제약으로 DB에서 중복을 막음
2. 경쟁에서 진 요청은 `DataIntegrityViolationException`을 잡아 다시 조회

**구현 중 테스트가 잡아낸 함정 두 가지**

- **트랜잭션 스냅샷**: 처음에는 바깥 트랜잭션에서 다시 조회했는데, MySQL 기본 격리 수준(REPEATABLE READ)은 트랜잭션 시작 시점의 스냅샷을 보기 때문에 다른 트랜잭션이 방금 만든 방이 보이지 않았습니다(동시 요청 10건 중 9건 실패). 조회와 생성을 `REQUIRES_NEW` 트랜잭션으로 분리하고 재시도마다 새 트랜잭션을 시작하게 바꿨습니다.
- **지연 로딩 예외**: 분리한 트랜잭션이 끝나면서 세션이 닫혀, 이미 있던 방을 조회할 때만 `LazyInitializationException`이 났습니다. `JOIN FETCH`로 연관 엔티티를 함께 불러와 해결했습니다.

**결과**: 동시 요청 10건을 보내도 채팅방은 1개만 생깁니다. 테스트와 실제 서버 호출(curl 10건 동시 전송) 양쪽에서 같은 결과가 나왔습니다.

<br>

### 4. 보안 취약점 점검과 수정

실제 공격 시나리오를 기준으로 코드를 다시 점검해 나온 항목입니다.

| 취약점 | 문제 | 해결 |
| --- | --- | --- |
| **채팅 메시지 위조** | WebSocket 경로는 HTTP 인증 필터를 거치지 않았고, 클라이언트가 보낸 `senderId`를 그대로 믿어 다른 사람 이름으로 메시지를 보낼 수 있었음 | STOMP CONNECT 때 JWT를 검증하는 인터셉터 추가, 발신자는 인증 정보에서만 꺼냄 |
| **타인 채팅 열람(IDOR)** | 로그인만 하면 채팅방 번호를 바꿔가며 남의 대화를 볼 수 있었음 | 채팅방 참여자(판매자, 구매자)인지 확인한 뒤에만 조회 허용 |
| **비밀번호 평문 저장** | 비밀번호를 암호화 없이 저장하고 비교 | BCrypt 해시로 저장하고 `matches()`로 비교 |
| **파일 경로 조작** | 업로드 파일의 원본 이름을 저장 경로에 그대로 사용 | 서버가 만든 이름으로 저장, 이미지 확장자 화이트리스트 검증 |
| **학번 노출** | 다른 사용자 프로필을 조회해도 학번까지 응답 | 공개용 응답 DTO를 분리해 본인 조회에서만 학번 포함 |
| **입력값 검증 부재** | 요청 DTO에 검증이 전혀 없음 | Bean Validation 적용, 실패하면 400 |
| **API 키 커밋** | 설정 파일에 외부 API 키가 커밋된 이력 | git 히스토리에서 지우고 키 재발급, 환경 변수(`.env`)로 분리 |

항목마다 정상 케이스와 실패 케이스 테스트를 같이 넣었습니다(예: 위조 토큰으로 STOMP에 연결하면 거부되는지, 비참여자가 메시지를 보내면 거부되는지).

<br>

### 5. 단위 테스트는 통과했지만 실제 실행에서 드러난 버그

회원가입(실제 인증 메일 발송)부터 상품 등록, 검색, 찜, 채팅, 거래 완료까지 브라우저에서 전체 흐름을 실행해 보며 드러난 버그입니다.

- **채팅 전송이 전부 실패**: STOMP 인증 인터셉터에서 경고를 없애려고 바꾼 API가, Spring이 연결 시점에 인증 정보를 세션에 등록하는 내부 콜백과의 연결을 끊었습니다. 단위 테스트는 이 콜백을 확인하지 않아 통과했지만 실제로는 모든 메시지가 NPE로 실패했습니다. 원래 API로 되돌리고 콜백이 실제로 호출되는지 확인하는 테스트를 추가했습니다.
- **지도에서 찍은 위치가 엉뚱한 곳으로 저장**: 지도가 처음 열릴 때 브라우저 위치(GPS)를 받아 이동하는데, 사용자가 먼저 지도를 클릭해도 늦게 온 GPS 응답이 클릭한 위치를 덮어썼습니다(서울을 찍었는데 강원도로 저장). 사용자가 이미 골랐으면 GPS 응답을 무시하게 고쳤습니다.
- **프로덕션 빌드 실패**: 개발 서버에서는 괜찮았지만 `npm run build`가 실패하던 페이지 2개를 고쳤습니다.

<br>

## 화면

<p align="center">
  <img src="docs/images/redesign/chat-realtime.gif" width="640" alt="구매자 창(왼쪽)에서 보낸 메시지가 판매자 창(오른쪽)에 바로 나타나고, 판매자의 답장이 구매자 창에 나타나는 실시간 채팅" />
</p>
<p align="center"><sub>실시간 1:1 채팅. 구매자(왼쪽)와 판매자(오른쪽) 창을 나란히 열고 메시지를 주고받는 모습</sub></p>

**메인 화면 리디자인 (전, 후)**

| 전 | 후 |
| --- | --- |
| <img src="docs/images/redesign/home-before.jpg" alt="리디자인 전 메인: 크림색 바탕, 코랄 강조색, 테두리와 그림자가 있는 카드, 알약 모양 필터 두 줄" /> | <img src="docs/images/redesign/home-after.jpg" alt="리디자인 후 메인: 흰 바탕, 상자 없는 카드에 제목, 가격, 거래 장소 3줄, 밑줄 카테고리 탭과 상태 토글 한 줄" /> |

- 콘셉트는 "물건 사진에 가격표 한 장"입니다. 카드 테두리와 그림자, hover 떠오름을 없애고 사진 아래에 제목, 가격, 거래 장소와 등록 시각과 찜 3줄만 둡니다.
- 375px 화면의 가로 스크롤과 헤더 줄바꿈, 기준에 못 미치는 글자 대비, 로그인 화면의 `<main>` 누락도 고쳤습니다.
- 모든 페이지에서 미리 불러오던 2MB 가변 글꼴을 OS 한글 글꼴로 바꿔 모바일 메인 LCP가 13.51초에서 3.46초로 줄었습니다(Lighthouse 3회 중앙값). 측정 조건과 세 페이지 전체 수치는 [docs/frontend-lighthouse.md](docs/frontend-lighthouse.md), 디자인 결정은 [docs/frontend-design.md](docs/frontend-design.md)에 있습니다.
- 화면 속 상품 사진은 [Unsplash](https://unsplash.com) 라이선스 사진이고, 계정과 상품은 모두 로컬 데모 데이터입니다.

<br>

## 그 밖의 트러블슈팅

<details>
<summary><b>펼쳐 보기</b></summary>

<br>

**백엔드**

- **N+1 쿼리**: 채팅방 목록이 방 개수만큼 쿼리를 반복 실행하던 것을 배치 쿼리 1회로 줄임. 상품 검색은 판매자를 fetch join으로 함께 조회하고, 이미지 목록은 페이징과 충돌하지 않게 `default_batch_fetch_size`로 묶어 조회
- **상품 삭제 실패**: 찜, 채팅방, 리뷰가 연결된 상품은 외래 키 제약으로 삭제가 실패해서 연관 데이터를 순서대로 먼저 정리
- **메인 화면 노출 오류**: 상태 필터가 없으면 판매완료 상품까지 보여서 기본값을 "판매중, 예약중"으로 지정
- **리뷰 중복 작성**: 중복 확인 메서드가 정의만 되고 호출되지 않고 있어서 가드 추가
- **조회 인덱스**: 목록과 검색이 주로 쓰는 `(status, created_at)`, `category` 인덱스 추가
- **`isLiked` 직렬화**: Jackson이 boolean 필드의 `is` 접두사를 떼서 `liked`로 내려가던 문제를 `@JsonProperty("isLiked")`로 해결
- **세션에서 JWT로 전환**: 프론트와 백엔드 포트가 달라 세션 쿠키를 공유하지 못해서 Stateless JWT 인증으로 전환

**프론트엔드**

- **한글 입력 중복 전송**: 한글 조합 중 Enter를 누르면 메시지가 두 번 나가서 `isComposing` 상태일 때 이벤트 무시
- **멀티파트 업로드 실패**: `Content-Type`을 직접 지정하면 boundary가 빠져 서버가 파싱하지 못해서 브라우저가 자동으로 만들게 수정
- **새로고침하면 로그인 화면으로 이동**: 인증 상태 복원(hydration) 전에 리다이렉트가 실행돼서 복원이 끝난 뒤에만 판단하게 수정
- **하드코딩된 주소**: `localhost`를 직접 쓰던 API 호출을 공용 Axios 클라이언트로 바꿔 환경 변수를 따르게 정리
- **중복 로직 통합**: 페이지 3곳에서 각자 구현하던 JWT 사용자 ID 해석을 `useCurrentUserId` 훅 하나로 합침

</details>

<br>

## 테스트

| 구분 | 내용 |
| --- | --- |
| 동시성 | `ProductConcurrencyTest`: 거래 완료와 좋아요 동시 요청 재현 / `ProductLikeDeadlockTest`: 같은 상품 동시 좋아요, 좋아요와 취소 혼합, 같은 사용자 연속 클릭이 재시도 없이 처리되는지 / `LikeDeadlockCaptureTest`, `LikeContentionBenchmarkTest`: 데드락 원문 수집과 경합별 측정(환경변수를 줄 때만 실행) / `ProductViewLikeConcurrencyTest`: 조회수 증가가 `version`을 올리지 않는지, 조회와 좋아요 동시 요청 |
| 레이스 컨디션 | `ChatServiceTest`: 동시 10건 요청 시 채팅방 1개만 생성, 비참여자 조회와 전송 거부 |
| 보안 | `StompAuthChannelInterceptorTest`: 정상, 누락, 위조 토큰과 인증 결과의 세션 등록 여부 / `FileUploadUtilTest`: 확장자 화이트리스트, 경로 조작 방지 |
| 인증, 회원 | `UserServiceTest`(비밀번호 해시), `EmailServiceTest`(인증 코드 만료) |
| 입력 검증 | `UserControllerValidationTest`, `ProductControllerValidationTest`(멀티파트 요청 포함) |
| 상품, 리뷰 | `ProductServiceTest`(연관 데이터 정리 후 삭제, 거래 희망 장소 저장과 수정, 상태 필터, 목록 캐시 역직렬화 후 필드 유지), `ReviewServiceTest`(중복 작성 방지, 신뢰 점수 평균 갱신) |
| 캐시 | `ProductListCacheEvictionTest`: 등록, 수정, 삭제, 상태 변경, 거래 완료 직후 목록에 바로 반영되는지, 바깥 트랜잭션 커밋 전 조회가 옛 목록을 다시 캐시에 넣지 못하는지 / `DummyDataServiceCacheEvictionTest`: 더미 데이터 넣은 뒤 캐시 비움 |
| 프론트엔드 | Vitest: `useCurrentUserId`(JWT 해석), `productApi`(API 클라이언트 호출) |

```bash
# 백엔드 (로컬 MySQL, Redis 필요)
cd backend && ./gradlew test

# 프론트엔드
cd frontend && npm run test
```

<br>

## 실행 방법

배포 환경은 없고 로컬 실행만 가능합니다.

**필요 환경**: Java 21, Node.js 20 이상, MySQL(9.1에서 확인), Redis

**1. DB 만들기**: 테이블은 JPA(`ddl-auto: update`)가 만들고, 데이터베이스만 먼저 만들어 둡니다.

```sql
CREATE DATABASE campus_market;
```

**2. 환경 변수**: 저장소 루트에 `.env`를 만듭니다. Gradle이 이 파일을 읽어 `bootRun`과 `test`에 넣어 줍니다.

```env
DB_USERNAME=your-db-user
DB_PASSWORD=your-db-password
JWT_SECRET=32바이트-이상의-임의-문자열
KAKAO_CLIENT_ID=your-kakao-rest-api-key
KAKAO_CLIENT_SECRET=your-kakao-client-secret
GMAIL_USERNAME=your-gmail-address
GOOGLE_APP_PASSWORD=your-gmail-app-password
GEMINI_API_KEY=your-gemini-api-key
# 선택. 없으면 backend/uploads/
# FILE_UPLOAD_DIR=/path/to/uploads/
```

`frontend/.env.local`

```env
NEXT_PUBLIC_API_URL=http://localhost:8080
NEXT_PUBLIC_WS_ENDPOINT=http://localhost:8080/ws-stomp
NEXT_PUBLIC_KAKAO_MAP_KEY=your-kakao-javascript-key
```

**3. 백엔드 설정 파일**: 예시 파일을 복사합니다. 비밀값은 모두 `.env`에서 읽으므로 고칠 필요가 없습니다.

```bash
cp backend/src/main/resources/application.yml.example backend/src/main/resources/application.yml
```

**4. 실행**

```bash
# 백엔드 (http://localhost:8080)
cd backend && ./gradlew bootRun

# 프론트엔드 (http://localhost:3000)
cd frontend && npm install && npm run dev
```

<br>

## 프로젝트 구조

```
campus-market-app/
├── backend/                     Spring Boot API 서버
│   └── src/main/java/com/compus/campusmarket/
│       ├── domain/
│       │   ├── user/            회원가입, 로그인, 이메일 인증, 프로필
│       │   ├── product/         상품, 이미지, 찜, 검색(QueryDSL), 캐시
│       │   │   └── review/      거래 후기, 신뢰 점수
│       │   ├── chat/            채팅방, 메시지(STOMP)
│       │   ├── ai/              Gemini 연동
│       │   └── dummy/           로컬 테스트용 더미 데이터 생성
│       └── global/
│           ├── config/          Security, JWT, WebSocket, Redis, OAuth2
│           ├── exception/       전역 예외 처리
│           └── util/            JWT 발급, 파일 업로드
├── frontend/                    Next.js 앱
│   ├── app/                     페이지(홈, 상품, 업로드, 채팅, 마이페이지, 로그인)
│   └── src/                     컴포넌트, API 클라이언트, 훅, 카카오맵 로더
└── docs/                        작업 기록, 데드락과 캐시 문제의 원본 로그와 측정 결과, Lighthouse 측정
```

<br>

## 알려진 한계와 다음 과제

- **리뷰 작성 화면 없음**: 리뷰 API와 중복 방지는 있지만 프론트엔드 작성 폼은 아직 없습니다.
- **실행 환경 분리**: 설정이 로컬 개발 기준이라, 배포하려면 `local`/`prod` 프로필부터 나눠야 합니다.
- **목록의 좋아요, 조회수 지연**: 홈 목록은 Redis에 10분간 캐시합니다. 상품 등록, 수정, 삭제, 상태 변경 때는 커밋 직후 캐시를 비우지만 좋아요와 조회수가 바뀔 때는 비우지 않아서 목록 숫자가 최대 10분 늦게 반영됩니다. 상세 화면은 실시간입니다.
- **좋아요 한 줄 대기**: 좋아요는 상품 행을 비관적 락으로 잠그고 처리해서 같은 상품의 좋아요가 순서대로 처리됩니다. 인기 상품에서 이 대기가 병목으로 측정되면 `like_count` 비정규화를 없애고 `product_like` 행 수로 세는 방식을 검토합니다.
- **단일 서버 전제**: 서버를 여러 대로 늘리면 아래 네 곳이 깨집니다. 지금은 배포 환경이 없어 단일 서버를 유지하고, 늘릴 때 같이 바꿀 목록으로 남깁니다.
  - 이메일 인증 코드를 서버 메모리에 저장(`EmailService`): 발송과 검증이 다른 서버로 가면 가입 실패
  - 이미지를 로컬 디스크에 저장(`FileUploadUtil`): 다른 서버에서는 이미지 404
  - OAuth2 로그인 인가 요청을 기본 설정(HttpSession)에 보관: 시작과 콜백이 다른 서버로 가면 로그인 실패
  - 채팅 브로커가 서버 메모리의 SimpleBroker(`WebSocketConfig`): 다른 서버에 붙은 상대에게 실시간 메시지가 가지 않음(메시지는 DB에 저장돼서 방에 다시 들어오면 보임)
- **Gemini 모델 URL**: 설정된 모델 URL이 지금 404를 반환해서 AI 판매글 작성과 부적절 게시글 필터링이 동작하지 않을 수 있습니다.
- **테스트 공백**: 카카오 로그인 전체 흐름, Gemini 연동이 실패할 때의 동작은 아직 테스트가 없습니다.

<br>

## 개발 방식

기능 개발 이후의 코드 점검과 리팩토링에는 AI 코딩 도구(Claude Code)를 리뷰어로 썼습니다. AI가 찾은 후보 이슈는 실패하는 재현 테스트와 측정으로 실제 문제인지 확인한 뒤 고쳤고, 수정 방향과 수정안은 제가 골랐습니다. 모든 변경은 백엔드와 프론트엔드 전체 테스트, 브라우저 실행으로 확인했습니다. 자세한 과정은 [`docs/REFACTOR_LOG.md`](docs/REFACTOR_LOG.md)에 있습니다.
