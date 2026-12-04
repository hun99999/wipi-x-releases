<p align="center">
  <img src="assets/wipi-x.png" alt="WIPI-X" width="160" height="160">
</p>

# WIPI-X

**그 시절 피쳐폰 게임을, 오늘의 Android에서.**

WIPI-X는 KTF·LGT WIPI 게임 파일을 Android에서 실행하는 오프라인 피쳐폰 게임 에뮬레이터입니다. Valio Studio가 만들고 있습니다. Android 8.0 이상에서 사용하며, 게임 파일과 저장 데이터는 기기 안에서 처리합니다.

[공식 홈페이지](https://wipix.valiostudio.com/) · [테스트 참여 안내](docs/TESTING.md) · [릴리즈 노트](https://github.com/hun99999/wipi-x-releases/releases) · [게임 카탈로그](https://wipix.valiostudio.com/ko/games/) · [문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

**WIPI-X 0.1.95 · 비공개 테스트 Alpha**

12월 4일(한국 시간)에 빌드 95를 대한민국 비공개 테스트 심사에 제출했습니다. 같은 날 오후 1시 3분, Play Console에서 선택한 테스터에게 제공 중임을 확인했습니다. [WIPI-X 0.1.95 — 독립 엔진과 새 키패드 배치](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.95)

## 업데이트 전 확인할 점

독립 엔진의 1차 테스트 대상은 정확한 게임 판본 6종입니다. 구판에서 지원하던 일부 판본은 새 엔진에서 아직 실행할 수 없습니다. 보유한 판본과 실기에서 확인한 플레이 범위는 공식 목록에서 확인하세요. [1차 지원 목록](https://wipix.valiostudio.com/ko/#first-release) · [구판 호환성 기록](docs/COMPATIBILITY.md)

기존 앱에서 게임 안의 저장을 마치고 정상 종료한 뒤 라이브러리의 게임 카드를 길게 눌러 **저장 파일 내보내기**를 선택하세요. 원래 게임 파일과 백업을 함께 보관하세요. 테스트 계정의 Google Play에 업데이트가 표시되면 기존 앱을 삭제하지 않고 설치하세요. [테스트 참여 안내](docs/TESTING.md)

## 화면과 조작

- 세 가지 레트로 테마가 각각 두 가지 색상과 어울리는 키패드 스킨을 제공합니다.
- 세로 키패드 다섯 가지와 가로 키패드 두 가지 중 하나를 선택하고 키마다 위치·크기·표시 여부를 조절할 수 있습니다.
- 물리 컨트롤러를 쓸 때는 오버레이를 완전히 숨기고, WIPI 키 21개와 일시정지를 공통 또는 게임별 프리셋에 연결할 수 있습니다.
- 화면 키의 진동 세기와 게임 자체의 진동을 따로 설정할 수 있습니다.

앱에는 게임 파일이 포함되어 있지 않습니다. 이용 권한이 있는 파일을 준비하세요. 공식 설치와 업데이트는 Google Play에서 제공합니다. [처음 사용하기](docs/GETTING_STARTED.md) · [릴리즈 노트](docs/UPDATES.md)

## 구판 화면

아래 이미지는 기존 테스트 앱의 플레이 화면입니다. 게임 영역은 모자이크 처리했습니다.

<p align="center">
  <img src="assets/screenshots/gameplay-01.jpg" alt="게임 영역을 모자이크한 WIPI-X 세로 플레이 화면 1" width="220">
  <img src="assets/screenshots/gameplay-02.jpg" alt="게임 영역을 모자이크한 WIPI-X 세로 플레이 화면 2" width="220">
  <img src="assets/screenshots/gameplay-03.jpg" alt="게임 영역을 모자이크한 WIPI-X 세로 플레이 화면 3" width="220">
</p>

라이브러리와 설정 화면은 구판 0.1.0을 Android 태블릿에서 촬영했습니다.

<table>
  <tr>
    <th>라이브러리 · 게임 가져오기</th>
    <th>화면과 키패드 설정</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/library.png" alt="게임을 가져오기 전의 WIPI-X 라이브러리" width="300"></td>
    <td align="center"><img src="assets/screenshots/settings.png" alt="WIPI-X 화면 모드와 키패드 설정" width="300"></td>
  </tr>
  <tr>
    <th>게임패드 키매핑 · 라이트</th>
    <th>게임패드 키매핑 · 다크</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/controller-light.png" alt="라이트 테마의 게임패드 배열 선택과 키매핑" width="300"></td>
    <td align="center"><img src="assets/screenshots/controller-dark.png" alt="다크 테마의 게임패드 배열 선택과 키매핑" width="300"></td>
  </tr>
</table>

## 제보와 제안

실행 문제, 사용 중 불편한 점, 개선 아이디어는 [GitHub Issues](https://github.com/hun99999/wipi-x-releases/issues/new/choose)에 남겨 주세요. 기기 모델, Android 버전, 앱 버전, 게임·통신사와 재현 방법이 있으면 확인에 도움이 됩니다.

이슈는 공개됩니다. 개인정보, 게임 원본, 저장 파일이나 비공개 다운로드 링크는 첨부하지 마세요. 스크린샷을 첨부할 때는 게임 이름·아이콘·플레이 영역을 모자이크나 충분한 블러로 가려 주세요.

[문의 안내](SUPPORT.md) · [개인정보처리방침](https://wipix.valiostudio.com/privacy/) · [지원 이메일](mailto:wipix@valiostudio.com)

## English

WIPI-X is an independent-engine emulator for WIPI feature phone games on Android 8.0 or later. Import files you have the right to use. The app and its updates are distributed through Google Play.

Version 0.1.95 (build 95) is the closed Alpha test build. The build was submitted for closed testing in South Korea on December 4, 2026. At 13:03 KST that day, Play Console showed it was available to selected testers. The first wave covers six specific editions. Before updating, check your edition, save in the game, exit normally and export its save from the old app. Keep that backup with its matching game file. [First-wave editions and tested gameplay](https://wipix.valiostudio.com/en/#first-release) · [Testing instructions](docs/TESTING.md#english)

The new version includes six retro styles with matching keypad skins, five portrait and two landscape layouts, individually editable keys, gamepad presets for all 21 WIPI keys and pause, and separate keypad and in-game vibration controls. The images above show earlier test versions. [Release notes](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.95) · [Report a problem](https://github.com/hun99999/wipi-x-releases/issues/new/choose)
