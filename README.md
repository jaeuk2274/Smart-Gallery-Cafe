# 스마트 갤러리 카페 (Smart Gallery Cafe) — O2O 통합 플랫폼

## 1. 프로젝트 개요

| 항목 | 내용 |
|------|------|
| **프로젝트명** | 스마트 갤러리 카페 (Smart Gallery Cafe) — O2O 통합 플랫폼 |
| **진행 기간** | 2017 |
| **서비스 형태** | 고객용 웹 · 모바일 앱 연동 API · 관리자 통합 백오피스 |
| **서비스 내용** | 온·오프라인이 융합된 스마트 갤러리 카페를 위한 **QR코드 스마트 큐레이션 · 실시간 WebSocket 미술품 경매 · PG 결제 · 스마트 오더 · 커스텀 메뉴 · 좌석/매장 대관** 통합 O2O 플랫폼 |
| **핵심 기술 도메인** | 실시간 양방향 경매 입찰(WebSocket), 멀티 도메인 O2O 백엔드 아키텍처, PG 결제·GCM 푸시·엑셀 처리 연동, 39개 테이블 및 실시간 View 기반 데이터 모델링 |

> 본 저장소는 2017년 프로젝트 진행 당시 별도 서버에서 버전 관리하던 O2O 플랫폼의 아키텍처와 핵심 구현 내용을 아카이브 형태로 정리한 레포지토리입니다.

![스마트 갤러리 카페 개요](./docs/overview.jpg)

---

## 2. 기술 스택

| 영역 | 기술 |
|------|------|
| **Backend** | Java, Spring MVC, Spring WebSocket, MyBatis, Maven, Apache Tomcat |
| **Database** | MySQL (39개 도메인 테이블 및 실시간 경매·거래 상태 View 구성) |
| **Web Frontend** | JSP / JSTL, JavaScript, jQuery, FullCalendar, Flatpickr, SmartEditor2 |
| **연동 / 공통** | KG이니시스 PG(INIStdPay), GCM(앱 푸시 알림), Apache POI(엑셀 입출력), CORS Filter, SLF4J / Log4j |

---

## 3. 시스템 아키텍처 및 구조

고객용 웹, 모바일 앱(CORS 기반 JSON API), 관리자 백오피스가 단일 통합 서버에서 실시간 경매·스마트 오더·예약·회원 도메인을 일관되게 처리하도록 설계했습니다.

```mermaid
flowchart LR
    Web["고객용 웹 (JSP / FullCalendar)"] --> Server
    App["모바일 앱 (QR 큐레이션 / 오더)"] -->|"REST / CORS / WebSocket"| Server
    Admin["관리자 백오피스 (JSP)"] --> Server

    subgraph Server["스마트 갤러리 카페 O2O 통합 서버 (Spring MVC + WebSocket + MyBatis)"]
        Auction["갤러리·실시간 경매 도메인<br/>(Gallery / WebSocket)"]
        Order["스마트 오더·커스텀 메뉴<br/>(Order / Menu / MyMenu / Material)"]
        Rent["좌석·매장 대관 예약<br/>(Rent)"]
        Member["회원·쿠폰·마케팅<br/>(MemberManage / Home)"]
    end

    Server --> DB[("MySQL DB<br/>(39 Tables + Realtime Views)")]
    Server --> PG["KG이니시스 PG 결제"]
    Server --> GCM["GCM 푸시 서버"]
    Server --> Excel["Apache POI (엑셀 처리)"]
```

### 소스 패키지 구조 (`net.su.*`)

```text
src/main/
├── java/net/su/
│   ├── Commons/
│   │   ├── CrossDomain/        # 모바일 앱 연동을 위한 CORS 필터
│   │   ├── Socket/             # Spring WebSocket 실시간 경매·알림 핸들러
│   │   └── ValueObject/        # 공통 회원·페이징 VO
│   ├── Home/                   # 메인, 로그인/인증, 마이페이지, 공통 보안 유틸
│   ├── Gallery/                # 갤러리 전시, QR 큐레이션, 실시간 경매·입찰, 거래 및 PG 결제
│   ├── Order/                  # 스마트 오더 주문 접수·상태 관리·쿠폰/마일리지 적용
│   ├── Menu/                   # 메뉴 및 카테고리 관리
│   ├── MyMenu/                 # 사용자 커스텀 레시피(나만의 메뉴)
│   ├── Material/               # 원재료 및 재고·상태 관리
│   ├── Rent/                   # 좌석 예약 및 매장 대관 관리
│   └── MemberManage/           # 회원·쿠폰·마일리지·GCM 푸시 관리
├── resources/
│   └── mybatis/                # 도메인별 MyBatis SQL Mapper XML (8개 모듈)
└── webapp/WEB-INF/
    ├── spring/                 # Spring Context, WebSocket 설정, 트랜잭션 관리
    └── views/                  # 고객용·관리자용 JSP 뷰
```

---

## 4. 핵심 구현 기능

### 4-1. 갤러리 큐레이션 & 실시간 미술품 경매

