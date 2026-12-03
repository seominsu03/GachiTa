# 같이타 API

현재 `main`의 API는 인증·택시방·참여·탑승 확인·가상 운행·정산뿐 아니라 채팅, 동승 이력·후기, 친구·신고를 포함한다. 아래 날짜와 브랜치가 붙은 절은 기능을 추가하던 당시의 기록이다. 현재 동작은 각 절의 최신 설명과 아래의 현재 API 표를 함께 확인한다.

## 공통 응답과 인증

- 성공: `{ "success": true, "data": ..., "message": "..." }`
- 실패: `{ "success": false, "error": { "code": "...", "message": "..." } }`
- 인증: 서버 세션의 HttpOnly `JSESSIONID` 쿠키. 클라이언트는 모든 요청에 `credentials: 'include'`를 사용한다.
- 변경 요청은 CSRF 토큰이 필요하다. `GET /api/v1/auth/csrf`로 토큰과 헤더 이름을 받은 후 해당 헤더에 토큰을 보낸다.
- 로그인 시 세션 ID와 CSRF 토큰을 교체한다. 클라이언트는 로그인 성공 후 CSRF 캐시를 비우고 다음 변경 요청 전에 새 토큰을 받는다.
- 로그인 세션의 principal은 서버에서 검증한 `userId`다. `/users/me`는 요청 body/query의 사용자 ID를 신뢰하지 않는다.

## 회원가입

`POST /api/v1/auth/signup` → 201

```json
{
  "nickname": "같이타",
  "username": "rider_01",
  "password": "Password123!"
}
```

- `username`: 영문·숫자·밑줄 4~20자. 소문자로 정규화해 대소문자를 구분하지 않으며 DB unique 제약으로 중복 가입을 방지한다.
- `nickname`: 공백 제거 후 2~20자. 중복 닉네임은 허용한다.
- `password`: 공백 없는 ASCII 영문·숫자·기호 8~64자. BCrypt 해시로만 저장한다.
- 비밀번호 확인은 화면에서만 사용하며 서버로 전송하지 않는다.
- 응답 `data`: `{ "userId": 1, "username": "rider_01", "nickname": "같이타" }`. 비밀번호와 해시는 반환하지 않는다.
- 가입 후 자동 로그인하지 않고 로그인 화면에 완료 안내를 표시한다.

위 길이·문자 제한은 이번 구현의 기본 검증 정책이며 PRD 원문으로 확인한 정책은 아니다.

## 로그인

`POST /api/v1/auth/login` → 200

```json
{ "username": "rider_01", "password": "Password123!" }
```

응답 `data`는 회원가입과 같은 사용자 정보다. 잘못된 아이디와 비밀번호는 같은 `INVALID_CREDENTIALS` 오류로 응답한다.

## 내 정보

`GET /api/v1/users/me` → 200, 인증 필요.

응답 `data`는 `{ "userId": 1, "username": "rider_01", "nickname": "같이타" }`다. 앱 시작 시 서버 조회로 인증 상태를 복원한다. 장기 자동 로그인 기능은 포함하지 않는다. 서버 재시작·세션 만료·플랫폼 쿠키 소실 시 다시 로그인해야 한다.

## 추가한 보조 API

| 메서드 | 경로 | 응답 data | 용도 |
|---|---|---|---|
| GET | `/api/v1/auth/csrf` | `{ "token": "...", "headerName": "X-CSRF-TOKEN" }` | 세션에 연결된 CSRF 토큰 발급 |
| POST | `/api/v1/auth/logout` | `null` | 세션 무효화 및 쿠키 제거 |

## 주요 오류

| HTTP | code | 의미 |
|---|---|---|
| 400 | `INVALID_INPUT` | 입력 조건 또는 JSON 형식 오류 |
| 401 | `INVALID_CREDENTIALS` | 로그인 정보 불일치 |
| 401 | `UNAUTHENTICATED` | 로그인 필요 또는 사용자 없음 |
| 403 | `CSRF_INVALID` | CSRF 토큰 없음·만료·불일치 |
| 403 | `FORBIDDEN` | 접근 권한 없음 |
| 409 | `USERNAME_TAKEN` | 중복 아이디 |
| 500 | `INTERNAL_ERROR` | 서버 내부 오류 |

