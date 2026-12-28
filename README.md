# WIPI-X

**한국어** · [English](docs/readme/en.md) · [日本語](docs/readme/ja.md) · [简体](docs/readme/zh-CN.md) · [繁體](docs/readme/zh-TW.md)

KTF·LGT·SKT 피처폰 게임과 자바 게임(J2ME MIDP)을 안드로이드에서 실행할 수 있습니다.

[**Google Play에서 설치**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [1.0.0 (124) 변경점](https://github.com/hun99999/wipi-x-releases/releases/tag/v1.0.0)

<p align="center">
  <a href="assets/screenshots/v123-forest.png"><img src="assets/screenshots/v123-forest.png" width="32%" alt="세로 기본 키패드로 숲길에서 편지를 모은 장면"></a>
  <a href="assets/screenshots/v123-stars.png"><img src="assets/screenshots/v123-stars.png" width="32%" alt="양손 분할 키패드로 달동네 위의 별을 모으는 모습"></a>
  <a href="assets/screenshots/v123-reef-phone.png"><img src="assets/screenshots/v123-reef-phone.png" width="32%" alt="세로 화면에서 잠수정을 움직여 보석 두 개를 얻은 모습"></a>
</p>

촬영용 예제 게임은 앱에 포함되지 않습니다.

## 게임 추가하기

**파일 넣기**에서 가지고 있는 `.zip`, `.jar`, `.wipix` 파일을 고르세요. 게임 하나가 담긴 ZIP은 그대로 열 수 있습니다. `.jad`와 `.jar`가 한 쌍이면 같은 폴더에서 두 파일을 함께 선택하세요.

**게임 추가**에서 폴더째 가져올 수도 있습니다. 게임을 누르면 실행되고, 길게 누르면 **게임 정보**를 열 수 있습니다.

[처음 사용하기](docs/GETTING_STARTED.md) · [호환성 안내](docs/COMPATIBILITY.md) · [게임 카탈로그](https://wipix.valiostudio.com/ko/games/) · [레트로북 공략](https://retrobook.valiostudio.com/)

<p align="center">
  <a href="assets/screenshots/v123-library-titles.png"><img src="assets/screenshots/v123-library-titles.png" width="49%" alt="세 게임과 두 즐겨찾기가 있는 게임함"></a>
  <a href="assets/screenshots/v123-reef.png"><img src="assets/screenshots/v123-reef.png" width="49%" alt="정사각형 게임기에서 잠수정을 움직여 보석을 모으는 모습"></a>
</p>

## 1.0.0 — 전체 화면과 사진첩

가로와 세로 모두 전체 화면에서 상태 표시줄과 내비게이션 바가 자동으로 숨겨집니다. **일시정지 → 스크린샷**을 누르면 키패드를 뺀 게임 화면만 PNG로 저장됩니다.

**게임 정보 → 내가 찍은 사진첩**에서 사진을 눌러 확대하거나 줄이세요. **플레이 시간**에서 날짜를 누르면 그날 게임별로 얼마나 플레이했는지 볼 수 있습니다. **키 매핑 → 전체 키**에서는 각 키에 연결된 패드 버튼을 확인할 수 있습니다.

<p align="center">
  <a href="assets/screenshots/game-detail.png"><img src="assets/screenshots/game-detail.png" width="32%" alt="게임 정보에서 여는 저장 백업, 사진첩과 플레이 시간"></a>
  <a href="assets/screenshots/photo-album.png"><img src="assets/screenshots/photo-album.png" width="32%" alt="내가 찍은 사진첩에서 연 노을 속 비행 장면"></a>
  <a href="assets/screenshots/all-keys-guide.png"><img src="assets/screenshots/all-keys-guide.png" width="32%" alt="전체 키 목록에서 A 버튼, 십자키 가운데, Enter가 연결된 확인 키를 선택한 모습"></a>
</p>

## 버튼 배치와 키 매핑

**설정 → 화면·키패드**에서 **키 위치와 크기**를 눌러 버튼을 옮겨 보세요. 가로와 세로 배치는 따로 저장됩니다. **화면 위에 겹치기**를 선택하면 키패드 불투명도를 조절할 수 있습니다. 0%로 숨겨도 원래 자리를 누르면 입력됩니다.

게임을 가로로 열려면 일시정지한 뒤 **키패드 설정 → 고급 화면 설정 · 이전 설정 복구 → 게임 실행 방향 → 가로**를 선택하세요.

<p align="center">
  <a href="assets/screenshots/v123-reef-wide.png"><img src="assets/screenshots/v123-reef-wide.png" width="100%" alt="가로 화면 양쪽에 놓인 방향키와 숫자 키"></a>
</p>

게임패드와 키보드는 **설정 → 키 매핑**에서 연결합니다. **키 테스트**에서 오른쪽 방향키를 눌러 어느 키로 전달되는지 확인해 보세요.

<details>
<summary>게임패드 입력 확인</summary>

<p align="center">
  <a href="assets/screenshots/v123-keymap.png"><img src="assets/screenshots/v123-keymap.png" width="49%" alt="게임패드 공통 키 매핑"></a>
  <a href="assets/screenshots/v123-test.png"><img src="assets/screenshots/v123-test.png" width="49%" alt="키 테스트에서 확인한 방향키 오른쪽"></a>
</p>

</details>

휴대용 게임기에서는 십자키나 왼쪽 스틱으로 게임함의 파란 테두리를 옮기세요. **A**를 짧게 누르면 게임이 열리고, 길게 누르면 옵션이 나옵니다. 사진첩에서는 좌우로 사진을 넘기고 **A**로 확대하거나 줄이세요.

<p align="center">
  <a href="assets/screenshots/rg-dpad-cursor.png"><img src="assets/screenshots/rg-dpad-cursor.png" width="32%" alt="격자에서 금색 즐겨찾기 카트리지를 가리키는 선택 커서"></a>
  <a href="assets/screenshots/rg-list-cursor.png"><img src="assets/screenshots/rg-list-cursor.png" width="32%" alt="십자키로 선택한 목록의 두 번째 게임"></a>
  <a href="assets/screenshots/rg-photo-album.png"><img src="assets/screenshots/rg-photo-album.png" width="32%" alt="레트로 게임기 사진첩의 이전 사진과 다음 사진 버튼"></a>
</p>

Daijishō, ES-DE, Beacon, Pegasus 같은 외부 런처를 설정하기 전에 WIPI-X 게임함에서 해당 게임을 한 번 실행하세요.

[레트로 게임기와 컨트롤러 설정](docs/HANDHELDS.md)

## 피처폰 메뉴로 바꾸기

**설정 → 앱 외관 → 2G 피처폰**을 선택하면 키패드만으로 게임을 찾고 실행할 수 있습니다. **휴대폰 테마**와 **게임함 테마**는 따로 고를 수 있습니다.

**게임 검색 → 자음 숫자 찾기**에서 ‘달빛’의 초성 ㄷ과 ㅂ에 해당하는 `67`을 누르세요. **결과 보기 → 게임함 옵션**에서 게임을 실행하거나 사진첩을 열 수 있습니다. **받은 쪽지함**을 새로고침하면 업데이트 소식을 오프라인에서도 읽을 수 있습니다.

<p align="center">
  <a href="assets/screenshots/2g-dial-find.png"><img src="assets/screenshots/2g-dial-find.png" width="49%" alt="천지인 자음 숫자 찾기에서 67로 좁힌 결과"></a>
  <a href="assets/screenshots/2g-options-album.png"><img src="assets/screenshots/2g-options-album.png" width="49%" alt="게임함 옵션의 사진첩과 SHA-256 포함 진단 복사"></a>
</p>

숫자 키 위의 **키패드 접기**를 누르면 화면이 넓어집니다. 정사각형 레트로 게임기에서는 메뉴를 열 때 키패드가 자동으로 숨겨집니다.

<details>
<summary>휴대폰 테마 6종과 통신사별 게임함 보기</summary>

<p align="center">
  <a href="assets/screenshots/v123-hill.png"><img src="assets/screenshots/v123-hill.png" width="32%" alt="Anyplay 컬러의 풍차 언덕"></a>
  <a href="assets/screenshots/v123-anyplay-black.png"><img src="assets/screenshots/v123-anyplay-black.png" width="32%" alt="Anyplay 블랙GUI의 토성"></a>
  <a href="assets/screenshots/v123-chocolate-night.png"><img src="assets/screenshots/v123-chocolate-night.png" width="32%" alt="WYON 초콜릿의 야경"></a>
</p>

<p align="center">
  <a href="assets/screenshots/v123-lollipop-hills.png"><img src="assets/screenshots/v123-lollipop-hills.png" width="32%" alt="WYON 롤리팝의 토끼와 무지개"></a>
  <a href="assets/screenshots/v123-dolphin.png"><img src="assets/screenshots/v123-dolphin.png" width="32%" alt="FLY 스카이의 돌고래"></a>
  <a href="assets/screenshots/v123-fever-blue.png"><img src="assets/screenshots/v123-fever-blue.png" width="32%" alt="FEVER 클래식의 비행기"></a>
</p>

<p align="center">
  <a href="assets/screenshots/v123-wate-games.png"><img src="assets/screenshots/v123-wate-games.png" width="32%" alt="WATE 게임함에서 선택한 산호섬 탐험"></a>
  <a href="assets/screenshots/v123-magic-games.png"><img src="assets/screenshots/v123-magic-games.png" width="32%" alt="magic 멀티박스의 즐겨찾기 두 개"></a>
  <a href="assets/screenshots/v123-ez-games.png"><img src="assets/screenshots/v123-ez-games.png" width="32%" alt="ez-X 게임함의 J2ME 세 편"></a>
</p>

</details>

## 기기를 바꿀 때

게임 안에서 저장하고 종료한 뒤 **게임 정보 → 게임 저장 백업**에서 `.wipixsave` 파일을 내보내세요. 원래 게임 파일과 백업을 함께 옮기고 같은 판본에서 복원하세요. **설정 → 게임 저장 자동 백업**에서 백업 폴더도 지정할 수 있습니다.

가상 번호를 사용하는 KTF 게임의 새 백업은 0.1.122 이상에서 복원하세요. 업데이트할 때는 기존 앱을 지우지 말고 Google Play에서 바로 업데이트하세요.

## 게임이 시작되지 않을 때

첫 실행에서 휴대폰을 다시 시작하라는 안내가 나온 뒤 게임이 닫히면 게임함에서 같은 게임을 한 번 더 여세요.

통신 오류로 막혔다면 **일시정지 → 가상 통신 → 이번만 켜기**를 선택하세요. 재시도가 없는 게임은 실행 전에 **게임 정보**에서 켜세요. 서버가 필요한 로그인·결제·다운로드는 할 수 없습니다. 가상 통신을 켠 회차는 폴더 자동 백업을 건너뛰므로 게임 안에서 저장하세요.

## 문제 제보

판본을 확인하려면 **게임 정보 → SHA-256 포함 진단 복사**를 사용하세요.

기기 모델, 안드로이드 버전, WIPI-X 버전, 게임 판본과 문제가 생기기 직전의 조작을 알려 주세요. 제보는 공개됩니다. 개인정보와 게임 원본, 저장 파일은 올리지 말고 화면 속 게임 이름과 아이콘, 플레이 장면은 가려 주세요.

[실행 오류](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [버튼·기기 문제](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [게임 요청·투표](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [기타 문의](SUPPORT.md)

<details>
<summary>지원 기기</summary>

안드로이드 8.0 이상 스마트폰, 태블릿, 레트로 게임기에서 사용할 수 있습니다. 게임은 앱에 포함되지 않으며 게임 파일과 진행 기록은 기기에 저장됩니다.

`arm64-v8a` · `armeabi-v7a` · `x86_64`

</details>

[변경 내역](docs/UPDATES.md) · [기존 테스터 안내](docs/TESTING.md) · [WIPI-X 소개](https://wipix.valiostudio.com/ko/about/)

[공식 홈페이지](https://wipix.valiostudio.com/) · [개인정보처리방침](https://wipix.valiostudio.com/privacy/) · [지원 이메일](mailto:wipix@valiostudio.com)
