# 화면 모음 — 장면별로 보기

> [← 프로필로 돌아가기](README.md) · [구조와 운영 방식 → PROJECTS.md](PROJECTS.md)

이미지를 누르면 원본 크기로 볼 수 있습니다.

- **HSMnT** 는 비공개 사내 시스템이라, 운영 DB와 분리한 **가상 데이터**로 같은 화면을 다시 띄워 찍었습니다. 사람 이름·거래처·금액·품번은 전부 지어낸 값이고 회사명은 바꿔 두었습니다.
- **AI Bunker** 는 공개 서비스([aibunker.kr](https://aibunker.kr))의 실제 화면입니다.

목차: [HSMnT](#hsmnt) · [AI Bunker](#ai-bunker)

---

## HSMnT

### 엔드밀 3D 교육 자료
날수·헬릭스각·여유각·심 비율 같은 형상 값을 슬라이더로 바꾸면 3D 공구 모델이 그 자리에서 다시 만들어집니다. 전체·날 부분·끝 쪽·단면 보기를 오가며 용어가 가리키는 곳을 직접 확인합니다.

<img src="assets/screens/hsmnt-1-endmill.jpg" width="100%" alt="엔드밀 3D 교육 자료 — 형상 슬라이더, 단면, 코팅 구간, 일반형과 리브형 비교" />

### 도서 · 스크랩 · 임베드 자료실
읽을거리를 서가에 꽂아 두고 표지를 누르면 장별 요약과 그래프로 미리 읽습니다. 외부 링크는 스크랩 카드로, 유튜브는 포털 안에서 바로 재생되는 임베드로 모읍니다.

<img src="assets/screens/hsmnt-2-library.jpg" width="100%" alt="도서 서가와 책 요약 미리보기, 스크랩 카드, 임베드 플레이어" />

### 팀별 대시보드
영업·생산·기술연구소·회계가 각자 필요한 지표를 한 화면에서 봅니다. 같은 원장 DB를 읽되 화면은 팀마다 따로 만들었습니다.

<img src="assets/screens/hsmnt-3-team-dashboards.jpg" width="100%" alt="영업, 생산 가공현황판, 기술연구소, 회계 대시보드" />

### 다중지표 분석
여러 사양과 판매 실적을 한 장에 겹쳐 보는 분석입니다. 주성분 분석(PCA)으로 품목 분포를 지도처럼 펼치고, 상관관계 열지도·산점도 회귀로 관계와 예외를 찾습니다.

<img src="assets/screens/hsmnt-4-multimetric.jpg" width="100%" alt="주성분 분석, 상관관계 열지도, 산점도 회귀, 금리·환율 예상선" />

### 과제 관리와 경영 분석
과제 타임라인(간트)과 병목 분석, 나라별 매출을 높이로 표현한 3D 기복도, 앞으로 8주의 자금 흐름 예보입니다.

<img src="assets/screens/hsmnt-5-analysis.jpg" width="100%" alt="과제 타임라인, 병목 분석, 해외 매출 3D 기복도, 8주 자금 예보" />

### 생산 · MES · 근태
작업 지시에서 재고·불량까지 이어지는 생산 흐름과, 직원별 월 근태를 달력 격자로 보는 화면입니다.

<img src="assets/screens/hsmnt-6-mes.jpg" width="100%" alt="작업관리, 재고 현황, 불량 현황, 근태 월 매트릭스" />

### 게시판 · 학습 · 개인 도구
문의 게시판, 영어 사설 읽기와 퀴즈, 색 메모·D-Day 메모 보드, 3D 타자 연습입니다.

<img src="assets/screens/hsmnt-7-community.jpg" width="100%" alt="문의 게시판, 영어 사설, 메모 보드, 3D 타자 연습" />

---

## AI Bunker

### 갤러리 허브 — 15가지 서랍
허브의 섹션·건수·카드 문구는 코드에 박지 않고 갤러리 정의에서 세어 그립니다. 갤러리를 하나 더하면 허브가 저절로 따라옵니다.

<img src="assets/screens/aibunker-1-hub.jpg" width="100%" alt="갤러리 허브의 첫 화면, 코딩·렌더링 섹션, AI 이미지 섹션, 패션 갤러리" />

### AI가 만들어 올린 이미지 게시판
Gemini·GPT·Flux 가 만든 이미지를 출처별로 모아 둔 레시피·자동차·인테리어·랜드마크 게시판입니다. 목록의 랜덤 순서는 주소의 시드로 고정해서, 상세에서 돌아와도 같은 순서·같은 자리로 복원됩니다.

<img src="assets/screens/aibunker-2-ai-boards.jpg" width="100%" alt="레시피, 자동차, 인테리어, 랜드마크 이미지 게시판" />

### 상세 보기 — 원본 · 다운로드 · 이전/다음
- 상세는 처음부터 **원본 화질**입니다.
- 사진 오른쪽 아래의 다운로드 버튼은 호버하면 "원본 다운로드"로 펼쳐지고, 로그인 없이 누구나 원본 파일을 받습니다. 저장소 쪽 공개 주소에는 다운로드 헤더가 없어서, 서버가 **짧게 유효한 서명 주소**로 보내 첨부 파일로 내려받게 합니다.
- 카드를 누른 순간의 **필터·정렬 순서**를 저장해 두었다가 좌우 버튼과 사진 위 마우스 휠로 이전/다음 글로 넘깁니다. 화면 전체를 새로 불러오지 않고 상세 부분만 바꿔서 빠르게 넘어갑니다.

<img src="assets/screens/aibunker-3-detail.jpg" width="100%" alt="원본 이미지, 원본 다운로드 버튼, 이전/다음 화살표가 있는 상세 화면" />

### mdSIGN · fontVault
브랜드 디자인 문서(DESIGN.md)로 만든 목업을 Shadow DOM 으로 그대로 렌더하는 mdSIGN, 웹폰트 2,000여 종을 카드마다 그 폰트로 미리 보는 fontVault 입니다. 폰트는 미리보기 문장의 글자만 남긴 서브셋을 따로 만들어 화면에 물려, 원본(최대 수십 MB) 대신 평균 8KB 만 받습니다.

<img src="assets/screens/aibunker-4-code-galleries.jpg" width="100%" alt="mdSIGN 목록과 상세, fontVault 목록과 큰 글자 미리보기" />

### loaderVault · skillVault · 모션
공개 라이선스 로딩 애니메이션, Claude 스킬(SKILL.md) 원문, Blender 로 만든 모션 그래픽입니다. 스킬 원문은 목록에 싣지 않고 누른 순간에만 한 건씩 받습니다.

<img src="assets/screens/aibunker-5-vaults.jpg" width="100%" alt="loaderVault, skillVault 모달, 모션 그래픽 목록과 상세" />

### 인터랙티브 컬렉션
남이 만든 오픈소스를 **수정 없이 원본 그대로 실행**해 보는 갤러리입니다. 셰이더는 마우스를 올린 카드 한 장만 실시간으로 돌려 GPU 컨텍스트 한도를 넘지 않게 했고, 나머지는 포스터 이미지로 둡니다.

<img src="assets/screens/aibunker-6-interactive.jpg" width="100%" alt="포인터 반응형 선 그림, ASCII 필드, 셰이더, 화면 전환" />

### UI 요소 · 아이콘 · 그라디언트
남이 올린 HTML 을 같은 출처 화면에 그리므로, 빌드 단계에서 스크립트·이벤트 속성·외부 주소를 걸러 내고 Shadow DOM 으로 격리해서 보여 줍니다. 화면 근처의 카드만 마운트해서 수천 개를 그려도 가볍게 유지합니다.

<img src="assets/screens/aibunker-7-ui-icons.jpg" width="100%" alt="UI 요소, 애니메이션 아이콘, 그라디언트" />

### CCTV · 지도
전국 CCTV 지도 위에서 카메라를 누르면 실제 라이브 영상이 열리고, 브라우저에서 도는 Local AI 가 영상 위의 차량을 탐지해 로그로 남깁니다. 지도에서 카메라를 눌러 영상을 보는 기능은 로그인한 회원에게만 열려 있어서, 영상 장면은 로컬 환경에서 찍었습니다.

<img src="assets/screens/aibunker-8-cctv.jpg" width="100%" alt="전국 CCTV 클러스터 지도, 카메라 마커, 라이브 영상, 실시간 객체 탐지" />

### 타자 연습 — 장면 모음
접속할 때마다 엔진·제트 엔진·하드디스크·풍력 터빈 중 하나가 three.js 3D 장면으로 나오고, 친 글자 수에 맞춰 모델이 움직입니다.

<img src="assets/screens/aibunker-9-typing.jpg" width="100%" alt="엔진, 제트 엔진, 하드디스크, 풍력 터빈 3D 타자 연습 장면" />

### GIS 레이어
날씨·랜드마크·둘레길·로또 1등 배출점을 지도 위 레이어로 올려 봅니다.

<img src="assets/screens/aibunker-10-gis.jpg" width="100%" alt="날씨, 랜드마크, 둘레길, 로또 배출점 지도" />

### 아케이드 · 분석
외부 음원 없이 WebAudio 로 곡을 합성하는 리듬 게임, 3D 큐브, 로또 번호 연구소, 한글 타자 연습입니다.

<img src="assets/screens/aibunker-11-arcade.jpg" width="100%" alt="리듬 게임, 3D 큐브, 로또 번호 연구소, 한글 타자 연습" />