공통 클라이언트는 CSRF 거절에 한해서 토큰을 갱신하고 한 번 재시도한다. 네트워크 오류나 가입·로그인 실패를 자동 재전송하지 않는다. CORS의 비허용 origin은 Spring CORS 필터가 403으로 차단하며 JSON 응답 형식이 아닐 수 있다.


## 회원 정보 추가 필드

현재 웹 회원가입 폼은 name(이름 2~50자), phoneNumber(휴대폰 형식)를 함께 입력합니다. 하위 호환을 위해 API에서는 두 필드를 생략할 수 있으며 nullable입니다. 사용자 응답에 name/phoneNumber가 추가됩니다. 방장/참여자의 공개 프로필 응답에는 전화번호·이름을 포함하지 않습니다. 전화번호 입력은 OTP 본인 인증이 아닙니다.

## 방·참여·정산 API

모두 세션 인증이 필요하며 변경 요청에는 CSRF 헤더가 필요합니다. 성공/실패 응답은 위 공통 규칙을 유지합니다.

| 메서드 | 경로 | 기능 |
|---|---|---|
| POST | /api/v1/rooms | 방 생성(201) |
| GET | /api/v1/rooms?destination=강남 | 정산 완료·취소 방을 제외한 방 최대 100개, 출발 시각·방 번호 내림차순 |
| GET | /api/v1/rooms/mine | 로그인 사용자의 방 최대 100개, 출발일·방 번호 내림차순 |
| GET | /api/v1/rooms/{roomId} | 방 상세 |
| GET | /api/v1/rooms/{roomId}/participations | 권한에 맞는 참여 목록 |
| POST | /api/v1/rooms/{roomId}/participations | 본인 신청(201) |
| POST | /api/v1/rooms/{roomId}/participations/{participationId}/approve | 방장 승인 |
| POST | /api/v1/rooms/{roomId}/participations/{participationId}/reject | 방장 거절 |
| POST | /api/v1/rooms/{roomId}/participations/{participationId}/cancel | 본인 취소 |
| POST | /api/v1/rooms/{roomId}/settlement | 방장 최종 요금 등록(201) |
| GET | /api/v1/rooms/{roomId}/settlement | 방장·승인된 동승자 정산 조회 |
| PATCH | /api/v1/rooms/{roomId}/settlement/receipts/{userId} | 방장 수령 확인 |

### 생성 요청과 응답

~~~json
{
  "origin": { "name": "수원역", "latitude": 37.2657, "longitude": 127.0007 },
  "destination": { "name": "강남역", "latitude": 37.4979, "longitude": 127.0276 },
  "departureAt": "2030-01-01T09:30:00Z",
  "capacity": 4
}
~~~

예시 날짜는 형식 설명이며 실제 사용할 때 미래의 출발 시간으로 정합니다. 출발·도착은 다른 이름/좌표, 정원은 방장 포함 2~4명, 출발은 미래 ISO 시각이어야 합니다.

RoomResponse: roomId, hostUserId, host {userId, nickname}, origin, destination, departureAt, capacity, participantCount, status. 참여 응답: participationId, roomId, userId, nickname, status. 상태값은 기존 공통 contracts.ts를 유지합니다.

### 내 동승방 조회(2026-11-14 추가)

GET /api/v1/rooms/mine은 요청 userId가 아닌 인증된 principal의 ID로 조회합니다. 본인이 방장이거나 본인의 참여 상태가 PENDING/APPROVED/BOARDING_CONFIRMED인 방을 반환합니다. 모집 종료·출발 시간 경과·정산 완료로 제외하지 않습니다. CANCELLED/REJECTED/TIMED_OUT 참여는 제외합니다. P1 탑승 이력/후기 API가 아닙니다.

### 참여와 정산 정책

