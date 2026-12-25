# 제주도 3박 4일 GPS 여행 지도 앱 (PWA)

HTML5, CSS, JavaScript와 Leaflet + OpenStreetMap 기반의 서버 없는(Serverless) 제주 가족여행 전용 GPS 지도 앱입니다.

## 주요 기능
- **확정 3박 4일 일정 (25개 항목 / 23개 고유 장소)**: 1~4일차 탭 및 전체 보기, 일차별 경로 색상(파랑/초록/주황/보라)
- **실시간 GPS (`watchPosition`)**: 파란색 현재 위치 마커, 정확도 반경, 자동 추적 ON/OFF, 백그라운드 절전, 2분 경과 오래된 좌표 차단
- **네이버지도 원클릭 자동차 길찾기**: 공식 `nmap://route/car` URL Scheme 적용, Android `intent://` 및 iOS 대체 안내, 웹 길찾기 대체 연결
- **무료 도로 경로 + 직선 연결선 구분**: OSRM 공개 라우팅(7일 로컬 캐시) 적용, 미수신 시 점선 직선 연결선 명시
- **방문 진행 관리**: 완료 체크/시간 기록, 건너뛰기, 순서 변경, 장소 추가/삭제, 원본 일정 복원 (`localStorage` 영구 저장)
- **겨울철 도로 안전정보**: 제주경찰청 도로 통제상황, 제주교통정보센터 CCTV, 기상청 특보, 사려니숲길 공식 안내 연결
- **PWA & 오프라인 지원**: 스마트폰 홈 화면 설치, 오프라인 시 일정·장소·좌표·방문기록 열람 가능 (OSM 타일 대량 다운로드 금지 정책 준수)

## GitHub Pages 배포 방법
1. GitHub에 새 저장소(Repository)를 생성합니다.
2. 이 ZIP 파일의 모든 내용(`index.html`, `manifest.webmanifest`, `sw.js`, `places.json`, `icons/`, `README.md`, `verification-report.md`)을 저장소 루트에 업로드합니다.
3. 저장소 **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `/root`)** 를 선택하고 저장합니다.
4. 생성된 `https://<사용자명>.github.io/<저장소명>/` HTTPS 주소로 스마트폰에서 접속해 홈 화면에 추가(PWA 설치)합니다.
