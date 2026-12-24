<p align="center">
  <img src="assets/wipi-x.png" alt="WIPI-X" width="144" height="144">
</p>

# WIPI-X

**그 시절 피처폰 게임을, 오늘의 안드로이드에서.**

WIPI-X는 KTF·LGT·SKT 피처폰 게임과 자바(J2ME) 게임을 Android에서 실행하는 독립 엔진 에뮬레이터입니다. Valio Studio가 개발하고 있으며, Android 8.0 이상(`arm64-v8a` · `armeabi-v7a` · `x86_64`) 스마트폰, 태블릿, 레트로 게임기에서 게임 파일과 저장 데이터를 기기 안에서만 처리합니다.

[WIPI-X 소개](https://wipix.valiostudio.com/ko/about/) · [공식 홈페이지](https://wipix.valiostudio.com/) · [피처폰 게임 찾기](https://wipix.valiostudio.com/ko/games/) · [게임 공략 (레트로북)](https://retrobook.valiostudio.com/) · [레트로 게임기·컨트롤러 가이드](docs/HANDHELDS.md) · [릴리즈 노트](https://github.com/hun99999/wipi-x-releases/releases) · [문제 제보 · 게임 요청](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

---

## WIPI-X 0.1.120 제공 중

- [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)에서 **WIPI-X 0.1.120(빌드 120)**를 설치하거나 업데이트할 수 있습니다. [0.1.120 릴리즈 노트](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.120) · [실기 확인 목록](https://wipix.valiostudio.com/ko/games/?release=first) · [호환성 안내](docs/COMPATIBILITY.md)
- [영웅서기 1](https://wipix.valiostudio.com/ko/games/heroes-lore-1/#results-120)에서 캐릭터 선택 후 로딩과 맵 이동 시간이 짧아졌습니다. [테일즈위버 루시안칼츠편](https://wipix.valiostudio.com/ko/games/talesweaver-lucian-kaltz/#results-120) 일부 LGT판의 실행 오류를 고치고 [슈퍼액션히어로 3](https://wipix.valiostudio.com/ko/games/super-action-hero-3/#results-120)의 전투 중 끊김을 줄였습니다.
- 기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.
- 공식 설치 및 업데이트는 **Google Play 전용**입니다.

> **구판 테스트 앱을 사용 중이셨다면**
> 업데이트 전에 게임 안에서 저장을 마치고 정상 종료한 뒤, 게임함에서 게임 카드를 길게 눌러 **저장 파일 내보내기**로 백업해 두세요. 새 버전이 Google Play에 표시되면 기존 앱을 삭제하지 않고 덮어써 업데이트하세요. [처음 사용하기](docs/GETTING_STARTED.md) · [기존 테스터 안내](docs/TESTING.md)

---

## 주요 기능

- **폭넓은 피처폰 게임 지원**: KTF·LGT·SKT 피처폰(WIPI·SKVM)과 자바(J2ME MIDP) 게임 파일(`.zip`, `.jar`, `.wipix`)을 기기 안에서 바로 실행합니다.
- **테마와 키패드 스킨**: 레트로 픽셀, 메탈 슬라이더, 파스텔 폴더 테마와 라이트·다크 컬러, 전용 키패드 스킨을 고를 수 있습니다.
- **키패드 개별 편집**: 세로·가로 배치를 바꾸고 키마다 위치·크기·표시 여부와 불투명도를 조절할 수 있습니다. 불투명도 `0%`에서도 터치 입력이 유지됩니다.
- **게임패드·레트로 게임기 매핑**: 블루투스·USB 게임패드, 6버튼 레트로 게임기, 물리 QWERTY 키보드에 방향키·숫자키·일시정지 메뉴를 공통 또는 게임별 프리셋으로 연결할 수 있습니다. ([레트로 게임기·컨트롤러 가이드](docs/HANDHELDS.md))
- **독립 진동 설정과 저장 백업**: 키패드 터치 진동과 원작 게임 진동을 따로 조절하고, 게임별 진행 기록을 `.wipixsave` 파일로 내보내거나 복원할 수 있습니다.
- **계정·광고 없음**: 앱에는 상용 게임 파일이 포함되지 않으며, 적법하게 보유한 게임 파일을 기기 안에서만 실행합니다.

---

## 이 저장소 활용 안내

이 공개 저장소는 **APK/AAB 파일 배포 창고가 아니라**, 정식 출시 이후에도 계속 운영되는 **WIPI-X 공식 지원·업데이트 허브**입니다.

1. **인앱 업데이트 피드 ([Releases](https://github.com/hun99999/wipi-x-releases/releases))**: 앱이 이 저장소의 공개 릴리즈 정보를 확인해 Google Play 새 버전을 안내합니다. 바이너리는 첨부하지 않습니다. ([버전별 변경 안내](docs/UPDATES.md))
2. **호환 게임 요청 & 👍 투표 ([게임 요청하기](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml))**: 확인이나 개선이 필요한 게임이 있다면 이슈를 남기거나 기존 요청에 👍 반응을 눌러 주세요.
3. **실행 오류 제보 ([버그 제보하기](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml))**: 기기 모델, Android 버전, WIPI-X 버전, 게임·통신사(또는 J2ME) 판본과 재현 순서를 남겨 주세요.
4. **레트로 게임기 · 컨트롤러 리포트 ([기기 리포트](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml))**: RG Rotate, Retroid Pocket, Odin, 블루투스 패드 등 기기별 키매핑 경험이나 버튼 인식 문제를 공유해 주세요.

> **공개 이슈 주의사항**: 이슈는 모두 공개됩니다. 개인정보, 게임 원본 파일, 저장 파일, 비공개 다운로드 링크는 절대 첨부하지 마세요. 스크린샷을 올릴 때는 게임 이름·아이콘·플레이 화면을 모자이크나 블러로 가려 주세요.

[문의 안내](SUPPORT.md) · [개인정보처리방침](https://wipix.valiostudio.com/privacy/) · [지원 이메일](mailto:wipix@valiostudio.com)

---

## English

**Classic Korean feature phone and J2ME games on modern Android.**

WIPI-X is an independent-engine, offline emulator developed by Valio Studio for Android 8.0+ (`arm64-v8a`, `armeabi-v7a`, `x86_64`). It runs Korean feature phone games (KTF, LGT, SKT) and J2ME (MIDP) games on phones, tablets, and Android retro consoles. No commercial game files are bundled—import single-game `.zip`, `.jar`, or `.wipix` files you lawfully possess. Official installs and updates are distributed exclusively through Google Play.

- [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) offers [0.1.120 (build 120)](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.120). [Heroes Lore 1](https://wipix.valiostudio.com/en/games/heroes-lore-1/#results-120) loads faster after character selection and between maps. This update fixes startup issues in some LGT editions of [TalesWeaver: Lucian Kaltz](https://wipix.valiostudio.com/en/games/talesweaver-lucian-kaltz/#results-120) and reduces long combat pauses in [Super Action Hero 3](https://wipix.valiostudio.com/en/games/super-action-hero-3/#results-120). Update without uninstalling to keep your saves.
- **Highlights**: Hardware themes in light and dark styles, editable portrait and landscape keypads (with touch kept active at `0%` opacity), Bluetooth/USB gamepad and 6-button retro console presets, separate keypad vs. in-game vibration controls, and `.wipixsave` save export/restore.
- **How this repository is used**:
  1. **In-app update feed** via [GitHub Releases](https://github.com/hun99999/wipi-x-releases/releases) (release notes and tags only—no APK/AAB attachments).
  2. **Game compatibility requests & 👍 voting** via [Issues](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml).
  3. **Bug reports** and **retro console/controller guides** ([docs/HANDHELDS.md](docs/HANDHELDS.md#english) · [Report an issue](https://github.com/hun99999/wipi-x-releases/issues/new/choose)).

Do not upload personal data, copyrighted game files, saves, or private download links to public issues. Always mosaic or blur game titles, icons, and gameplay in attached screenshots.