- 승인 전 신청은 PENDING이며 정원에 포함하지 않습니다. 방장만 미래 출발 RECRUITING 방의 PENDING 신청을 승인·거절할 수 있습니다.
- 승인 시 방 행을 잠가 동시에 처리해도 정원을 넘지 않게 합니다. 중복 신청은 409, 정원 초과 승인은 ROOM_FULL(409)입니다.
- 본인은 RECRUITING/BOARDING_CHECK 단계에서 PENDING/APPROVED 참여를 취소할 수 있습니다. BOARDING_CONFIRMED 이후 취소는 차단합니다. TIMED_OUT 후 재신청도 차단합니다.
- 방장은 전체 참여 목록, 일반 사용자는 본인 신청과 공개된 승인/탑승확인 참여자만 볼 수 있습니다.
- 최종 요금 요청: {"totalFare":10003}. SETTLING 상태의 방장만 한 번 등록할 수 있습니다. 요금은 1~10,000,000원 정수입니다.
- 정산 응답: roomId, totalFare, farePerPerson, remainderFare, participantCount, receipts[{userId,nickname,received}]. 방장 포함 1~4명으로 계산하고 버림 차액을 별도 표시합니다.
- 수령 요청: {"received":true}. 방장만 수령을 확인할 수 있습니다. 방장 본인 부담은 처음부터 확인 처리하며, 전원이 확인되면 방 상태가 COMPLETED가 됩니다.
- 가상 운행과 SETTLING 전환은 서민수 담당 연결 지점입니다. 일반 클라이언트가 방 상태를 임의로 바꾸는 API는 제공하지 않습니다.

2026-11-16 보완: totalFare와 capacity에 소수 JSON 숫자를 보내면 자동 버림하지 않고 INVALID_INPUT(400)으로 거절합니다. 정산의 최대 허용 금액 10,000,000원은 화면에서도 쉼표 포함 10자리까지 입력할 수 있습니다.

## PR #5 검색 누락 수정

GET /api/v1/rooms는 기존 destination 조건에 선택 조건 origin과 period를 추가합니다. 기존 목적지 단독 요청은 그대로 동작합니다.

- origin/destination: 앞뒤 공백 제거, 대소문자 무시 부분 일치. %와 _는 일반 문자입니다.
- period: ALL(기본), MORNING, AFTERNOON, EVENING. 잘못된 값은 INVALID_INPUT(400)입니다.
- 한국 시간(Asia/Seoul) 기준: MORNING 00:00 이상 12:00 미만, AFTERNOON 12:00 이상 18:00 미만, EVENING 18:00 이상 24:00 미만입니다. 날짜 제한은 추가하지 않습니다.
- COMPLETED·CANCELLED 상태를 제외하고 출발지·목적지·시간대 조건을 DB에서 먼저 모두 적용한 뒤, departureAt과 roomId 내림차순으로 최대 100개를 반환합니다. 출발 시각이 지난 모집방도 검색 대상입니다.
- 화면은 모든 검색 조건을 서버에 보내며 서버 결과를 다시 잘라내지 않습니다. 디자인 preview의 샘플 데이터 필터는 별도입니다.

예시: GET /api/v1/rooms?origin=수원&destination=강남&period=EVENING

클라이언트 getRooms('강남') 호환을 유지하며 getRooms({origin:'수원',destination:'강남',period:'EVENING'})도 지원합니다. 화면의 전체/오전/오후/저녁은 API 코드로 변환합니다. 공통 계약 변경은 이번 PR 검토 항목입니다.


## 방장 정원 변경 및 방 삭제

- PATCH /api/v1/rooms/{roomId}/capacity, 요청 {"capacity":2}, 응답은 기존 RoomResponse입니다.
- DELETE /api/v1/rooms/{roomId}, 성공 응답 data는 null입니다.
- 두 요청 모두 세션·CSRF 인증과 방장 권한을 확인하고, 참여 승인과 같은 방 행 잠금을 사용합니다.
- 정원은 방장 포함 2~4명입니다. 정원 변경은 출발 시간이 지나지 않은 RECRUITING 방에서만 가능하며 현재 확정 인원보다 줄이면 CAPACITY_BELOW_PARTICIPANTS(409)입니다. 현재 인원이 정원을 모두 채운 상태에서는 정원을 다시 늘리는 요청도 ROOM_FULL(409)로 거절합니다. 대기 신청은 확정 인원에 포함하지 않습니다.
- RECRUITING 방 삭제는 출발 시간이 지나도 허용합니다. 정산 완료된 COMPLETED 방은 방장이 자기 목록에서 숨길 수 있습니다. 탑승 확인·운행·정산 진행 중에는 삭제를 차단합니다.
- 모집 중 방의 삭제는 RoomStatus.CANCELLED로 표시하는 논리 삭제입니다. 활성 참여 신청은 ParticipationStatus.CANCELLED로 전환하고 방을 검색·내 동승방에서 제외합니다. 상세 및 참여 목록은 404를 반환합니다. 정산 완료 방은 방장 개인 목록에서만 숨기며 다른 참여자의 동승 이력은 유지합니다. 완료 후 7일이 지나면 방은 목록에서 자동 정리되지만 완료 이력은 별도로 조회할 수 있습니다.
- 공통 RoomStatus에 CANCELLED를 추가했습니다. 현재 MySQL 스키마의 status VARCHAR(30)은 그대로 사용하며 신규 컬럼이나 테이블은 추가하지 않습니다. 다른 환경에서 native ENUM 스키마를 따로 사용한다면 허용 상태를 검토해야 합니다.
- 실제 요금은 정원(capacity)이 아닌 확정된 탑승 인원으로 나눕니다. 예: 정원 4명, 실제 방장+동승자 2명이면 24,000원은 1인 12,000원입니다.


