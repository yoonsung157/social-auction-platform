# 이음 옥션 API 명세서

백엔드(Spring Boot) 컨트롤러 기준으로 정리한 REST API 목록입니다.

- 기본 주소: `http://localhost:8080`
- 인증: 로그인하면 `accessToken`(20분), `refreshToken`(7일) 쿠키가 HttpOnly로 발급됩니다. 표의 **인증** 칸이 `쿠키`인 API는 `accessToken` 쿠키로 회원을 식별합니다.
- 관리자: `/ieum/admin/**` 경로는 `AdminInterceptor`가 토큰을 검사해 비로그인은 401, 관리자가 아니면 403으로 막습니다. 회원가입 · 아이디 확인 · 로그인 · 내 정보 · 로그아웃 · 토큰 재발급은 예외입니다.
- 페이징 응답(`PageResponse`)은 `page`(0부터), `size` 쿼리로 요청합니다.

## 목차

1. [회원 · 인증](#1-회원--인증)
2. [상품 (사용자)](#2-상품-사용자)
3. [경매 (사용자)](#3-경매-사용자)
4. [실시간 입찰 알림 (SSE)](#4-실시간-입찰-알림-sse)
5. [입찰 내역](#5-입찰-내역)
6. [상품 관리 (관리자)](#6-상품-관리-관리자)
7. [경매 관리 (관리자)](#7-경매-관리-관리자)
8. [회원 관리 (관리자)](#8-회원-관리-관리자)
9. [기관 관리 (관리자)](#9-기관-관리-관리자)
10. [카테고리 관리 (관리자)](#10-카테고리-관리-관리자)
11. [대시보드 (관리자)](#11-대시보드-관리자)
12. [Redis 토큰 확인 (개발용)](#12-redis-토큰-확인-개발용)

---

## 1. 회원 · 인증

기본 경로: `/ieum/admin/member`

| 메서드 | 경로 | 설명 | 요청 | 인증 |
|---|---|---|---|---|
| POST | `/user/signup` | 회원가입 | Body: `UserDto` (loginId, password, name, email, phone) | - |
| GET | `/user/signup/findid` | 아이디 중복 확인 | Query: `newid` | - |
| POST | `/user/login` | 로그인, 토큰 쿠키 발급 (Refresh Token은 Redis에 7일 보관) | Body: `loginId`, `password` | - |
| GET | `/user/me` | 내 정보 조회 | - | 쿠키 |
| POST | `/user/logout` | 로그아웃, 토큰 쿠키 초기화 | - | 쿠키 |
| POST | `/reissue` | Access Token 재발급 | `refreshToken` 쿠키 | 쿠키 |

## 2. 상품 (사용자)

기본 경로: `/ieum/user/product`

| 메서드 | 경로 | 설명 | 요청 | 인증 |
|---|---|---|---|---|
| GET | `/categories` | 카테고리 목록 | - | - |
| GET | `/recommend` | 추천 상품 4개 (로그인 시 관심 점수 기반 가중 랜덤) | - | 선택 |
| GET | `/end` | 마감 임박 상품 | - | - |
| GET | `/popular` | 인기 상품 | - | - |
| GET | `/new` | 새로 등록된 상품 | - | - |
| GET | `/list` | 상품 목록 (검색 · 필터 · 정렬, 9개씩) | Query: `productName`, `organizationId`, `auctionStatus`, `categoryId`, `lowprice`, `highprice`, `sortType`(기본 `popular`), `page`, `size` | - |
| GET | `/organization` | 협약 기관 소개 | - | - |

## 3. 경매 (사용자)

기본 경로: `/ieum/user/auction`

| 메서드 | 경로 | 설명 | 요청 | 인증 |
|---|---|---|---|---|
| GET | `/{id}` | 경매 정보 조회 | Path: 경매 ID | - |
| GET | `/{id}/images` | 경매 상품 이미지 목록 | Path: 경매 ID | - |
| GET | `/product/{id}` | 경매 상품 상세 (로그인 회원이면 관심 점수 기록) | Path: 경매 ID | 선택 |
| GET | `/product/{id}/related` | 연관 상품 | Path: 상품 ID | - |
| GET | `/bid` | 최근 입찰 내역 | Query: `id`(경매 ID) | - |
| POST | `/sse/Bid` | 입찰 (AuctionQueue로 직렬화 처리 후 SSE 방송) | Body: `auctionId`, `price` | 쿠키 (필수) |

입찰 규칙: 대기 상태에서는 시작가 이상이면 첫 입찰이 가능하고, 첫 입찰 시점부터 24시간 경매가 진행됩니다. 진행 중에는 현재 최고가보다 1,000원 이상 높아야 합니다.

| 응답 코드 | 의미 |
|---|---|
| 401 `LOGIN_REQUIRED` | 쿠키가 없거나 토큰이 유효하지 않음 |
| 400 `BAD_REQUEST` | 필수값 누락, 0 이하 금액 |

## 4. 실시간 입찰 알림 (SSE)

| 메서드 | 경로 | 설명 | 요청 | 인증 |
|---|---|---|---|---|
| GET | `/api/sse/{auctionId}/subscribe` | 경매 구독 (`text/event-stream`). 입찰이 커밋된 뒤 현재가 · 입찰자 이름이 전송됨 | Path: 경매 ID | - |

## 5. 입찰 내역

기본 경로: `/bid`

| 메서드 | 경로 | 설명 | 요청 | 인증 |
|---|---|---|---|---|
| GET | `/detail` | 경매별 입찰 전체 조회 (7개씩) | Query: `auctionId`, `page`, `size` | - |
| GET | `/bidDetail/{id}` | 입찰 결과 조회 | Path: 경매 ID | - |

## 6. 상품 관리 (관리자)

기본 경로: `/ieum/admin/product`

| 메서드 | 경로 | 설명 | 요청 | 인증 |
|---|---|---|---|---|
| GET | `/main` | 상품 목록 (최신순, 8개씩) | Query: `page`, `size` | 관리자 |
| GET | `/search` | 상품 검색 | Query: `productName`, `organizationName`, `auctionStatus`, `categoryName`, `page` | 관리자 |
| GET | `/detail/{productId}` | 상품 상세 (기본 정보 · 설명 · 이미지) | Path: 상품 ID | 관리자 |
| POST | `/add` | 상품 등록 (이미지 업로드 포함) | Form: `ProductDto` (multipart) | 관리자 |
| PUT | `/update` | 상품 수정 | Form: `ProductDto` (multipart) | 관리자 |
| POST | `/stop` | 판매 중지 | Query: `productId` | 관리자 |

## 7. 경매 관리 (관리자)

기본 경로: `/ieum/admin/auction`

| 메서드 | 경로 | 설명 | 요청 | 인증 |
|---|---|---|---|---|
| GET | `` (기본 경로) | 경매 목록 (8개씩) | Query: `page`, `size` | 관리자 |
| GET | `/search` | 경매 검색 | Query: `AuctionSearchDto` 필드, `page`, `size` | 관리자 |
| GET | `/detail/{id}` | 경매 상세 (최고 입찰자 포함) | Path: 경매 ID | 관리자 |

## 8. 회원 관리 (관리자)

기본 경로: `/ieum/admin/member`

| 메서드 | 경로 | 설명 | 요청 | 인증 |
|---|---|---|---|---|
| GET | `/manage` | 회원 목록 (4개씩) | Query: `page`, `size` | 관리자 |
| GET | `/search` | 회원 검색 (이름 · 아이디 · 가입일 · 상태) | Query: `MemberSearchDto` 필드, `page`, `size` | 관리자 |
| GET | `/detail/info/{userid}` | 회원 상세 | Path: 회원 ID | 관리자 |
| PUT | `/update/{userid}` | 회원 정보 수정 | Path: 회원 ID, Body: `UserDto` | 관리자 |
| PUT | `/stop/{userid}` | 회원 정지 | Path: 회원 ID | 관리자 |
| PUT | `/user/normal/{userid}` | 회원 정지 해제 | Path: 회원 ID | 관리자 |

## 9. 기관 관리 (관리자)

기본 경로: `/ieum/admin/organization`

| 메서드 | 경로 | 설명 | 요청 | 인증 |
|---|---|---|---|---|
| GET | `` (기본 경로) | 기관 목록 (4개씩) | Query: `page`, `size` | 관리자 |
| GET | `/search` | 기관 검색 | Query: `name`, `agreementStatus` | 관리자 |
| GET | `/detail/{id}` | 기관 상세 | Path: 기관 ID | 관리자 |
| GET | `/detail/{id}/download` | 협약서 파일 다운로드 | Path: 기관 ID | 관리자 |
| POST | `` (기본 경로) | 기관 등록 (협약서 · 이미지 업로드) | Form: `OrganizationInfoRequest` (multipart) | 관리자 |
| PUT | `/detail/{id}` | 기관 수정 | Path: 기관 ID, Form: `OrganizationInfoRequest` | 관리자 |

## 10. 카테고리 관리 (관리자)

기본 경로: `/ieum/admin/category`

| 메서드 | 경로 | 설명 | 요청 | 인증 |
|---|---|---|---|---|
| GET | `` (기본 경로) | 카테고리 목록 | - | 관리자 |
| POST | `` (기본 경로) | 카테고리 추가 | Body: 이름 문자열 | 관리자 |
| PUT | `` (기본 경로) | 카테고리 수정 | Body: `categoryId`, `name` | 관리자 |
| DELETE | `/{id}` | 카테고리 삭제 | Path: 카테고리 ID | 관리자 |

## 11. 대시보드 (관리자)

| 메서드 | 경로 | 설명 | 요청 | 인증 |
|---|---|---|---|---|
| GET | `/ieum/admin/dashboard` | 관리자 대시보드 통계 | - | 관리자 |

## 12. Redis 토큰 확인 (개발용)

기본 경로: `/api/redis/member` — 개발 중 Redis에 저장된 회원 정보를 확인하는 용도입니다.

| 메서드 | 경로 | 설명 | 요청 |
|---|---|---|---|
| GET | `` (기본 경로) | 전체 조회 | - |
| GET | `/find` | 개별 조회 | Query: `mno` |
| PUT | `` (기본 경로) | 수정 | Body: `UserDto` |
| DELETE | `` (기본 경로) | 삭제 | Query: `mno` |
