# 핸드헬드 · 물리 컨트롤러 설정 가이드

[프로젝트 홈](../README.md) · [WIPI-X 소개](https://wipix.valiostudio.com/ko/about/) · [컨트롤러 리포트 남기기](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml)

WIPI-X 0.1.95는 스마트폰 터치 키패드뿐 아니라 Android 레트로 핸드헬드(RG Rotate, Retroid Pocket, AYN Odin 등)와 블루투스/USB 게임패드 플레이를 염두에 두고 설계했습니다.

## 1. 물리 버튼 전용 `0%` 오버레이 모드

핸드헬드나 외장 게임패드만 사용할 때는 화면 위 가상 키패드를 완전히 끌 수 있습니다.

1. **설정 → 키패드 / 오버레이** 또는 일시정지 메뉴의 **키패드 편집**으로 이동합니다.
2. **오버레이 불투명도**를 **`0%`**로 설정합니다.
3. `0%` 상태에서는 가상 키패드가 화면에서 완전히 숨겨지며, **화면 터치에 의한 키 오입력도 함께 비활성화**됩니다.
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

WIPI-X 0.1.95 is designed for both touchscreen phones and dedicated Android gaming handhelds (such as RG Rotate, Retroid Pocket, AYN Odin, and Bluetooth/USB controllers).

1. **0% Overlay Mode**: Set overlay opacity to `0%` in keypad settings or the in-game layout studio. On-screen keys become invisible and touch input on those keys is disabled to prevent accidental taps while using physical controls. Landscape mode automatically hides both status and navigation bars.
2. **Full 21-Key + Pause Mapping**: Open **Settings → Gamepad mapping** to bind any of the 21 WIPI keys and the Pause menu shortcut. Save a global default or customize per-game presets for rhythm, RPG, and sports games.
3. **6-Button & 1:1 Square Handhelds**: Dedicated 6-button (`A/B/X/Y/C/Z`) face layouts and 1:1 square displays are supported cleanly without unintended fallback navigation.
4. **Share Your Setup or Issues**: Report controller quirks or device-specific findings via the [Handheld & controller report template](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml).
