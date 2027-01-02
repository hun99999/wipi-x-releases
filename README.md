# WIPI-X

**한국어** · [English](docs/readme/en.md) · [日本語](docs/readme/ja.md) · [简体中文](docs/readme/zh-CN.md) · [繁體中文](docs/readme/zh-TW.md)

### 안드로이드에서 즐기는 한국 피처폰 게임 에뮬레이터

WIPI-X로 KTF·LGT·SKT용 WIPI·SKVM 게임과 자바 게임(J2ME MIDP)을 실행할 수 있습니다. 합법적으로 보유한 게임 파일을 추가하고 터치 키패드나 게임패드로 오프라인에서 플레이하세요. 앱에는 게임이 포함되지 않습니다.

[**Google Play에서 설치**](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [1.0.5 (129) 출시 노트](https://github.com/hun99999/wipi-x-releases/releases/tag/v1.0.5) · [공식 홈페이지](https://wipix.valiostudio.com/) · [호환성 안내](docs/COMPATIBILITY.md) · [게임 카탈로그](https://wipix.valiostudio.com/ko/games/)

| 정식판과 실행 환경 | 런타임 | 화면 |
| :---: | :---: | :---: |
| **1.0.5 (129)** · Android 8.0+<br>arm64-v8a · armeabi-v7a · x86_64 | WIPI Clet · Jlet<br>SKVM · J2ME | DS Lite · DSi<br>2G 피처폰 |

<p align="center">
  <img src="assets/screenshots/library-recent.png" width="32%" alt="최근 게임 아래에 카트리지 네 개가 놓인 게임함">
  <img src="assets/screenshots/playing.png" width="32%" alt="숲길에서 편지를 모으는 게임 화면과 분홍색 터치 키패드">
  <img src="assets/screenshots/sky.png" width="32%" alt="FLY 스카이의 돌고래 배경, 마름모꼴 4방향 키와 둥근 OK 키">
</p>

## 설치 및 배포

| 배포처 | 버전 | Android 및 지원 ABI | 설치 |
| --- | --- | --- | --- |
| Google Play | 1.0.5 (129) | Android 8.0 이상 · `arm64-v8a` · `armeabi-v7a` · `x86_64` | [설치·업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) |

스마트폰, 태블릿, 휴대용 게임기에서 사용할 수 있습니다. 저장 데이터를 유지하려면 앱을 삭제하지 말고 Google Play에서 바로 업데이트하세요.

[변경 내역](docs/UPDATES.md) · [기존 테스터 안내](docs/TESTING.md) · [처음 사용하기](docs/GETTING_STARTED.md)

## 게임함과 보관 관리

**파일 넣기**에서 파일을 고르거나 **게임 추가**에서 폴더째 가져오세요. WIPI-X가 파일 내용을 보고 실행 형식을 판별합니다.

| 게임 파일 | 가져오는 방법 |
| --- | --- |
| `.zip` · `.jar` · `.wipix` | 게임 하나가 든 ZIP은 풀지 마세요. JAR 하나만 있어도 열 수 있습니다. |
| `.jad` + `.jar` | 같은 저장소의 한 폴더에서 판본이 맞는 두 파일을 함께 선택하세요. |
| `.kdf` · `.lgt` · `.kwf` | 파일을 직접 선택하세요. 확장자가 바뀐 파일도 내용을 검사합니다. |

재압축했거나 리소스를 수정한 게임, ZIP으로 두 번 감싼 게임, CP949 한글 폴더명·`%XX` JAD와 ZIP64/v45 헤더를 인식합니다. 게임함에 미확인으로 남은 KTF·LGT 판본은 자동으로 다시 검사합니다. 가져오지 못하면 암호화, 파일 손상, 여러 게임이 든 ZIP, 묶음 용량 초과 등 원인을 알려 줍니다.

- **최근 게임**에는 마지막으로 플레이한 장면이 표시됩니다. 격자나 목록에서 제목을 검색하고 **KTF · LGT · SKT · J2ME · WIPI**로 좁히세요. 게임을 누르면 실행되고 길게 누르면 즐겨찾기에 추가하거나 **게임 정보**를 열 수 있습니다.
- **플레이 시간**에서 날짜를 누르면 **그날 뭐 했지**가 열립니다. 달력에서 하루를 골라 게임별 플레이 시간을 확인하세요. 게임함에 남아 있는 게임은 기록을 눌러 게임 정보로 돌아갈 수 있습니다.
- **게임 정보 → 내가 찍은 사진첩**에서 화살표로 사진을 넘기고 사진을 눌러 확대하거나 줄이세요. 무손실 PNG 원본은 Android 10 이상에서 `Pictures/WIPI-X/`에, 이전 버전에서 앱 전용 Pictures 폴더에 저장됩니다.
- **게임 정보 → 게임 저장 백업**에서 `.wipixsave`를 내보내거나 같은 판본에 복원하세요. 기기를 바꿀 때는 원래 게임 파일도 함께 옮기세요.
- **설정 → 게임 저장 자동 백업**에서 Android 폴더 선택기(SAF)로 기기나 SD 카드의 폴더를 지정하세요. 게임을 정상 종료하면 변경된 저장 데이터만 백업합니다.
- **게임 정보 → SHA-256 포함 진단 복사**를 한 번 누르면 게임 파일을 보내지 않고 판본을 알려 줄 수 있습니다.

<p align="center">
  <img src="assets/screenshots/game-detail.png" width="32%" alt="게임 정보에서 여는 저장 백업, 사진첩과 플레이 시간">
  <img src="assets/screenshots/photo-album.png" width="32%" alt="내가 찍은 사진첩에서 연 노을 속 비행 장면">
  <img src="assets/screenshots/pause-unified.png" width="32%" alt="빠른 조작·키패드·더보기 3탭 일시정지 메뉴와 상단 계속하기 버튼">
</p>

태블릿에서는 왼쪽에 최근 게임이, 오른쪽에 게임 목록이 보입니다. 게임을 멈추면 양옆 키 사이에 일시정지 메뉴가 열립니다.

<p align="center">
  <img src="assets/screenshots/tb-library-recent.png" width="48%" alt="태블릿의 최근 게임과 게임 목록">
  <img src="assets/screenshots/tb-pause-unified.png" width="48%" alt="태블릿의 일시정지 메뉴와 양옆 키">
</p>

## 2G 피처폰 모드

**설정 → 앱 외관 → 2G 피처폰**을 선택하세요. 같은 메뉴에서 언제든 DS Lite·DSi 화면으로 돌아갈 수 있습니다.

| 기능 | 사용법 |
| --- | --- |
| 테마 6종 | FLY 스카이 · WYON 롤리팝 · Anyplay 블랙GUI<br>Anyplay 컬러 · WYON 초콜릿 · FEVER 클래식<br>**키패드 스킨**을 **자동**으로 두면 휴대폰 테마에 맞춰 키 모양도 바뀝니다. |
| 포털 3종 | WATE (wPlayon) · magic (w) · ez-X (OX)<br>**게임함 테마**는 따로 고를 수 있고 세 포털 모두 같은 게임 목록을 보여 줍니다. |
| 단축키 | 부팅 화면과 포털을 차례로 거쳐 키패드만으로 게임을 엽니다.<br>대기화면에서 ↑는 메뉴, ←는 받은 쪽지함, →는 게임함, ↓는 플레이 시간을 엽니다.<br>게임함에서는 `1–9`로 화면에 보이는 해당 번호의 게임을 바로 실행합니다. |
| 키패드 | **키패드 접기**를 누르면 목록이 길어집니다.<br>화면이 1:1인 휴대용 게임기에서는 메뉴를 열 때 키패드가 자동으로 숨겨집니다. |
| 대기화면 | **대기화면 내 한 줄**에 짧은 메모를 적거나 D-Day를 정해 남은 날짜를 표시하세요. |
| 쪽지함 | **받은 쪽지함**에서 새 업데이트 안내를 실시간으로 확인하고 여러 줄 본문으로 오프라인에서도 읽을 수 있습니다. |
| 2G 상태바 | 게임 중 KTF 신호와 배터리 표시를 동기화합니다.<br>자동 베젤, 상단 20px에 겹쳐 표시, 숨김 중에서 고르세요. |

**게임 검색 → 자음 숫자 찾기**에서 ‘달빛’의 초성 ㄷ과 ㅂ에 해당하는 천지인 숫자 `67`을 누르세요. 영문 GAME은 `4263`입니다. **결과 보기 → 게임함 옵션**에서 게임을 실행하거나 사진첩을 열 수 있습니다.

<p align="center">
  <img src="assets/screenshots/2g-wate-gamebox.png" width="32%" alt="WATE 게임함과 통신사 필터">
  <img src="assets/screenshots/2g-dial-find.png" width="32%" alt="천지인 자음 숫자 찾기에서 67로 좁힌 결과">
  <img src="assets/screenshots/2g-options-album.png" width="32%" alt="게임함 옵션의 사진첩과 SHA-256 포함 진단 복사">
</p>

<p align="center">
  <img src="assets/screenshots/2g-menu.png" width="32%" alt="2G 피처폰 3x3 메뉴에서 WIPI 게임함을 선택한 화면">
  <img src="assets/screenshots/2g-inbox-list.png" width="32%" alt="업데이트 소식이 쌓인 2G 받은 쪽지함 목록">
  <img src="assets/screenshots/2g-inbox-multiline.png" width="32%" alt="2G 받은 쪽지함에서 여러 줄 본문으로 업데이트 내역을 읽는 화면">
</p>

### 휴대폰 테마

<p align="center">
  <img src="assets/screenshots/sky.png" width="32%" alt="FLY 스카이의 돌고래 배경, 마름모꼴 4방향 키와 둥근 OK 키">
  <img src="assets/screenshots/lollipop.png" width="32%" alt="WYON 롤리팝의 벚꽃과 진주색 키">
  <img src="assets/screenshots/black-gui.png" width="32%" alt="Anyplay 블랙GUI의 행성과 각진 방향키">
</p>

<p align="center">
  <img src="assets/screenshots/color.png" width="32%" alt="Anyplay 컬러의 바닷가 풍차">
  <img src="assets/screenshots/chocolate.png" width="32%" alt="WYON 초콜릿의 야경과 붉은 방향키">
  <img src="assets/screenshots/classic.png" width="32%" alt="FEVER 클래식의 석양과 복엽기">
</p>

## 조작, 화면 및 표시 설정

### 전체 화면과 화면 필터 (LCD 셰이더)

- **전체 화면**에서는 가로·세로 모두 상태 표시줄과 내비게이션 바가 자동으로 숨겨집니다. Android 15~17에서는 카메라 컷아웃 주변에 베젤을 둡니다.
- **설정 → 화면·터치 키패드 → 화면 필터 (LCD 셰이더)** 또는 **일시정지 → 화면 필터**에서 8종 필터 중 하나를 고르거나 바로 순환할 수 있습니다. 윗줄 왼쪽부터 **선명한 픽셀**, **픽셀 격자**, **STN 클래식**, 아랫줄 왼쪽부터 **TFT RGB 서브픽셀 (LCD3x)**, **스캔라인**, **흑백 도트 매트릭스 (DMG)** 순입니다. 선택 화면에서는 **부드러운 화면**과 **레트로 백라이트 LCD**도 함께 미리 보고 적용할 수 있습니다.

<p align="center">
  <img src="assets/screenshots/filter-sharp.png" width="32%" alt="선명한 픽셀로 표시한 숲길">
  <img src="assets/screenshots/filter-dotgrid.png" width="32%" alt="픽셀 격자를 적용한 숲길">
  <img src="assets/screenshots/filter-stn.png" width="32%" alt="STN 클래식으로 표시한 숲길">
</p>

<p align="center">
  <img src="assets/screenshots/filter-tftrgb.png" width="32%" alt="TFT RGB 서브픽셀 (LCD3x)을 적용한 숲길">
  <img src="assets/screenshots/filter-scanlines.png" width="32%" alt="스캔라인을 적용한 숲길">
  <img src="assets/screenshots/filter-dmg.png" width="32%" alt="흑백 도트 매트릭스 (DMG)를 적용한 숲길">
</p>

<p align="center">
  <img src="assets/screenshots/lcd-filter-picker.png" width="32%" alt="8종 화면 필터 (LCD 셰이더) 미리보기와 선택 목록">
  <img src="assets/screenshots/filter-backlit.png" width="32%" alt="레트로 백라이트 LCD를 적용한 숲길">
  <img src="assets/screenshots/pause-unified.png" width="32%" alt="배속, 게임 소리 음소거, 화면 배율, 화면 필터가 정리된 3탭 일시정지 메뉴">
</p>

### 일시정지, 배속과 터치 키패드

- **일시정지** 메뉴는 **빠른 조작 · 키패드 · 더보기** 3개 탭으로 나뉘며 상단 **계속하기**로 언제든 게임에 돌아갑니다. **빠른 조작**에서 **배속 · 1×**, **게임 소리** 음소거(다른 음악 앱과 동시 재생 가능), **화면 배율**(화면에 맞춤 · 세로 꽉 채우기 · 정수 배율), **화면 필터**를 바로 바꿀 수 있고, **더보기**에서 **스크린샷**과 **사진첩**을 엽니다.
- **세로 키패드**는 기본 · 분할 · 큰 숫자 · 숫자만 · 겹침 중에서 고르세요. **설정 → 화면·키패드 → 키 위치와 크기**에서 버튼을 옮기거나 크기를 바꾸면 가로와 세로 배치가 따로 저장됩니다.
- **가로 화면**에서는 **키패드** 탭이나 **설정 → 화면·키패드**에서 양옆 키패드 크기를 `50%–130%`로 세밀하게 줄이거나 키울 수 있고, **세로 꽉 채우기**로 위아래 여백 없이 화면을 채울 수 있습니다. 키를 양옆에 두거나 화면 위에 겹치고 진동 세기와 불투명도를 조절할 수 있습니다. 불투명도 `0%`에서도 원래 자리를 누르면 입력됩니다.

### 한글 입력과 가상 통신

- **한글 입력**이 필요한 KTF·LGT·SKT·WIPI Java·J2ME 게임에서는 시스템 키보드(IME)와 천지인 키패드를 전환할 수 있습니다.
- **일시정지 → 가상 통신 → 이번만 켜기**를 선택하면 다음 연결 요청부터 기기 안에서 응답합니다. 한 번이라도 켠 회차에는 폴더 자동 백업을 건너뜁니다. 게임 안에서 저장한 뒤 직접 백업할 수 있습니다.

### 물리 버튼과 휴대용 게임기

**설정 → 키 매핑**에서 **전체 게임** 또는 **게임 선택**으로 적용 범위를 정하세요. **전체 키**에는 숨긴 키와 일시정지를 포함해 각 키에 연결된 패드 버튼과 키보드 키가 실시간으로 표시됩니다.

<p align="center">
  <img src="assets/screenshots/pause-unified.png" width="32%" alt="빠른 조작·키패드·더보기 3탭 일시정지 메뉴와 상단 계속하기 버튼">
  <img src="assets/screenshots/virtual-network.png" width="32%" alt="이번 실행에만 가상 통신을 켜는 확인 창">
  <img src="assets/screenshots/all-keys-guide.png" width="32%" alt="전체 키 목록에서 A 버튼, 십자키 가운데, Enter가 연결된 확인 키를 선택한 모습">
</p>

숫자 **5**를 고르고 **키 지정**을 누른 뒤 패드의 **X**를 눌렀다 놓으세요. 저장한 뒤 **키 테스트**에서 **X**를 다시 누르면 **버튼 X → 숫자 5**가 표시됩니다.

<p align="center">
  <img src="assets/screenshots/map-five.png" width="32%" alt="휴대폰 키패드에서 숫자 5 선택">
  <img src="assets/screenshots/assign-x.png" width="32%" alt="저장 전 버튼 X를 좌메뉴에서 숫자 5로 바꾸는 화면">
  <img src="assets/screenshots/test-x.png" width="32%" alt="키 테스트에서 버튼 X를 누르면 게임 키에 숫자 5가 표시되는 모습">
</p>

<details>
<summary>프리셋을 다시 쓰거나 공통 설정으로 돌아가기</summary>

**새 프리셋**으로 현재 키 배치를 복사해 다른 게임에도 쓰세요. **초기화 → 공통 설정 따르기**를 선택하면 이후 공통 설정 변경도 적용됩니다.

<p align="center">
  <img src="assets/screenshots/choose-game.png" width="32%" alt="게임별로 지정한 프리셋과 공통 설정을 따르는 게임">
  <img src="assets/screenshots/presets.png" width="32%" alt="공통 설정 따르기와 기본 프리셋 목록">
  <img src="assets/screenshots/reset.png" width="32%" alt="공통 설정, 생성 시점, 표준 키 중 복원 대상 선택">
</p>

**공통으로 적용**은 게임별 지정을 유지합니다. 개별 지정까지 해제하려면 해당 항목을 체크하고 **모든 게임에 적용**에서 대상 수를 확인하세요. 저장한 프리셋은 남습니다.

<p align="center">
  <img src="assets/screenshots/common.png" width="32%" alt="게임별 설정을 유지하고 공통으로만 적용">
  <img src="assets/screenshots/apply-all.png" width="32%" alt="게임별 지정 1개를 포함해 모든 게임에 적용">
  <img src="assets/screenshots/confirm-all.png" width="32%" alt="개별 지정을 해제하기 전에 프리셋 보존 안내">
</p>

</details>

- **게임함**에서 십자키나 왼쪽 스틱으로 파란 테두리를 옮기세요. **A**를 짧게 누르면 실행하고 길게 누르면 옵션을 엽니다. 사진첩에서는 좌우로 사진을 넘기고 **A**로 확대하거나 줄입니다.
- **마지막 게임패드가 연결 해제되면** 게임이 일시정지됩니다. 화면 키패드로 이어서 플레이할 수 있습니다.

<p align="center">
  <img src="assets/screenshots/rg-dpad-cursor.png" width="32%" alt="격자에서 금색 즐겨찾기 카트리지를 둘러싼 선택 커서">
  <img src="assets/screenshots/rg-list-cursor.png" width="32%" alt="십자키로 선택한 목록의 두 번째 게임">
  <img src="assets/screenshots/rg-photo-album.png" width="32%" alt="휴대용 게임기 사진첩의 이전 사진과 다음 사진 버튼">
</p>

**키패드 설정 → 터치 키 시험 → 키 위치 보기**에서 투명하게 만든 키의 위치를 확인하세요.

<p align="center">
  <img src="assets/screenshots/hidden.png" width="48%" alt="정사각형 기기에서 양옆 키를 숨긴 채 터치 키 시험">
  <img src="assets/screenshots/reveal.png" width="48%" alt="키 위치 보기로 양옆 키 확인">
</p>

**Daijishō · ES-DE · Beacon · Pegasus** 같은 외부 런처를 설정하기 전에 WIPI-X 게임함에서 게임을 한 번 실행하세요. 런처별 실행은 아직 확인되지 않았습니다. [휴대용 게임기와 컨트롤러 설정](docs/HANDHELDS.md)

## 지원 플랫폼 및 런타임

| 플랫폼 | 지원 범위 |
| --- | --- |
| Android 8.0 이상 | `arm64-v8a` · `armeabi-v7a` · `x86_64` |
| KTF WIPI | 네이티브 Clet과 WIPI Java Jlet. 0.1.122부터 새로 시작한 게임에는 가상 휴대전화 번호를 제공합니다. |
| LGT WIPI | 네이티브 Clet과 WIPI Java Jlet. 게임에 딸린 리소스는 읽기 전용으로 열어 저장 데이터와 분리합니다. |
| SKT | SKVM · WIPI Java 실행 환경 |
| J2ME MIDP 1.0 / 2.0 | `.jar` 단독 또는 `.jad` + `.jar` 한 쌍 |
| 3D 그래픽 | JSR-184 M3G · Mascot Capsule v3 |
| 오디오 | SMAF (MMF) · WAV / ADPCM · SMF MIDI · Tone |

### 주요 구분 및 제한 사항

- 같은 제목이라도 **통신사와 판본**에 따라 다르게 동작할 수 있습니다. SHA-256으로 판본을 구분하세요. OMA DRM과 통신사 인증서·가입자 인증 검사는 그대로 적용됩니다.
- **향후 지원 대상**인 SKT WIPI 네이티브 Clet(1.x 또는 2.0), SKT GVM / GNEX와 KTF BREW(2.0)는 현재 실행할 수 없습니다.
- 진행 상황은 **게임 안에서 저장**하세요. WIPI-X 1.0에는 빠른 저장이 없습니다. `.wipixsave`로 백업·복원하거나 SAF 폴더 자동 백업을 사용하세요. 가상 번호를 쓰는 KTF 백업은 0.1.122 이상에서 복원하세요.

[판본별 호환성](docs/COMPATIBILITY.md) · [게임 카탈로그](https://wipix.valiostudio.com/ko/games/)

## 기기별 실행 화면

<table>
  <tr>
    <td align="center">
      <img src="assets/screenshots/play-wide.png" width="48%" alt="가로 화면에서 게임 양옆에 배치한 반투명 키">
      <img src="assets/screenshots/wide-assign.png" width="48%" alt="가로 화면에서 이 게임에만 X 버튼을 숫자 5로 지정하는 확인 창"><br>
      <b>가로 화면 · 양옆 키와 게임별 버튼 지정</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="assets/screenshots/rg-library-recent.png" width="32%" alt="정사각형 화면의 최근 게임과 게임함">
      <img src="assets/screenshots/rg-play-dotgrid.png" width="32%" alt="휴대용 게임기에서 픽셀 격자를 적용한 바닷속 장면">
      <img src="assets/screenshots/rg-pause-unified.png" width="32%" alt="양옆 키 사이에 열린 휴대용 게임기의 일시정지 메뉴"><br>
      <b>1:1 휴대용 게임기 · 최근 게임, 픽셀 격자와 일시정지</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="assets/screenshots/tb-library-recent.png" width="48%" alt="태블릿의 최근 게임과 게임 목록">
      <img src="assets/screenshots/tb-pause-unified.png" width="48%" alt="태블릿의 일시정지 메뉴와 양옆 키"><br>
      <b>태블릿 · 게임함과 일시정지</b>
    </td>
  </tr>
</table>

화면 속 게임은 시연용으로 직접 만든 예제이며 앱에 포함되지 않습니다.

## 시작하기

1. Android 8.0 이상 기기에 [Google Play에서 WIPI-X를 설치하세요](https://play.google.com/store/apps/details?id=com.valiostudio.wipix).
2. **파일 넣기**에서 `.zip`, `.jar`, `.jad` + `.jar`, `.wipix`, `.kdf`, `.lgt`, `.kwf` 중 보유한 파일을 선택하세요.
3. 게임을 열고 키패드, LCD 필터와 게임패드를 설정하세요. 피처폰 메뉴를 쓰려면 **설정 → 앱 외관 → 2G 피처폰**을 선택하세요.
4. 게임 안에서 저장하고 종료하세요. `.wipixsave`를 내보내거나 **게임 저장 자동 백업**에서 백업할 폴더를 정하세요.

[처음 사용하기](docs/GETTING_STARTED.md) · [호환성 안내](docs/COMPATIBILITY.md) · [게임기와 패드 설정](docs/HANDHELDS.md) · [레트로북 공략](https://retrobook.valiostudio.com/)

## 문제 해결 및 제보

- **첫 실행에서 휴대폰을 다시 시작하라는 안내 뒤에 게임이 닫히면** 게임함에서 같은 게임을 한 번 더 여세요.
- **통신 오류로 막히면** 일시정지 메뉴에서 가상 통신을 이번만 켜고 다시 시도하세요. 재시도가 없는 게임은 실행 전에 **게임 정보 → 이번만 가상 통신 켜기**를 선택하세요. 로그인·결제·순위 등록·다운로드에는 원래 서버가 필요합니다.
- 판본을 알려 주려면 **게임 정보**나 2G **게임함 옵션**에서 **SHA-256 포함 진단 복사**를 누르세요. 공개하기 전에 복사한 내용을 확인하세요.

기기 모델, Android와 WIPI-X 버전, 게임 이름과 통신사·판본, 재현 순서, 기대한 동작과 실제 결과를 적어 주세요. 제보는 공개됩니다. 개인정보, 게임 원본, 저장 파일은 올리지 말고 화면 속 게임 이름·아이콘·플레이 장면은 가려 주세요.

[실행 오류](https://github.com/hun99999/wipi-x-releases/issues/new?template=bug_report.yml) · [버튼·기기 문제](https://github.com/hun99999/wipi-x-releases/issues/new?template=controller_report.yml) · [게임 요청·투표](https://github.com/hun99999/wipi-x-releases/issues/new?template=game_request.yml) · [기타 문의](SUPPORT.md)

[변경 내역](docs/UPDATES.md) · [기존 테스터 안내](docs/TESTING.md) · [WIPI-X 소개](https://wipix.valiostudio.com/ko/about/) · [공식 홈페이지](https://wipix.valiostudio.com/) · [개인정보처리방침](https://wipix.valiostudio.com/privacy/) · [지원 이메일](mailto:wipix@valiostudio.com)
