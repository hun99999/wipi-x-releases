<p align="center">
  <img src="assets/wipi-x.png" alt="WIPI-X" width="96" height="96">
</p>

# WIPI-X

**한국어** · [English](docs/readme/en.md) · [日本語](docs/readme/ja.md) · [简体中文](docs/readme/zh-CN.md) · [繁體中文](docs/readme/zh-TW.md)

**피처폰에서 하던 게임을 Android에서 다시 즐기세요.**

WIPI-X는 Valio Studio가 만든 독립 에뮬레이터입니다. 한국 피처폰의 KTF·LGT·SKT 게임과 자바 게임(J2ME MIDP)을 스마트폰, 태블릿, 안드로이드 게임기에서 실행합니다. 게임과 저장 파일은 기기 안에서 처리합니다. 계정과 광고가 없으며 게임 파일은 포함하지 않습니다.

[Google Play에서 설치·업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [정식 버전 0.1.123](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.123) · [변경 내역](docs/UPDATES.md) · [호환성 안내](docs/COMPATIBILITY.md)

| 기본 게임함 | 2G 피처폰 메뉴 | 통신사 게임함 |
|:---:|:---:|:---:|
| ![기본 게임함](assets/screenshots/v123-ds.png) | ![2G 피처폰 메뉴](assets/screenshots/v123-menu.png) | ![통신사 게임함](assets/screenshots/v123-entry.png) |

_0.1.123의 한국어 화면을 정사각형 기기에서 촬영했습니다._

## 첫 게임을 여는 방법

1. Android 8.0 이상 기기에 사용할 권한이 있는 `.zip`, `.jar` 또는 `.wipix` 파일을 준비하세요. 한 게임이 담긴 ZIP은 압축을 풀지 마세요.
2. 빈 게임함에서 **파일 넣기**를 누르세요. 게임이 이미 있다면 **추가**에서 파일이나 폴더를 고를 수 있습니다.
3. 게임함에서 게임을 누르면 바로 실행됩니다. 자세한 정보는 게임을 길게 눌러 **게임 정보**에서 확인하세요. 같은 제목도 통신사와 판본에 따라 동작이 다릅니다. 원하는 게임이 보이지 않으면 상단 필터를 **전체**로 바꿔 보세요.

[처음 사용하기](docs/GETTING_STARTED.md) · [게임 카탈로그](https://wipix.valiostudio.com/ko/games/) · [레트로북 공략](https://retrobook.valiostudio.com/) · [기존 테스터 안내](docs/TESTING.md)

## 내 기기에 맞게 조작하기

- **피처폰 메뉴로 바꾸기**
  **설정 → 앱 외관 → 2G 피처폰 화면**에서 6가지 테마와 3가지 통신사 게임함 중 골라 보세요. DS Lite·DSi 화면으로 돌아갈 수도 있습니다.
- **게임 화면을 넓히기**
  피처폰에서 숫자키를 접거나, 일시정지 메뉴에서 2G 상태바를 숨기세요. 정사각형 게임기에서는 피처폰 메뉴의 가상 키패드가 자동으로 숨겨집니다.
- **화면 속 키 옮기기**
  **설정 → 화면·키패드**에서 세로·가로 배치, 키 크기와 위치를 조절하세요. 불투명도가 0%여도 터치는 작동합니다.
- **물리 버튼 연결하기**
  **설정 → 키 매핑**에서 게임패드나 키보드의 버튼을 연결하세요. 모든 게임에 쓰는 설정과 게임별 설정을 나눌 수 있습니다. [게임기·컨트롤러 안내](docs/HANDHELDS.md)

키패드 터치 진동과 게임에서 발생하는 진동은 **설정 → 키 피드백·게임 진동**에서 따로 조절할 수 있습니다.

## 진행 기록 지키기

게임 안에서 먼저 저장한 뒤 정상 종료하세요. **업데이트할 때는 앱을 삭제하지 말고** Google Play에서 그대로 업데이트하세요. 기기를 바꾸기 전에는 게임을 길게 눌러 `.wipixsave` 백업을 내보내고 원래 게임 파일과 함께 보관하세요. 설정에서 자동 백업 폴더를 지정할 수도 있습니다. 가상 번호를 쓰는 KTF 게임의 새 백업은 0.1.122 이상에서 복원하세요.

## 막히는 곳이 있다면

- **첫 실행 후 게임이 닫힐 때** 게임에서 단말기를 재시작하라고 안내한 뒤 닫히면 게임함에서 같은 게임을 한 번 더 열어 보세요.
- **접속 화면에서 멈출 때** 일부 게임은 운영이 끝난 서버를 기다립니다. ‘오프라인 통신 모의’를 켠 상태라면 게임을 종료하고 게임함에서 길게 눌러 **이번만 통신 모의 끄고 실행**을 선택하세요. 원래 서버의 인증, 구매, 추가 다운로드가 필수인 게임은 진행이 제한될 수 있습니다.
- **버튼이 다르게 동작할 때** 키 매핑에서 **키 테스트**로 실제 버튼을 확인하세요. 게임별로 다른 설정이 적용됐는지도 확인하세요.
- **문제를 제보할 때** 기기 모델, Android·WIPI-X 버전, 게임 판본과 재현 순서를 알려 주세요. 공개 글에는 개인정보, 원본, 저장 파일, 비공개 링크를 올리지 마세요. 스크린샷에서 게임 이름과 아이콘, 플레이 화면을 가려 주세요.

[실행 오류](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [버튼·기기 문제](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [게임 요청·투표](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [기타 문의](SUPPORT.md)

공식 설치와 업데이트는 Google Play에서만 제공합니다. 이 저장소의 [릴리스](https://github.com/hun99999/wipi-x-releases/releases)는 앱의 업데이트 안내에도 사용됩니다. 지원 ABI는 `arm64-v8a`, `armeabi-v7a`, `x86_64`입니다.

[공식 홈페이지](https://wipix.valiostudio.com/) · [WIPI-X 소개](https://wipix.valiostudio.com/ko/about/) · [개인정보처리방침](https://wipix.valiostudio.com/privacy/) · [지원 이메일](mailto:wipix@valiostudio.com)
