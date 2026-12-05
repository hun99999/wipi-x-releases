<p align="center">
  <img src="assets/wipi-x.png" alt="WIPI-X" width="144" height="144">
</p>

# WIPI-X

**그 시절 피처폰 게임을, 오늘의 Android에서.**

WIPI-X는 KTF·LGT WIPI 피처폰 게임 파일을 Android에서 실행하는 독립 엔진 오프라인 에뮬레이터입니다. Valio Studio가 개발하고 있으며, Android 8.0 이상(64비트 `arm64-v8a` · 32비트 `armeabi-v7a` · `x86_64`)에서 게임 파일과 저장 데이터를 기기 안에서만 처리합니다.

[WIPI-X 소개](https://wipix.valiostudio.com/ko/about/) · [공식 홈페이지](https://wipix.valiostudio.com/) · [게임 카탈로그](https://wipix.valiostudio.com/ko/games/) · [게임 공략 (레트로북)](https://retrobook.valiostudio.com/) · [핸드헬드 가이드](docs/HANDHELDS.md) · [릴리즈 노트](https://github.com/hun99999/wipi-x-releases/releases) · [문제 제보 · 게임 요청](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

---

## 현재 상태 · WIPI-X 0.1.97 (빌드 97)

- **첫 정식 출시 · 2026년 12월 6일 오전 7시 16분 (한국 시간) 심사 요청 완료 · Google Play 검토 중 · 스토어 제공 대기**. 대상은 Google Play가 제공하는 모든 국가와 지역입니다. [0.1.97 릴리즈 노트](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.97)

- **Google Play 비공개 테스트 Alpha 제공 중** — 2026년 12월 4일(한국 시간) 빌드 95를 대한민국 비공개 테스트 심사에 제출했으며, 같은 날 **오후 1시 3분** Play Console에서 선택한 테스터에게 제공 중임을 확인했습니다. ([WIPI-X 0.1.95 릴리즈 노트](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.95) · [테스트 참여 안내](docs/TESTING.md) · [홈페이지 출시 안내](https://wipix.valiostudio.com/ko/download/))
- 공식 설치 및 업데이트는 **Google Play 전용**입니다.
- 0.1.97은 기존 6종과 새로 확인한 7종을 합쳐 **총 13개 판본**을 지원합니다. [추가 7종과 실기 확인 범위](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.97) 구판에서 지원하던 일부 판본은 새 엔진에서 순차적으로 재검증하고 있습니다. [1차 지원 목록과 검증 범위](https://wipix.valiostudio.com/ko/#first-release) · [구판 호환성 기록](docs/COMPATIBILITY.md)

> **구판 테스트 앱을 사용 중이셨다면**
> 업데이트 전에 게임 안에서 저장을 마치고 정상 종료한 뒤, 라이브러리에서 게임 카드를 길게 눌러 **저장 파일 내보내기**로 백업해 두세요. 새 버전이 Google Play에 표시되면 기존 앱을 삭제하지 않고 덮어써 업데이트하세요. [처음 사용하기](docs/GETTING_STARTED.md) · [기존 테스터 안내](docs/TESTING.md)

---

## WIPI-X 0.1.95 실제 화면

실제 Android 스마트폰과 1:1 핸드헬드 기기에서 촬영한 0.1.95 화면입니다. 저작권 보호를 위해 플레이 영역은 모자이크 처리했습니다.

<p align="center">
  <img src="assets/screenshots/v95-gameplay-mosaic.png" alt="모자이크 처리된 WIPI-X 0.1.95 세로 플레이 화면" width="210">
  <img src="assets/screenshots/v95-dslite-home.png" alt="레트로 픽셀 테마 WIPI-X 게임함" width="210">
  <img src="assets/screenshots/v95-anycall-dark.png" alt="메탈 슬라이더 다크 테마 화면" width="210">
</p>

<table>
  <tr>
    <th>3종 하드웨어 테마 · 6가지 스킨</th>
    <th>키패드 개별 편집 스튜디오</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/v95-themes-appui.png" alt="WIPI-X 3종 테마와 6가지 색상 선택 화면" width="260"></td>
    <td align="center"><img src="assets/screenshots/v95-keypad-studio.png" alt="WIPI-X 키패드 위치와 크기 개별 편집 화면" width="260"></td>
  </tr>
  <tr>
    <th>6버튼 물리 컨트롤러 키매핑</th>
    <th>1:1 정사각형 핸드헬드 최적화</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/v95-key-mapping-6btn.png" alt="6버튼 물리 컨트롤러 키매핑 화면" width="260"></td>
    <td align="center"><img src="assets/screenshots/v95-handheld-square.png" alt="1:1 정사각형 핸드헬드에서 실행된 WIPI-X" width="260"></td>
  </tr>
</table>

### 주요 기능

- **3종 하드웨어 테마 · 6가지 컬러**: 레트로 픽셀, 메탈 슬라이더, 파스텔 폴더 테마마다 라이트·다크 컬러와 전용 키패드 스킨을 제공합니다.
- **세로 5종 · 가로 2종 키패드 & 개별 편집**: 키마다 위치·크기(60~180%)·표시 여부를 조절하고, 자동 숨김 전체화면으로 쾌적하게 플레이합니다.
- **오버레이 0% 모드 & 6버튼 핸드헬드 매핑**: 0.1.97에서는 오버레이 불투명도를 `0%`로 설정해도 키가 있던 위치를 눌러 입력할 수 있습니다. WIPI 21키 + 일시정지를 공통 또는 게임별 프리셋으로 저장합니다. ([핸드헬드 설정 가이드](docs/HANDHELDS.md))
- **독립 진동 설정**: 키패드 터치 진동(약함·보통·강함)과 원작 게임 자체의 진동을 따로 제어합니다.
- **100% 오프라인 · 무광고 · 무계정**: 앱에는 상용 게임 파일이 포함되지 않으며, 적법하게 보유한 개별 게임 ZIP을 기기 안에서만 실행합니다.

---

## 이 저장소 활용 안내

이 공개 저장소는 **APK/AAB 파일 배포 창고가 아니라**, 정식 출시 이후에도 계속 운영되는 **WIPI-X 공식 지원·업데이트 허브**입니다.

1. **인앱 업데이트 피드 ([Releases](https://github.com/hun99999/wipi-x-releases/releases))**: 앱이 이 저장소의 공개 릴리즈 정보를 확인해 Google Play 새 버전을 안내합니다. 바이너리는 첨부하지 않습니다. ([버전별 변경 안내](docs/UPDATES.md))
2. **2차·3차 호환 게임 요청 & 👍 투표 ([게임 요청하기](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml))**: 다음 호환성 검증에서 보고 싶은 게임이 있다면 이슈를 남기거나 기존 요청에 👍 반응을 눌러 주세요. 수요가 많은 게임부터 우선 검토합니다.
3. **실행 오류 제보 ([버그 제보하기](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml))**: 기기 모델, Android 버전, WIPI-X 버전, 게임·통신사 판본과 재현 순서를 남겨 주세요.
4. **핸드헬드 · 컨트롤러 리포트 ([기기 리포트](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml))**: RG Rotate, Retroid Pocket, Odin, 블루투스 패드 등 기기별 키매핑 경험이나 버튼 인식 문제를 공유해 주세요.

> **공개 이슈 주의사항**: 이슈는 모두 공개됩니다. 개인정보, 게임 원본 파일, 저장 파일, 비공개 다운로드 링크는 절대 첨부하지 마세요. 스크린샷을 올릴 때는 게임 이름·아이콘·플레이 화면을 모자이크나 블러로 가려 주세요.

[문의 안내](SUPPORT.md) · [개인정보처리방침](https://wipix.valiostudio.com/privacy/) · [지원 이메일](mailto:wipix@valiostudio.com)

---

## English

**Classic WIPI feature-phone games on modern Android.**

WIPI-X is an independent-engine, offline WIPI feature-phone game emulator developed by Valio Studio for Android 8.0+ (`arm64-v8a`, `armeabi-v7a`, `x86_64`). No commercial game files are bundled—import single-game ZIP packages you lawfully possess. Official installs and updates are distributed exclusively through Google Play.

- **First production release · Submitted for production review on December 6, 2026 at 07:16 KST · Under Google Play review · Awaiting store availability**. Version 0.1.97 (build 97) targets all countries and regions available on Google Play. It supports 13 editions, including seven additions. [0.1.97 release notes](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.97)
- **Closed Alpha**: Version **0.1.95 (build 95)** was submitted for closed Alpha testing in South Korea on December 4, 2026, and Play Console confirmed availability for selected testers at **13:03 KST** the same day. The first-wave compatibility lineup covers six verified editions. ([About WIPI-X](https://wipix.valiostudio.com/en/about/) · [Testing instructions](docs/TESTING.md#english) · [Release status](https://wipix.valiostudio.com/en/download/) · [First-wave editions](https://wipix.valiostudio.com/en/#first-release))
- **Highlights**: Three hardware themes (six color styles with matching keypad skins), five portrait and two landscape layouts, per-key position/scale editing (60–180%), an invisible keypad that still accepts touch at `0%` opacity in 0.1.97, full 21-key + pause gamepad/6-button handheld presets, and separate keypad vs. in-game vibration controls.
- **How this repository is used**:
  1. **In-app update feed** via [GitHub Releases](https://github.com/hun99999/wipi-x-releases/releases) (release notes & tags only—no APK/AAB attachments).
  2. **Next-wave game compatibility requests & 👍 voting** via [Issues](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml).
  3. **Bug reports** and **handheld/controller guides** ([docs/HANDHELDS.md](docs/HANDHELDS.md#english) · [Report an issue](https://github.com/hun99999/wipi-x-releases/issues/new/choose)).

Do not upload personal data, copyrighted game files, saves, or private download links to public issues. Always mosaic or blur game titles, icons, and gameplay in attached screenshots.
