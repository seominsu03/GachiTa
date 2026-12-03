# 같이타(GachiTa)

같은 방향의 동승자를 찾아 택시비를 나누는 Expo/React Native + Spring Boot 앱입니다.

회원관리·택시방·참여 신청·탑승 확인·지도와 자동차 도로 경로·가상 운행·정산, 서버 저장형 채팅, 동승 이력·후기, 친구·신고 기능이 `main`에 통합되었습니다. 주변 방 검색은 검색한 출발지 또는 목적지를 기준으로 반경을 적용하며 휴대폰 GPS 검색은 포함하지 않습니다. 실제 택시 호출과 앱 내 결제는 구현하지 않았습니다. 기능별 검증 기록과 남은 범위는 구현 현황을 참고하세요.

## 실제 구현 화면

최종보고서 15쪽의 로그인 직후 홈 화면입니다. 출발지·목적지와 출발 시간을 선택하고 모집 중인 택시방을 확인할 수 있습니다.

<img src="docs/images/implementation/slide-15-execution-1.jpg" alt="같이타 로그인 후 홈 화면" width="300">

최종보고서 14~34쪽의 다른 실제 실행 화면은 [구현 화면 모음](docs/IMPLEMENTATION_SCREENSHOTS.md)에서 볼 수 있습니다. 기획 화면은 포함하지 않았습니다.

- [바로 실행하기: MySQL 없는 데모와 MySQL 개발 환경](docs/RUN_GUIDE.md)
- [작성자별 문서 목록](docs/README.md)
- [진행 상황과 실제 검증 범위](docs/IMPLEMENTATION_STATUS.md)
- [서버 API](docs/API_SPEC.md)
- [A 담당 구현 및 B 연결 안내](docs/TEAM_A_HANDOFF.md)
- [구현 화면](docs/SCREEN_MAP.md)
- [김동민·서민수 역할 분담](docs/team_roles.md)
- [서민수 담당 구현·통합 작업 정리](docs/SEOMINSU_WORK_SUMMARY.md)
- [공통 개발 규칙](GachiTa_COMMON_DEV_RULES.md)

실제 작업 폴더는 이 README가 있는 저장소입니다. 바탕 화면의 별도 Gachita 정적 웹 골격과 혼용하지 않습니다.

## 기술 구성

- Expo SDK 58, React Native, TypeScript, Expo Router
- Java 21, Spring Boot 3.5.16, Spring Security, JPA
- MySQL(개발/운영), H2(테스트/로컬 일회성 데모)
- 세션 쿠키 인증, 변경 요청의 CSRF 검증, 공통 REST API 응답

## 검사

프로젝트 루트에서:

~~~powershell
npx tsc --noEmit
npx expo lint
node --test scripts/test-auth.cjs
cd backend
.\mvnw.cmd test
~~~

경로·상태·API 이름은 공통 개발 규칙을 따릅니다. 임시 데이터 화면인 /preview는 실제 서버 데이터와 분리되어 있습니다.
