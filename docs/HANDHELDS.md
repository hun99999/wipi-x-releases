# 핸드헬드 · 물리 컨트롤러 설정 가이드

[프로젝트 홈](../README.md) · [WIPI-X 소개](https://wipix.valiostudio.com/ko/about/) · [컨트롤러 리포트 남기기](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml)

WIPI-X 0.1.97는 스마트폰 터치 키패드뿐 아니라 Android 레트로 핸드헬드(RG Rotate, Retroid Pocket, AYN Odin 등)와 블루투스/USB 게임패드 플레이를 염두에 두고 설계했습니다.

## 1. 화면 키를 숨기는 `0%` 오버레이

키패드가 게임 화면을 가릴 때는 키를 숨겨도 같은 위치를 터치해 조작할 수 있습니다.

1. **설정 → 키패드 / 오버레이** 또는 일시정지 메뉴의 **키패드 편집**으로 이동합니다.
2. **오버레이 불투명도**를 **`0%`**로 설정합니다.
3. 0.1.97에서 `0%`는 가상 키를 숨깁니다. **화면 키 입력은 계속 동작**하므로 터치와 물리 버튼을 함께 사용할 수 있습니다. 0.1.95에서는 같은 설정이 화면 키 입력도 끕니다.
4. 가로 모드에서는 상단 상태 바와 하단 내비게이션 바가 자동으로 숨겨져 전체 화면으로 몰입할 수 있습니다.

## 2. WIPI 21키 + 일시정지 키매핑

피처폰 게임은 방향키(상/하/좌/우/확인), 소프트키(좌/우), 통화·취소·지우기, 숫자 `0~9`·`*`·`#`까지 총 **21개 키**를 사용합니다.

- **설정 → 게임패드 키매핑**에서 원하는 WIPI 키를 선택한 뒤 물리 버튼을 눌러 바로 연결할 수 있습니다.
- **일시정지(Pause) 단축키**도 물리 버튼(예: `Select`, `Start`, `L3`/`R3` 등)에 지정하면 터치 없이 메뉴를 열 수 있습니다.
- **공통 프리셋** 외에 **게임별 프리셋**을 따로 저장할 수 있어, 리듬 게임(리듬스타 3/6/9키), RPG(제노니아), 스포츠(프로야구·슈퍼사커)마다 손에 맞는 배열을 유지할 수 있습니다.

## 3. 6버튼 핸드헬드 (예: RG Rotate · Retroid Pocket Classic 등)

`A / B / X / Y / C / Z` 6개 전면 버튼을 갖춘 기기에서도 각 버튼이 독립 키로 인식되도록 처리했습니다.

- 전면 6버튼을 `확인(OK)` · `좌/우 소프트키` · `취소` · `단축 숫자키` 등에 자유롭게 배정할 수 있습니다.
- 1:1 정사각형 화면 기기에서도 UI와 키매핑 화면이 잘리지 않도록 전용 레이아웃으로 동작합니다.

## 4. 기기별 호환 제보

특정 게임패드나 핸드헬드에서 버튼이 중복 입력되거나 시스템 뒤로가기로 빠지는 증상이 있다면 [핸드헬드 · 컨트롤러 리포트](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml)로 알려 주세요.

---

## English

# Handheld & Physical Controller Guide

WIPI-X 0.1.97 is designed for both touchscreen phones and dedicated Android gaming handhelds (such as RG Rotate, Retroid Pocket, AYN Odin, and Bluetooth/USB controllers).

1. **0% Overlay Mode**: Set overlay opacity to `0%` in keypad settings or the in-game layout studio. In 0.1.97, on-screen keys become invisible and still accept touch alongside physical controls. In 0.1.95, the same setting also disables touch on those keys. Landscape mode automatically hides both status and navigation bars.
2. **Full 21-Key + Pause Mapping**: Open **Settings → Gamepad mapping** to bind any of the 21 WIPI keys and the Pause menu shortcut. Save a global default or customize per-game presets for rhythm, RPG, and sports games.
3. **6-Button & 1:1 Square Handhelds**: Dedicated 6-button (`A/B/X/Y/C/Z`) face layouts and 1:1 square displays are supported cleanly without unintended fallback navigation.
4. **Share Your Setup or Issues**: Report controller quirks or device-specific findings via the [Handheld & controller report template](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml).