## 장소 변경·자동차 경로·탑승 확인 (2026-11-17 dev)

모든 경로는 세션 인증이 필요하며 변경 요청에는 CSRF 헤더가 필요합니다.

| 메서드 | 경로 | 기능 |
|---|---|---|
| PATCH | `/api/v1/rooms/{roomId}/locations` | 방장의 출발지·목적지 변경. 요청 `{ "origin": { "name": "수원역", "latitude": 37.2657, "longitude": 127.0007 }, "destination": { "name": "강남역", "latitude": 37.4979, "longitude": 127.0276 } }`; 응답은 RoomResponse |
| GET | `/api/v1/routes/driving?originLatitude=37.2657&originLongitude=127.0007&destinationLatitude=37.4979&destinationLongitude=127.0276` | 자동차 도로 경로 조회. 응답 data는 `durationSeconds`, `distanceMeters`, `path[{latitude,longitude}]` |
| POST | `/api/v1/rooms/{roomId}/boarding-checks` | 방장의 탑승 확인 요청(201) |
| GET | `/api/v1/rooms/{roomId}/boarding-checks/current` | 현재 탑승 확인 조회 |
| POST | `/api/v1/rooms/{roomId}/boarding-checks/{boardingCheckId}/accept` | 승인된 참가자의 탑승 수락 |

- 장소 변경은 출발 전 RECRUITING 방의 방장만 가능하며, 승인된 참가자와 대기 신청자가 모두 없어야 합니다. 참가자나 대기 신청자가 있으면 `ROOM_HAS_APPLICANTS`(409)입니다.
- 경로 조회는 서버의 `KAKAO_REST_API_KEY`로 카카오모빌리티 API를 호출합니다. 키 누락은 `ROUTE_KEY_MISSING`(503), 요청 한도 초과는 `ROUTE_QUOTA_EXCEEDED`(503), 경로 없음은 `ROUTE_NOT_FOUND`(422)로 구분합니다. 지도에서 위치를 다시 고르면 경로를 새로 조회합니다.
- 탑승 확인은 서버 기준 60초 동안 진행합니다. 미응답 참가자는 시간 초과로 퇴장하며 같은 방에 다시 신청할 수 없습니다. 채팅 메시지는 아래 서버 API에 저장·조회합니다.

## 가상 택시 운행 (현재 `main`에 병합)

두 경로 모두 세션 인증이 필요하며 POST 요청에는 CSRF 헤더가 필요합니다.

| 메서드 | 경로 | 기능 |
|---|---|---|
| GET | `/api/v1/rooms/{roomId}/taxi` | 방장 또는 탑승 확인을 마친 동승자가 현재 가상 운행 상태 조회 |
| POST | `/api/v1/rooms/{roomId}/taxi/advance` | 방장이 `{ "expectedStatus": "BOARDING_CHECK" }`처럼 현재 단계를 보내 다음 단계 진행. `BOARDING_CHECK → TAXI_CALLING → TAXI_ASSIGNED → IN_RIDE → SETTLING` |

첫 호출은 최신 탑승 확인 요청이 완료됐고 현재 참여 인원 전원이 탑승을 수락한 경우에만 허용합니다. 이후 호출은 현재 단계의 바로 다음 단계로만 진행합니다. 요청의 `expectedStatus`가 실제 방 상태와 다르면 `TAXI_STAGE_CHANGED`(409)로 거절해 중복 요청이 단계를 건너뛰지 못하게 합니다. `SETTLING`에 도달하면 기존 정산 API에서 요금을 입력할 수 있습니다. 실제 택시 호출이나 차량 위치 조회는 수행하지 않습니다.