- **Spring WebSocket 기반 실시간 경매 엔진**
  - 공개/비공개 경매 생성, 일반 입찰 및 자동 응찰 처리, 참여자 대상 실시간 입찰가·현황 브로드캐스팅 구현
  - 입찰 취소 및 경고 횟수(3회 제한) 정책 제어, 낙찰 확정 및 거래 상태 추적(`now_all_auction`, `now_deal` DB View 활용)
- **QR코드 스마트 큐레이션 & 전시 관리**
  - 오프라인 카페 전시 작품의 QR코드 스캔 시 작품 상세·작가 정보 및 YouTube 큐레이션 영상 연동 제공
  - 전시 신청·승인 워크플로우, 작품 찜·좋아요·댓글 인터랙션 지원
- **PG 결제 연동**
  - KG이니시스 표준결제(`INIStdPay`) 연동을 통한 작품 낙찰 결제 및 수령 방식 처리

### 4-2. 스마트 오더 · 좌석/대관 예약 · 회원 마케팅

- **스마트 오더 & 커스텀 레시피(`MyMenu`)**
  - 기본 메뉴와 원재료(`Material`) 조합을 개인화 레시피로 저장·재주문하는 커스텀 메뉴 모델 구현
  - 웹·모바일 앱 주문 접수, 할인/무료 쿠폰 및 마일리지 적용, 실시간 주문 상태 갱신
- **시간대별 좌석 예약 & 매장 대관(`Rent`)**
  - `FullCalendar` 기반 가용 시간 조회, 예약 불가 좌석 제어(`seat_forbid`), 매장 전체 대관 신청·관리자 승인 프로세스 구현
- **회원 통합 관리 & 모바일 푸시 알림**
  - 주문·쿠폰·마일리지·대관·경매 이력 통합 조회, GCM(`gcm-server`) 기반 타겟 푸시 발송·이력 관리, Apache POI 엑셀 처리 및 CORS 기반 모바일 API 지원

---

## 5. 핵심 서비스 프로세스

### 5-1. 실시간 미술품 경매(WebSocket) → 낙찰 → PG 결제 프로세스

```mermaid
sequenceDiagram
    actor Bidder as 경매 참여자 (웹 / 앱)
    participant WS as WebSocket 경매 핸들러
    participant Server as 스마트 갤러리 카페 O2O 서버
    participant PG as KG이니시스 PG

    Bidder->>WS: 경매방 접속 및 일반/자동 입찰 요청
    WS->>Server: 입찰 유효성·경고 제한 검증 및 입찰 기록 저장
    Server-->>WS: 최신 경매 현황(Realtime View) 반환
    WS-->>Bidder: 전체 참여자 대상 실시간 호가 브로드캐스팅
    Server->>Bidder: 경매 종료 및 최종 낙찰 확정 알림
    Bidder->>PG: 낙찰 작품 결제 진행 (INIStdPay)
    PG-->>Server: 결제 승인 콜백 및 거래 상태 업데이트
```

### 5-2. 스마트 오더(커스텀 메뉴) 결제 프로세스

```text
[나만의 메뉴] 기본 메뉴 + 원재료 커스텀 레시피 저장
  → [스마트 오더] 주문 요청 및 쿠폰(할인/무료)·마일리지 적용
  → 매장 주문 접수 및 상태 실시간 갱신 → 픽업 완료
```

### 5-3. 좌석 예약 및 매장 대관 프로세스

```text
[예약 조회] FullCalendar 가용 시간 및 예약 불가 좌석 확인
  → 좌석 예약 등록 (또는 매장 전체 대관 신청)
  → 관리자 승인 처리 → 마이페이지 예약 이력 반영
```

---

## 6. 도메인 데이터 모델 개요

MySQL 기반으로 총 39개 테이블과 실시간 경매·거래 현황 조회용 View를 4개 핵심 도메인으로 분리 설계했습니다.

| 도메인 | 주요 테이블 및 View | 역할 |
|--------|---------------------|------|
| **갤러리·경매·결제** | `art`, `exhibit`, `exhibit_request`, `auction`, `auction_mem`, `bidding`, `a_public_bidding`, `a_private_bidding`, `deal`, `deal_state`, `payment_list`, `dibs`, `good`, `reply` | 작품·전시 승인, 공개/비공개·자동 입찰, 거래 상태 및 낙찰 결제 관리 |
| **메뉴·원재료·주문** | `menu`, `menu_category`, `material`, `m_base`, `m_base_material`, `m_my`, `m_my_material`, `orders`, `order_menu`, `order_material` | 기본·커스텀 레시피 매핑, 원재료 구성 및 스마트 오더 주문 관리 |
| **대관·좌석 예약** | `rent`, `seat`, `seat_forbid`, `r_seat`, `r_store` | 시간대별 좌석 예약, 불가 좌석 제어, 매장 전체 대관 승인 관리 |
| **회원·쿠폰·푸시** | `mem`, `coupon`, `c_discount`, `c_free`, `my_coupon`, `send_push`, `get_push` | 회원·마일리지, 할인/무료 쿠폰, GCM 푸시 발송·수신 이력 관리 |
| **실시간 조회 View** | `now_all_auction`, `art_auction`, `now_deal`, `now_deal_state` | 진행 중 경매 현황 및 거래 상태 실시간 집계 조회 최적화 |
