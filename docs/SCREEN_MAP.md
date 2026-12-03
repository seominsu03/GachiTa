# 구현 화면과 담당 범위

갱신일: 2026-12-03. 화면 번호는 docs/team_roles.md 기준입니다. 상태는 `main`에 병합된 코드 기준입니다.

| 화면 | 실제 Expo Router 파일 | 상태 |
|---|---|---|
| 회원가입 S-01 | src/app/(auth)/signup.tsx | 서버 연결 |
| 로그인 S-02 | src/app/(auth)/login.tsx | 서버 연결 |
| 메인 S-03 | src/app/(tabs)/index.tsx | 서버 방 목록 |
| 목록 S-04 | src/app/(tabs)/rooms.tsx | 목적지 검색·필터 |
| 생성 S-05 | src/app/rooms/create.tsx | 지도 선택 화면에서 출발지·도착지 좌표를 확정해 방 생성 |
| 지도 위치 선택 | src/app/map/picker.tsx | 출발지·도착지 각각 검색 또는 지도 이동으로 선택·미세 조정; 두 좌표의 도로 경로·거리·예상 시간 표시 |
| 채팅 목록 | src/app/(tabs)/chats.tsx | 참여 중인 방을 서버에서 조회 |
| 택시방 채팅·탑승 확인 | src/app/rooms/[roomId]/chat.tsx | 서버 저장형 메시지 조회·전송과 탑승 확인 요청·응답 |
| 상세 S-06~07 | src/app/rooms/[roomId]/index.tsx | 신청·취소·정산 진입 |
| 동승 관리 S-08~11 | src/app/rooms/[roomId]/participants.tsx | 방장 승인·거절 |
| 정산 진입 S-17~21 | src/app/rooms/[roomId]/settlement/index.tsx | 승인된 참여자 조회 |
| 요금 입력·확인 | src/app/rooms/[roomId]/settlement/amount.tsx | SETTLING에서 방장 입력; step=confirm으로 결과 확인 |
| 수령 현황 | src/app/rooms/[roomId]/settlement/status.tsx | 방장 받았음 확인 |
| 정산 완료 | src/app/rooms/[roomId]/settlement/complete.tsx | 미수령이 있으면 현황 화면으로 표시 |
| 마이페이지 S-22 | src/app/(tabs)/mypage.tsx | 내 정보와 동승 이력·후기·친구·신고 메뉴, 로그아웃 |
| 동승 이력 | src/app/history/index.tsx, src/app/history/[rideId].tsx | 본인 기록 목록·상세, 완료 이력 숨김 |
| 후기·평가 | src/app/reviews/index.tsx, src/app/reviews/create.tsx | 완료된 동승의 후기 조회·작성 |
| 친구 | src/app/friends/index.tsx, src/app/friends/[userId].tsx | 사용자 검색·친구 요청·수락·삭제·프로필 |
| 신고 | src/app/reports/index.tsx, src/app/reports/create.tsx, src/app/reports/complete.tsx | 사용자 신고 접수·본인 내역 |
| 가상 운행 | src/app/rooms/[roomId]/taxi.tsx | 방장의 단계 전환, 참여자의 상태 조회 |
| 디자인 예시 | src/app/preview.tsx | 실제 계정·서버와 분리한 샘플 |

실제 화면은 공통 RoomRoute/RoomScreens/SettlementScreens 컴포넌트를 재사용합니다. 웹의 /preview는 시안 점검용이며 서버 구현 완료를 뜻하지 않습니다.

채팅 메시지의 서버 저장·조회, 탑승 확인, 지도 위치 선택·도로 경로, 가상 운행과 정산 화면이 코드에 연결돼 있습니다. 실제 택시 호출·결제는 구현 범위에 포함하지 않습니다. 최근 추가 기능의 두 휴대폰·MySQL 통합 검증 범위는 [구현 현황](IMPLEMENTATION_STATUS.md)을 참고하세요.
