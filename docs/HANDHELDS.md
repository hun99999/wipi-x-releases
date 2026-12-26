# 레트로 게임기 · 물리 컨트롤러 설정 가이드

[프로젝트 홈](../README.md) · [WIPI-X 소개](https://wipix.valiostudio.com/ko/about/) · [컨트롤러 리포트 남기기](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml)

WIPI-X는 스마트폰 터치 키패드뿐 아니라 Android 레트로 게임기(RG Rotate, Retroid Pocket, AYN Odin 등)와 블루투스/USB 게임패드 플레이를 염두에 두고 설계했습니다.

## 1. 화면 키를 숨기는 `0%` 오버레이

키패드가 게임 화면을 가릴 때는 키를 숨겨도 같은 위치를 터치해 조작할 수 있습니다.

1. **설정 → 화면·키패드**로 이동합니다.
2. **오버레이 불투명도**를 **`0%`**로 설정합니다.
3. 불투명도 `0%`는 가상 키를 숨기지만 **화면 키 입력은 계속 동작**하므로 터치와 물리 버튼을 함께 사용할 수 있습니다.
4. 가로 모드에서는 상단 상태 바와 하단 내비게이션 바가 자동으로 숨겨져 전체 화면으로 몰입할 수 있습니다.

## 2. 피처폰 21키 + 일시정지 키매핑

피처폰의 방향키 4개와 확인, 좌우 메뉴, 통화와 취소, 숫자 `0~9`와 `*`·`#`를 합쳐 **21개 키**에 물리 버튼을 연결할 수 있습니다.

- **설정 → 키 매핑**에서 **키 테스트**를 눌러 현재 연결을 확인하세요. 바꿀 피처폰 키를 고르고 물리 버튼을 누른 뒤 두 키가 맞는지 확인하고 저장하세요.
- **일시정지(Pause) 단축키**도 물리 버튼(예: `Select`, `Start`, `L3`/`R3` 등)에 지정하면 터치 없이 메뉴를 열 수 있습니다.
- **공통 프리셋** 외에 **게임별 프리셋**을 따로 저장할 수 있어, 리듬 게임(리듬스타 3/6/9키), RPG(제노니아), 스포츠(프로야구·슈퍼사커)마다 손에 맞는 배열을 유지할 수 있습니다.

## 3. 6버튼 레트로 게임기 (예: RG Rotate · Retroid Pocket Classic 등)

전면 버튼이 6개라면 **키 테스트**에서 `A / B / X / Y / C / Z`를 하나씩 눌러 서로 다른 키로 인식되는지 확인하세요.

- 전면 6버튼을 `확인(OK)` · `좌/우 소프트키` · `취소` · `단축 숫자키` 등에 자유롭게 배정할 수 있습니다.
- 정사각형 기기에서는 2G 피처폰 메뉴의 가상 키패드가 자동으로 숨겨집니다.

## 4. 기기별 호환 제보

특정 게임패드나 레트로 게임기에서 버튼이 중복 입력되거나 시스템 뒤로가기로 빠지는 증상이 있다면 [레트로 게임기 · 컨트롤러 리포트](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml)로 알려 주세요.

---

## English

### Retro console and controller setup

You can use the touchscreen and physical controls together. Connect a USB or Bluetooth controller or use the buttons on your Android retro console.

1. Open **Settings → Screen & keypad** and set overlay opacity to `0%` to hide the keys. You can still tap them in the same positions.
2. Open **Settings → Key mapping → Test keys** to check each button. Choose a phone key or Pause, press the controller button, check the pairing and save. You can use a shared preset or customize a single game.
3. For a six-button controller, press each face button (`A/B/X/Y/C/Z`) in **Test keys** and check for distinct inputs. The 2G menu hides the virtual keypad on square screens.
4. If a button triggers two actions or exits the game unexpectedly, [report a controller issue](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml).