## 2026-11-25 신청자 요약·거리 검색 추가

- GET /api/v1/rooms/{roomId}/applicants/{userId}/profile: 해당 방장만 현재 대기/확정 신청자의 요약 조회 가능. averageRating(null=평가 없음), reviewCount, rideCount(정산 완료 횟수), reviews[{rating,comment}] 반환. 후기 최대 최근 100개, 평균·개수는 전체 기준. 회원 아이디·전화번호·다른 방 ID·이동 경로·후기 작성자 ID는 반환하지 않음.
- GET /api/v1/rooms: 기존 origin/destination/period와 호환. latitude, longitude, radiusMeters(100/300/500/1000), nearTarget(origin/destination) 추가. 세 좌표·반경 필드는 함께 제공해야 하며 잘못된 값은 400. 직선거리(지구 반지름 6,371km)와 텍스트·시간 조건 모두 적용 후 최대 100개 반환. 반경 검색 대상의 장소명은 프런트에서 비워 주변의 다른 이름도 포함함. 반대편 텍스트 조건은 유지.
- metro=true: 서울·경기권 검색을 위한 위도 36.85~38.30, 경도 126.35~127.90 범위를 출발지·목적지 모두에 적용. 이 범위는 행정구역 경계 폴리곤이 아니므로 일부 인접 지역이 포함될 수 있음. 기존 클라이언트의 생략 기본값은 false, 앱 목록은 true로 요청함.
- GET /api/v1/search-places?query=장소명: 카카오 Local API 결과 중 주소가 서울 또는 경기인 장소만 반환. [{name,address,latitude,longitude}]. 2~100자. 현재 서버의 KAKAO_REST_API_KEY 재사용. 키 미설정은 503 PLACE_KEY_MISSING, 공급자 오류는 502 PLACE_PROVIDER_ERROR.
- GET /api/v1/search-places/region?latitude=...&longitude=...: 카카오 행정구역 조회로 서울/경기도 여부 확인. 기존 API는 유지하지만 현재 앱의 택시방 검색에서는 호출하지 않는다.
- 2026-11-26부터 앱의 주변 택시방 검색은 장소 검색 결과에서 선택한 좌표만 사용한다. 앱은 GPS 위치 권한을 요청하지 않는다.

## 현재 `main`의 채팅·이력·후기·친구·신고 API

아래 경로는 기존 세션 인증을 사용하며 POST·DELETE에는 CSRF 헤더가 필요합니다. 상세 권한과 입력 제한은 각 Controller·Service 구현을 기준으로 합니다.

| 메서드 | 경로 | 기능 |
|---|---|---|
| GET·POST | `/api/v1/rooms/{roomId}/messages` | 참여 권한을 확인해 채팅 기록 조회(`after` 선택)·메시지 저장 |
| GET | `/api/v1/history` | 본인의 동승 이력 목록 |
| GET·DELETE | `/api/v1/history/{roomId}` | 완료된 동승의 상세 조회·본인 목록에서 숨김 |
| GET·POST | `/api/v1/rooms/{roomId}/reviews` | 해당 방 후기 조회·작성 |
| GET | `/api/v1/reviews/mine` | 본인이 작성한 후기 조회 |
| GET | `/api/v1/friends` | 친구·받은 요청·보낸 요청 목록 |
| GET | `/api/v1/friends/search?query=...` | 아이디 기준 사용자 검색 |
| GET | `/api/v1/friends/users/{userId}` | 친구 후보 프로필 조회 |
| POST | `/api/v1/friends/requests` | 친구 요청 |
| POST | `/api/v1/friends/requests/{friendshipId}/accept` | 받은 요청 수락 |
| DELETE | `/api/v1/friends/{friendshipId}` | 친구 또는 요청 삭제 |
| GET·POST | `/api/v1/reports` | 본인 신고 내역 조회·신고 접수 |

열린 채팅방의 앱은 약 2초 간격으로 새 메시지를 조회합니다. 외부 채팅 서비스나 WebSocket은 사용하지 않습니다. 신고는 접수·저장까지 구현됐고 관리자 검토·제재 기능은 없습니다. 후기·평점의 매너온도 자동 반영도 구현되지 않았습니다.
