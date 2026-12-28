# 게임기와 패드 설정

[프로젝트 홈](../README.md) · [WIPI-X 소개](https://wipix.valiostudio.com/ko/about/) · [컨트롤러 리포트 남기기](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml)

[WIPI-X 1.0.0 (124)](https://github.com/hun99999/wipi-x-releases/releases/tag/v1.0.0)에서는 Android 휴대용 게임기의 물리 버튼이나 블루투스·USB 게임패드로 게임함을 탐색할 수 있습니다.

## 십자키로 게임 고르기

- 격자와 목록에서 십자키나 왼쪽 스틱을 움직이세요. 노란 모서리가 있는 파란 테두리가 현재 선택한 게임입니다. 금색 카트리지는 즐겨찾기를 뜻합니다. 화면을 터치한 뒤에는 방향키를 누르면 커서가 다시 나타납니다.
- **A**나 **확인**을 짧게 누르면 게임이 열리고 길게 누르면 옵션이 나옵니다. **일시정지 → 스크린샷**으로 찍은 사진은 **게임 정보 → 내가 찍은 사진첩**에서 좌우로 넘기고 **A**로 확대하거나 줄이세요.
- 연결된 게임패드가 모두 끊기면 게임이 일시정지됩니다. 화면 키패드로 이어서 플레이할 수 있습니다.

## 화면 키 숨기기

**설정 → 화면·키패드**에서 **오버레이 불투명도**를 `0%`로 낮추세요. 키가 보이지 않아도 원래 위치를 누르면 입력됩니다.

가로·세로 전체 화면에서는 상태 표시줄과 내비게이션 바가 자동으로 숨겨집니다. 정사각형 화면은 가로 배치를 사용합니다. **키패드 설정 → 터치 키 시험 → 키 위치 보기**에서 숨긴 키의 위치를 확인하세요.

## 피처폰 21키와 일시정지 키 매핑

피처폰의 방향키 4개와 확인, 좌우 메뉴, 통화와 취소, 숫자 `0~9`와 `*`·`#`를 합쳐 **21개 키**에 물리 버튼을 연결할 수 있습니다.

- **설정 → 키 매핑**에서 **전체 게임** 또는 **게임 선택**을 고르세요. **전체 키**에서 현재 연결을 확인한 뒤 바꿀 키를 고르세요. **키 지정**을 누르고 물리 버튼을 눌렀다 놓은 뒤 저장하세요. **키 테스트**에서 버튼을 누르면 연결된 게임 키가 바로 표시됩니다.
- **일시정지(Pause) 단축키**도 물리 버튼(예: `Select`, `Start`, `L3`/`R3` 등)에 지정하면 터치 없이 메뉴를 열 수 있습니다.
- 게임별로 다른 배열이 필요하면 **새 프리셋**을 만드세요. **초기화 → 공통 설정 따르기**를 고르면 이후 공통 설정 변경도 적용됩니다.

## 6버튼 레트로 게임기 (예: RG Rotate · Retroid Pocket Classic 등)

전면 버튼이 6개라면 **키 테스트**에서 `A / B / X / Y / C / Z`를 하나씩 눌러 서로 다른 키로 인식되는지 확인하세요.

- 전면 6버튼을 `확인(OK)` · `좌/우 소프트키` · `취소` · `단축 숫자키` 등에 자유롭게 배정할 수 있습니다.
- 정사각형 기기에서는 2G 피처폰 메뉴의 가상 키패드가 자동으로 숨겨집니다.

## 외부 런처에서 게임 열기

Daijishō, ES-DE, Beacon, Pegasus를 설정하기 전에 게임을 WIPI-X에 추가하고 한 번 실행하세요. 런처에서 등록된 게임의 SHA-256 ID를 전달하거나 읽기 권한이 있는 32 MiB 이하의 `content://` 문서를 전달하면 게임함에서 일치하는 게임을 찾습니다. 이미 실행 중인 게임은 교체하지 않습니다. 런처별 실제 실행은 아직 확인하지 않았습니다.

`.jad`와 `.jar`를 함께 가져온 게임은 두 파일을 묶은 ZIP을 기준으로 등록됩니다. 이 경우 `.jar` 하나만 지정하면 일치하지 않으므로 게임함에서 실행하세요.

## 기기별 호환 제보

특정 게임패드나 레트로 게임기에서 버튼이 중복 입력되거나 시스템 뒤로가기로 빠지는 증상이 있다면 [레트로 게임기 · 컨트롤러 리포트](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml)로 알려 주세요.

---

## English

### Retro console and controller setup

In [WIPI-X 1.0.0 (124)](https://github.com/hun99999/wipi-x-releases/releases/tag/v1.0.0), use the D-pad or left stick to move the library cursor in Grid or List view. The blue outline with yellow corners marks your selection. A gold cartridge marks a favorite. After touching the screen, press a direction to bring the cursor back.

Press **A** or **OK** to play or hold it for options. Choose **Screenshot** in the pause menu, then open **Game details → My screenshots** to see the photo. Press left or right to browse and **A** to zoom in or out. If the last controller disconnects, the game pauses and you can switch to touch controls.

1. Fullscreen hides the system bars in portrait and landscape. Square screens use the landscape layout. Set overlay opacity to `0%` in **Settings → Screen & keypad** to hide the keys. They still respond to touch. Use **Keypad settings → Touch test → Show keys** to see their positions.
2. Open **Settings → Key mapping** and choose **All games** or **Choose game**. Check assignments under **All keys**. Assign a button to a phone key or Pause, save, then press it in **Test keys** to see the result.
3. For a six-button controller, press each face button (`A/B/X/Y/C/Z`) in **Test keys** and check for distinct inputs. The 2G menu hides the virtual keypad on square screens.
4. If a button triggers two actions or exits the game unexpectedly, [report a controller issue](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml).

### External launchers

Add the game to WIPI-X and run it once before setting up Daijishō, ES-DE, Beacon or Pegasus. A launcher can pass the registered game’s SHA-256 ID or a readable `content://` document up to 32 MiB. WIPI-X looks for a match in your library and leaves any active session alone. Launches from the individual apps have yet to be verified.

If you imported a `.jad` and `.jar` together, WIPI-X identifies the pair by the ZIP it creates. The standalone `.jar` won’t match. Start that game from the library.
