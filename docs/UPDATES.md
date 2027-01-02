# WIPI-X 변경 안내

[프로젝트 홈](../README.md) · [테스트 참여 안내](TESTING.md) · [버전별 GitHub 릴리즈](https://github.com/hun99999/wipi-x-releases/releases)

Google Play에서 정식 제공을 확인한 뒤 새 버전의 변경사항을 공개합니다. 알파·베타 기록도 정식 출시 후 계속 보존합니다.

## WIPI-X 1.0.5 — KTF·LGT·JVM 표준 호환성 대폭 확장, 3D·그래픽·오디오 성능 개선과 배속 음향 안정화

### 한국어

Google Play 정식 배포 · 1.0.5 (129) · 정식 제공 확인일 2027-01-02

- **KTF·LGT·JVM·미디어 표준 API 대폭 확장**: KTF Clet·Jlet, LGT Clet·Jlet·Go 실행 경로, JVM·MIDP·MMAPI·M3G 및 미디어 디코더 전반의 미구현 표준 호출과 경계 동작(773건 구현·35건 보강)을 전수 정비해 더 많은 게임이 중후반까지 안정적으로 진행되도록 개선했습니다.
- **배속 단음 끊김·입력 해제 급발진 해소**: 1.5배·2배속 재생 시 짧은 효과음이 끊기던 문제와 입력 해제 직후 게스트 시각이 한 번에 밀려나던 급발진 현상을 KTF·LGT·JVM 전 경로에서 해소하고, 동기 저장 중 JVM 오디오 버퍼 여유를 보강했습니다.
- **소프트웨어 3D·투명 블릿·ARM 실행·오디오 탐색 최적화**: 소프트웨어 3D 선형/최근접 필터링과 투명 알파 블릿, ARM64 읽기 페이지 매핑, KTF WAVE 프레임 탐색 속도를 최적화해 프레임 안정성과 반응성을 높였습니다.
- **구버전 저장·CP949 경로·진단 정밀화**: 1.0.0~1.0.4 기존 저장 호환성, CP949/UTF-8 한글 경로 대조, 개인정보 노출 없는 오류 진단 정보를 한층 정교하게 다듬었습니다.

기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

### English

Google Play production · 1.0.5 (129) · Availability confirmed 2027-01-02 KST

- **Broader KTF, LGT, JVM & media standard API coverage**: Audited and implemented hundreds of missing standard calls and boundary behaviors across KTF Clet/Jlet, LGT Clet/Jlet/Go, JVM/MIDP/MMAPI/M3G, and media decoders for more reliable gameplay.
- **Zero-dropout scaled audio & smoother post-input pacing**: Fixed short sound dropouts at 1.5x/2x speed and post-input catch-up bursts across all engines, and added extra JVM audio headroom during synchronous saves.
- **Software 3D, alpha blitting, ARM & audio seeking speedups**: Optimized software 3D texturing, alpha blits, ARM64 read-page mapping, and direct KTF WAVE frame seeking.
- **Legacy save, CP949 path & diagnostic polish**: Verified backward compatibility across 1.0.0–1.0.4 saves, tightened CP949/UTF-8 path matching, and refined privacy-safe diagnostics.

To keep your saves, update through Google Play without uninstalling the app.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

## WIPI-X 1.0.4 — 오디오 공존·연타 페이싱 안정화, 키패드 축소·세로 꽉 채우기와 표준 API 대폭 확장

### 한국어

Google Play 정식 배포 · 1.0.4 (128) · 정식 제공 확인일 2027-01-01

- **오디오 공존 및 게임 소리 음소거**: 강제 오디오 포커스 점유를 제거해 유튜브 뮤직 등 다른 음악 앱과 동시에 재생할 수 있으며, 일시정지 메뉴에서 게임 소리만 독립적으로 켜고 끌 수 있습니다(배속 음소거와 분리).
- **연타 끊김 및 연타 종료 직후 빨리감기 개선**: LGT·KTF·JVM 전반의 오디오 틈 무중단 브리징과 입력 해제 시 부드러운 시계 복구로 연속 공격 구간의 끊김·언더런과 직후 급발진 현상을 해소했습니다.
- **가로 키패드 50%–130% 세밀 축소·세로 꽉 채우기·메뉴 정돈**: 가로 양옆 키패드 크기 하한을 50%까지 넓혀 중앙 게임 화면을 더 크게 확보했고, 화면 배율 3종(화면에 맞춤 · 세로 꽉 채우기 · 정수 배율)을 상단 설정과 일시정지 메뉴로 승격했으며, 일시정지 3탭(빠른 조작 · 키패드 · 더보기)·설정 4카드·화면/키패드 3카드로 메뉴 구조를 깔끔하게 정돈했습니다.
- **선제 차단 제거 및 표준 API 대폭 확장**: 암호화 DRM이 아닌 패키지의 선제 실행 차단을 없애고 개조 ZIP 호환성을 높였으며, 짜요짜요 타이쿤 3(KTF) 화면 클립 복원·리듬스타 행성치유 프리징 해소·테일즈위버 날짜/오디오/보스전·이터니티 인트로를 포함한 KTF·LGT·JVM(MIDP/WIPI-Java/MMAPI/Nokia UI) 표준 API 호환성을 대폭 보강했습니다.

기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

### English

Google Play production · 1.0.4 (128) · Availability confirmed 2027-01-01 KST

- **Audio coexistence & in-game mute toggle**: Removed exclusive audio-focus capture so external music apps such as YouTube Music keep playing alongside games, and added an independent game-sound mute toggle in the Pause menu.
- **Smoother rapid-attack audio & pacing**: Added seamless audio gap bridging and smooth post-input clock recovery across LGT, KTF, and JVM to eliminate rapid-attack audio stutter and post-burst catch-up speedups.
- **50%–130% side keypad scaling, Fill Vertical & cleaner menus**: Lowered landscape side keypad scale down to 50% for a larger center display, promoted Fit / Fill Vertical / Integer scaling to top-level display settings and Pause, and reorganized Pause (3 tabs), Settings (4 cards), and Display/Keypad (3 cards).
- **Zero preemptive launch blocks & broader standard APIs**: Opened non-DRM package launches, improved repacked ZIP compatibility, and expanded standard KTF, LGT, and JVM (MIDP/WIPI-Java/MMAPI/Nokia UI) API coverage including clip-reset and freeze fixes.

To keep your saves, update through Google Play without uninstalling the app.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

## WIPI-X 1.0.3 — 8종 화면 필터(LCD 셰이더)·2G 받은 쪽지함 개편과 호환성·성능 고도화

### 한국어

Google Play 정식 배포 · 1.0.3 (127) · 정식 제공 확인일 2026-12-29

- 화면 필터(LCD 셰이더)를 기존 4종에서 8종(선명한 픽셀 · 부드러운 화면 · 픽셀 격자 · STN 클래식 · TFT RGB 서브픽셀(LCD3x) · 스캔라인 · 레트로 백라이트 LCD · 흑백 도트 매트릭스(DMG))으로 확대하고, 일시정지 메뉴에 빠른 배속·필터 순환·사진첩 바로가기를 추가했습니다.
- 2G 받은 쪽지함에서 80바이트 과도 분할을 없애 여러 줄로 편하게 읽을 수 있도록 개편하고, 2G 실시간 업데이트 팝업·새 디자인의 업데이트 안내 카드·공식 Google Play 앱 내 별점 평가를 추가했습니다.
- M3G 3D 스키닝과 LGT Session v2 고속 경로(재압축 LGT Clet 포함), CP949 `%XX` JAD, KTF 저장·오디오 안정성, `Hashtable` 호환성을 전반적으로 고도화하고 비DRM 3개 판본(엘즈웨어 · 내이름은 김삼순 · 훼미리마트 타이쿤) 실행 제한을 해제했습니다.

기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

### English

Google Play production · 1.0.3 (127) · Availability confirmed 2026-12-29 KST

- Expanded Display filter (LCD shader) from 4 to 8 modes (Sharp pixels, Smooth, Pixel grid, Classic STN, TFT RGB subpixel (LCD3x), Scanlines, Retro backlit LCD, Mono dot matrix (DMG)) and added Pause quick-speed, filter cycling, and Photo album shortcuts.
- Rebuilt the 2G inbox for comfortable multi-line reading without 80-byte fragmentation, added live 2G update prompts, redesigned the update card, and integrated official Google Play In-App Review.
- Improved M3G 3D skinning, LGT Session v2 fast path (including repacked LGT Clets), CP949 `%XX` JAD parsing, KTF save/audio stability, and `Hashtable` compatibility, and unlocked 3 non-DRM editions while preserving DRM and carrier-certificate checks.

To keep your saves, update through Google Play without uninstalling the app.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

## WIPI-X 1.0.2 — 재압축·단독 JAR·이중 ZIP 범용 호환성 강화와 상세 오류 안내

### 한국어

Google Play 정식 배포 · 1.0.2 (126) · 정식 제공 확인일 2026-12-29

- 재압축·리소스 수정 게임, 단독 `.jar`, 이중 `.zip` 외피, CP949 한글 폴더 포장, ZIP64/v45 헤더, 확장자가 바뀐 직접 선택 파일까지 폭넓게 인식하고 실행하도록 가져오기 호환성을 대폭 강화했습니다.
- 이전 버전에서 보관함에 미확인으로 남았던 KTF·LGT 게임도 자동으로 다시 검사해 실행할 수 있도록 개선했습니다.
- 암호화·손상·다중 게임·래퍼 추가 파일·묶음 용량 한도 등 불러오기 실패 원인을 구체적으로 안내합니다. 기존 세이브 파일과 통신사 인증 보호 정책은 그대로 유지됩니다.

기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

### English

Google Play production · 1.0.2 (126) · Availability confirmed 2026-12-29 KST

- Broadened archive compatibility for repacked and resource-modified games, standalone `.jar` files, double-wrapped `.zip` archives, CP949 Korean folders, ZIP64/v45 headers, and directly selected files with renamed extensions.
- Automatically re-verifies previously unclassified KTF and LGT packages already in your library.
- Added clearer import failure diagnostics (encrypted archives, damaged files, multiple games, batch limits) while preserving existing save files and carrier-certificate protections.

To keep your saves, update through Google Play without uninstalling the app.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

## WIPI-X 1.0.1 — 제노니아 등 LGT 이어하기·로딩 멈춤 긴급 수정과 오디오·프레임 안정화

### 한국어

Google Play 정식 배포 · 1.0.1 (125) · 정식 제공 확인일 2026-12-28

- 제노니아 1·2·3을 포함한 일부 LGT 게임에서 이어하기 또는 로딩 중 화면이 멈추던 1.0.0 회귀 오류를 수정했습니다. 기존 세이브 파일은 손상되지 않았으며 업데이트 후 그대로 이어할 수 있습니다.
- 고부하 게임의 오디오 끊김(언더런)과 저사양 기기 프레임 저하를 개선했습니다.
- ZooTycoon2(240×320) 실행 지원을 추가했습니다.

기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

### English

Google Play production · 1.0.1 (125) · Availability confirmed 2026-12-28 KST

- Fixed a 1.0.0 regression that caused loading or continue-save freezes in Zenonia 1–3 and other LGT titles. Existing save files remain intact and resume normally after updating.
- Improved audio stability (eliminating underruns) and frame pacing on heavy titles and low-end devices.
- Enabled support for ZooTycoon2 (240×320).

To keep your saves, update through Google Play without uninstalling the app.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

## WIPI-X 1.0.0 — 전체 화면·2G 피처폰 전면 개편과 사진첩·휴대용 게임기 조작

### 한국어

Google Play 정식 배포 · 1.0.0 (124) · 정식 제공 확인일 2026-12-28

- 가로·세로 전체 화면(상태 표시줄·내비게이션 바 자동 숨김)과 Android 15~17 카메라 컷아웃 베젤 대응을 적용했습니다.
- 2G 피처폰 화면을 전면 개편했습니다. 부팅·포털 단계 연출, 키패드 단독 조작, 자음 숫자 찾기, 대기화면 내 한 줄, 80바이트 받은 쪽지함(업데이트 새로고침·오프라인 열람)을 지원합니다. 기존 DS Lite·DSi 화면도 그대로 사용할 수 있습니다.
- 내가 찍은 사진첩(원본 PNG·돋보기 확대), 날짜별 플레이 기록, 키 매핑 실시간 패드 안내, 휴대용 레트로 게임기 십자키 보관함 커서, 외부 런처(Daijishō·ES-DE·Beacon·Pegasus) 실행을 추가했습니다.
- 천지인 등 한글 입력, KTF·LGT `.jad`+`.jar` 판본 인식, 짧은 효과음 재생 안정성, 문제 제보용 SHA-256 포함 진단 복사를 개선했습니다.

기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

### English

Google Play production · 1.0.0 (124) · Availability confirmed 2026-12-28 KST

- Added portrait and landscape fullscreen (auto-hiding status and navigation bars) with Android 15–17 cutout bezel handling.
- Rebuilt the optional 2G feature-phone UI with stepped startup/portal screens, full keypad-only navigation, consonant digit search, an idle-screen note, and an offline 80-byte release-notes inbox. The default DS Lite / DSi layouts remain unchanged.
- Added Photo Album (raw PNG with zoom), daily play log, live gamepad key-mapping guide, handheld D-pad library cursor, and external launcher integration (Daijishō, ES-DE, Beacon, Pegasus).
- Improved Korean text input, KTF/LGT `.jad`+`.jar` edition handling, short audio playback stability, and SHA-256 diagnostic copy.

To keep your saves, update through Google Play without uninstalling the app.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

## WIPI-X 0.1.123 — 2G 피처폰 테마·포털 게임함과 KTF 상태바 동기화

### 한국어

Google Play 정식 배포 · 0.1.123 (123) · 정식 제공 확인일 2026-12-26

- 설정 → 앱 외관에서 선택할 수 있는 2G 피처폰 화면을 추가했습니다. 기본 DS Lite·DSi 화면은 그대로 유지되며 메뉴에서 언제든 복귀할 수 있습니다.
- 6가지 제조사 테마와 3대 포털 게임함, 키패드 펼침·접힘 리플로우, 1:1 레트로 게임기 가상 키패드 자동 숨김을 지원합니다.
- 2G 화면에서 게임을 실행할 때 상단 2G 상태바(KTF 신호·배터리 동기화)를 자동 베젤, 20px 덮어쓰기, 숨김 중 고를 수 있습니다.

기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

### English

Google Play production · 0.1.123 (123) · Availability confirmed 2026-12-26 KST

- Added an optional 2G feature-phone UI under Settings → App appearance. The default DS Lite / DSi home stays unchanged and you can switch back anytime.
- Includes 6 manufacturer themes, 3 carrier-style game portals, keypad fold/expand reflow, and automatic virtual keypad hiding on 1:1 handhelds.
- In-game 2G status bar with KTF signal and battery sync offers Auto bezel, 20px overlay, or Off modes.

To keep your saves, update through Google Play without uninstalling the app.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

## WIPI-X 0.1.122 — KTF 가상 번호 지원과 기존 저장 호환

### 한국어

Google Play 정식 배포 · 0.1.122 (122) · 정식 제공 확인일 2026-12-25

- 새로 시작하는 KTF 게임에 가상 번호를 제공합니다. 실제 휴대전화 번호는 읽지 않습니다.
- 기존 저장 데이터나 이전 백업을 불러오면 게임이 이전과 같은 번호 정보를 받습니다.
- 가상 번호가 적용된 새 KTF 백업은 0.1.122 이상에서 복원하세요.

기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

### English

Google Play production · 0.1.122 (122) · Availability confirmed 2026-12-25 KST

- New KTF games receive a virtual number. WIPI-X does not read your real phone number.
- Existing saves and older backups keep the same phone number information the game received before.
- Restore new KTF backups that use a virtual number with version 0.1.122 or later.

To keep your saves, update through Google Play without uninstalling the app.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

## WIPI-X 0.1.121 — 테일즈위버 루시안칼츠편 실행 오류 수정과 로딩 단축

### 한국어

Google Play 정식 배포 · 0.1.121 (121) · 정식 제공 확인일 2026-12-24

- 테일즈위버 루시안칼츠편(LGT)의 일부 판본에서 첫 화면이 뜨기 전에 게임이 종료되던 문제를 수정했습니다.
- 게임 시작과 새 게임을 불러올 때의 대기 시간을 줄였습니다.
- 도입 장면에서 화면이 오래 멈추는 현상을 줄였습니다.

기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

### English

Google Play production · 0.1.121 (121) · Availability confirmed 2026-12-24 KST

- Fixed a crash before the first screen appeared in some LGT editions of TalesWeaver: Lucian Kaltz.
- Reduced wait times when launching the game and starting a new adventure.
- Reduced long pauses during the opening scene.

To keep your saves, update through Google Play without uninstalling the app.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

## WIPI-X 0.1.120 — 영웅서기 1 로딩 단축과 테일즈위버 실행 오류 수정

### 한국어

Google Play 정식 배포 · 0.1.120 (120) · 정식 제공 확인일 2026-12-24

- 영웅서기 1에서 캐릭터를 선택한 뒤 게임을 불러오는 시간과 맵 이동 시 대기 시간을 줄였습니다.
- 테일즈위버 루시안칼츠편(LGT) 일부 판본에서 첫 화면이 뜨지 않거나 처음 키를 누르면 게임이 종료되던 문제를 수정했습니다.
- 슈퍼액션히어로 3에서 전투 중 화면이 오래 멈추는 현상을 줄였습니다.

기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

### English

Google Play production · 0.1.120 (120) · Availability confirmed 2026-12-24 KST

- Reduced loading times after character selection and between maps in Heroes Lore 1.
- Fixed a startup freeze and a crash on the first key press in some LGT editions of TalesWeaver: Lucian Kaltz.
- Reduced long pauses during combat in Super Action Hero 3.

To keep your saves, update through Google Play without uninstalling the app.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

## WIPI-X 0.1.119 — 2010프로야구 저장 호환성과 게임 진행 개선

### 한국어

Google Play 정식 배포 · 0.1.119 (119) · 정식 제공 확인일 2026-12-24

- [2010프로야구](https://wipix.valiostudio.com/ko/games/gamevil-baseball-2010/#results-119)(LGT)에서 이전 저장 데이터가 있으면 첫 화면이 뜨지 않던 문제를 수정했습니다.
- [짜요짜요타이쿤 4](https://wipix.valiostudio.com/ko/games/jjayo-tycoon-4/#results-119)에서 튜토리얼을 수락한 뒤 진행이 멈추던 문제를 수정했습니다.
- [영웅서기 1](https://wipix.valiostudio.com/ko/games/heroes-lore-1/#results-119)의 첫 실행과 마을 진입 시 로딩을 개선했습니다.
- 일부 게임이 종료될 때 저장을 마치지 못하던 문제를 수정했습니다.

기존 저장 데이터를 유지하려면 앱을 삭제하지 않고 Google Play에서 업데이트하세요.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

### English

Google Play production · 0.1.119 (119) · Availability confirmed 2026-12-24 KST

- Fixed a startup freeze when opening [2010 Pro Baseball](https://wipix.valiostudio.com/en/games/gamevil-baseball-2010/#results-119) (LGT) with an older save.
- Fixed a stall after accepting the tutorial in [Jjayo Jjayo Tycoon 4](https://wipix.valiostudio.com/en/games/jjayo-tycoon-4/#results-119).
- Improved initial loading and town entry in [Heroes Lore 1](https://wipix.valiostudio.com/en/games/heroes-lore-1/#results-119).
- Fixed an issue that could prevent some games from finishing a save on exit.

To keep your saves, update through Google Play without uninstalling the app.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)

## WIPI-X 0.1.104 — SKT·J2ME·범용 파일 지원과 테라 중단 수정

- Google Play 정식 업데이트 · 앱 버전 0.1.104 · 빌드 104
- 2026년 12월 21일 오후 12시 07분(한국 시각)에 심사를 요청했습니다.
- 2026년 12월 21일 오후 12시 31분(한국 시각)에 Google Play 정식 제공을 확인했습니다.

### 목록에 없는 표준 게임 파일 실행

표준 규격의 KTF·LGT WIPI `.zip`과 단독 `.jar` 파일은 실기 확인 목록에 없는 판본이라도 게임함에 넣어 실행하고 진행 기록을 백업할 수 있습니다. 지원되지 않는 압축 형식과 DRM 암호화 파일 안내도 정리했습니다.

### SKT·J2ME·자바 WIPI 지원

SKT(SKVM), 자바(J2ME MIDP), 자바 기반 WIPI 게임을 새로 지원합니다. 게임함 상단에 플랫폼별 필터(`전체 / KTF / LGT / SKT / J2ME / WIPI`)와 배지를 추가했고, 게임 파일 안의 아이콘을 자동으로 불러와 표시합니다.

### LGT 그래픽 안정화

- **테라: 영원의 혼돈 (LGT)**: 초반 보스 컷신에서 화면 페이드 전환 중 반투명 이미지를 그릴 때 중단되던 문제를 고쳤습니다.
- 오프스크린 버퍼, GIF·BMP 불투명도 처리, 호 채우기, 다중 행 픽셀 읽기·쓰기 등 관련 LGT 그래픽 처리의 중단 요인을 함께 정리했습니다.

### English

- Google Play production update · Version 0.1.104 · Build 104
- Submitted for review on December 21, 2026 at 12:07 KST.
- Public availability on Google Play confirmed on December 21, 2026 at 12:31 KST.

### Broader standard file support

Standard KTF and LGT WIPI `.zip` archives and standalone `.jar` files can now be imported, played, and backed up even when a copy is not on the tested list. Clearer messages now separate unsupported archive formats and DRM-encrypted files.

### SKT, J2ME, and Java WIPI support

Added support for SKT (SKVM), J2ME (MIDP), and Java-based WIPI games. The library now includes platform filter tabs (`All / KTF / LGT / SKT / J2ME / WIPI`), platform badges, and automatic icon extraction from game packages.

### LGT graphics fixes

- **Tera: Eternal Chaos (LGT)**: Fixed a mid-game stop when drawing translucent images during the opening boss cutscene fade transition.
- Hardened related LGT graphics paths including offscreen buffers, GIF/BMP opacity, arc fills, and multi-row pixel reads and writes.

[Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [문제 제보 / Report an issue](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

## WIPI-X 0.1.103 — 게임 찾기와 이름 입력 개선, 놈 3 LGT판 추가

- Google Play 정식 업데이트 · 앱 버전 0.1.103 · 빌드 103
- 2026년 12월 18일 오전 6시 29분(한국 시각)에 심사를 요청했습니다.
- 2026년 12월 18일(한국 시각)에 Google Play 정식 제공을 확인했습니다.

### 첫 게임을 추가할 때

빈 게임함에서 **파일 넣기**를 누르면 **파일 선택**과 **폴더 선택**이 나타납니다. 기기에 있는 `.zip` 또는 `.wipix` 파일을 추가하세요. **게임 찾으러 가기**를 누르면 [WIPI-X 게임 찾기](https://wipix.valiostudio.com/ko/games/)가 열립니다. 게임을 추가한 뒤에는 **설정 → 피처폰 게임 찾으러 가기**에서 같은 목록을 볼 수 있습니다.

게임 제목으로 검색한 뒤 통신사와 버전을 확인해 주세요. WIPI-X와 홈페이지에는 게임 파일이 들어 있지 않습니다.

### 이름 입력과 취소

- 액션퍼즐패밀리 1 KTF·LGT판에서 최고 기록을 저장할 때 이름을 바꾸거나 취소 키를 누르면 멈추던 문제를 고쳤습니다. 두 판본에서 한글 이름을 저장하고 순위표를 닫을 수 있습니다.
- 미니게임천국 2 KTF판의 이름 바꾸기와 이노티아 연대기 KTF판의 캐릭터 이름 입력에서도 한글을 입력하거나 편집을 취소할 수 있습니다.

### 놈 3 LGT판 추가

[놈 3 LGT 1.0.1](https://wipix.valiostudio.com/ko/games/?release=103)에서 벽을 뛰다가 멈추던 문제를 고쳤습니다. 연습과 벽 뛰기 미션을 진행한 뒤 다시 실행해 최고 점수를 확인했습니다. 이번 버전에서 지원하는 게임은 290종, 통신사와 버전을 구분한 판본은 313개입니다.

### English

- Google Play production update · Version 0.1.103 · Build 103
- Submitted for review on December 18, 2026 at 06:29 KST.
- Public availability on Google Play confirmed on December 18, 2026 (KST).

### Add your first game

Choose **Add a file** in an empty library. Select a `.zip` or `.wipix` file on your device or choose a folder containing your files. **Find games** opens the [WIPI-X game list](https://wipix.valiostudio.com/en/games/). Once you've added a game, you can still open the list from **Settings → Find feature phone games**.

Search by title and check the carrier and version against your file. Neither the app nor the website includes game files.

### Edit a name or cancel

- Fixed a freeze when changing a high-score name or pressing Cancel in Action Puzzle Family 1 on KTF and LGT. You can save a name in Korean and close the rankings screen on both editions.
- You can enter a Korean name or cancel the edit in Mini Game Paradise 2 and on the character name screen in Inotia, both on KTF.

### NOM 3 on LGT

We've added [NOM 3 for LGT, version 1.0.1](https://wipix.valiostudio.com/en/games/?release=103). We fixed a freeze during wall jumps, played the practice and wall-jump stages, and checked the high score after reopening the game. WIPI-X now supports 313 editions across 290 games.

[Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [문제 제보 / Report an issue](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

## WIPI-X 0.1.102 — 224개 판본 추가와 제노니아·데몬헌터 멈춤 수정

- Google Play 정식 업데이트 · 앱 버전 0.1.102 · 빌드 102
- 2026년 12월 17일 23시 51분(한국 시각)에 심사를 요청했습니다.
- 2026년 12월 18일(한국 시각)에 Google Play 정식 제공을 확인했습니다.

제노니아에서 리브라 오아시스 북쪽 출구를 지나면 멈추던 문제를 고쳤습니다. 데몬헌터에서는 저장한 게임을 불러온 뒤 메뉴를 열고 닫거나 새 게임에서 첫 전투를 진행할 수 있습니다.

박정석 영웅탄생에서 첫 경기 해설이 끝날 때 멈추던 문제를 고쳤습니다. 와일드 프론티어는 저장 칸을 고르기 전에, 와일드 프론티어 2는 새 게임을 불러올 때 멈추던 문제를 고쳤습니다.

슈퍼액션히어로 1(LGT)에서 버튼을 연달아 누르면 게임이 멈추던 문제를 고쳤습니다. 3편은 전투 중 적이 나타날 때 화면이 덜 끊깁니다. 미니게임천국 4, 테일즈위버 루시안 칼츠편, 하이브리드 2도 첫 화면이 더 빨리 뜹니다.

### 215개 게임의 224개 판본 추가

영웅서기 3 LGT판, 슈퍼액션히어로 1 KTF판 등 KTF 186개, LGT 38개 판본을 새로 열 수 있습니다. [홈페이지의 판본별 테스트 결과](https://wipix.valiostudio.com/ko/games/?release=102)에서 통신사, 버전, 화면 크기를 확인하세요. 첫 화면까지 확인한 게임도 있고 저장 후 다시 불러오기까지 확인한 게임도 있습니다.

게임함에 게임이 많을 때 검색과 정렬이 빨라졌습니다. 같은 제목이라도 통신사나 파일에 따라 실행 결과가 다를 수 있습니다. 빨간 느낌표가 보이면 게임을 길게 누른 뒤 **게임 정보**에서 이유를 확인하세요.

WIPI-X에는 게임 파일이 들어 있지 않습니다. 직접 보유한 파일을 게임함에 추가해 주세요.

### 게임패드 버튼 확인하기

**설정 → 키 매핑 → 키 테스트**에서 버튼을 누르면 왼쪽에 실제 버튼, 오른쪽에 게임으로 보낼 키가 표시됩니다. 예를 들어 기본 게임패드에서 A를 누르면 ‘확인(OK)’이 켜집니다. 방향키와 버튼을 함께 눌러 볼 수도 있습니다.

연결을 바꾸려면 키 테스트를 닫고 바꿀 키를 고르세요. 버튼을 눌렀다 놓고 기존 연결을 확인한 뒤 **저장**을 누르세요. 게임 중에도 화면 키패드에서 누른 키가 켜집니다.

### Google Play에 후기 남기기

**설정 → Google Play에서 앱 평가하기**를 누르면 스토어가 열립니다. 업데이트 후 앱을 화면에 띄워 둔 시간이 누적 10분이 되면 게임함에서 한 번만 안내합니다. 게임을 플레이하는 중에는 뜨지 않습니다. 닫은 뒤에도 설정에서 언제든 후기를 남길 수 있습니다.

### 실행할 때 참고하세요

- 리얼비트는 첫 음표가 움직인 뒤에 숫자 키를 눌러 주세요. 너무 일찍 누르면 게임이 멈출 수 있습니다.
- 오셔너스와 와일드 프론티어 2에서 첫 실행 후 다시 시작하라는 안내가 나오면 확인을 누른 뒤 게임함에서 한 번 더 실행해 보세요.
- 와일드 프론티어 2에서 소리가 나지 않으면 게임 안에서 배경음과 효과음이 0으로 설정돼 있는지 확인하고 두 음량을 올려 보세요.
- 이노티아 연대기 2 KTF판은 시작할 때, 액션퍼즐패밀리 4는 타이틀 다음에 원작 인증서가 필요합니다. WIPI-X에서 새 인증서를 발급할 수 없습니다.

### English

- Google Play production update · Version 0.1.102 · Build 102
- Submitted for review on December 17, 2026 at 23:51 KST.
- Public availability on Google Play confirmed on December 18, 2026 (KST).

You can now leave Libra Oasis to the north in Zenonia, open the menu after loading a Demon Hunter save and play through the first battle in a new game.

We also fixed freezes at the end of the first match commentary in 박정석 영웅탄생, before the save slot selection in Wild Frontier and while loading a new game in Wild Frontier 2.

We fixed a freeze when pressing buttons in quick succession in Super Action Hero 1 (LGT). Battles in Super Action Hero 3 now stutter less when enemies appear. MiniGame Paradise 4, TalesWeaver (Lucian Kaltz) and Hybrid 2 reach the first screen sooner.

### 224 more editions across 215 games

WIPI-X can now open another 186 KTF and 38 LGT editions, including Heroes Lore 3 on LGT and Super Action Hero 1 on KTF. [Check the test results](https://wipix.valiostudio.com/en/games/?release=102) for the exact carrier, version and display size. Some checks cover only the opening screen. Others include saving and resuming a game.

Searching and sorting large libraries is faster. If you see a red exclamation mark, press and hold the game and choose **Game details**. Game files are not included.

### Test your controls

Go to **Settings → Key mapping → Test keys**. Press a button to see the physical control on the left and its WIPI key on the right. In the standard gamepad preset, for example, A maps to OK. Try holding a direction and a button together.

To change a binding, close the test and select a WIPI key. Press and release a button, check its current assignment and choose **Save**. The on-screen keypad also lights up as you play.

### Rate WIPI-X on Google Play

Open **Settings → Rate WIPI-X on Google Play** to visit the store. Once you have used the updated app in the foreground for ten minutes, the library will invite you to leave a review once. The invitation will not interrupt gameplay. You can close it and return to Settings at any time.

### Before you play

In Real Beat, wait for the first note to move before pressing a number key. Pressing too soon can stop the game.

If Oceanus or Wild Frontier 2 asks you to restart on first launch, confirm the prompt and open the game again from your library. If Wild Frontier 2 is silent, check the music and sound effects sliders in the game and turn them up if they are at zero.

Inotia 2 on KTF requires an original certificate before launch and Action Puzzle Family 4 requires one after the title screen. WIPI-X cannot issue these certificates.

[Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [문제 제보 / Report an issue](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

## WIPI-X 0.1.101 — 구판 저장 복원과 새 키패드

- Google Play 정식 업데이트 · 앱 버전 0.1.101 · 빌드 101
- 2026년 12월 15일 08:22 (한국 시간) 심사 요청
- 2026년 12월 17일 (한국 시간) Google Play 정식 제공 확인

업데이트 뒤에 게임이 열리지 않았다면 게임함에서 다시 실행해 보세요. 미니게임천국 2·4와 액션퍼즐패밀리에서 일부 KTF 저장을 읽다가 멈추던 문제를 고쳤습니다. 백업을 불러온 직후에도 바로 이어서 할 수 있습니다. 게임을 지우거나 다시 추가할 필요가 없습니다.

### 게임함과 조작

- 게임함에서 격자나 목록을 고르고 한 줄에 보일 게임 수를 조절하세요. 게임을 길게 누르면 즐겨찾기에 추가할 수 있습니다.
- 아이콘에 빨간 느낌표가 보이면 게임을 길게 눌러 이유를 확인하세요. WIPI-X에서 확인한 판본과 파일이 다르면 ‘미검증 버전’, 원작 인증서가 필요하면 ‘인증 필요’로 표시합니다.
- ‘게임 배속’에서 자주 쓰는 속도를 고르고, 1배부터 1.5배까지는 0.05배씩 조절할 수 있습니다.
- 키 피드백은 ‘약함’, 게임 진동은 ‘켬’이 기본입니다. 직접 고른 설정은 유지됩니다.
- 게임함의 바다 풍경을 누르면 시계와 달력이 나옵니다. ‘키 눌러 보기’에서는 방향키로 비행기를 움직여 보세요.
- 키패드 디자인을 바꾸고 게임 화면에 겹치는 키패드의 기본 불투명도를 35%로 낮췄습니다.
- 일시정지 버튼은 작아졌습니다. 왼쪽 위에 공간이 있으면 세로 화면에도 게임함 버튼이 보입니다. 버튼이 없을 때는 일시정지 메뉴에서 ‘게임함으로 (실행 유지)’를 선택하세요.

### 저장과 진단

- 백업과 진단 파일 이름에 게임명, 통신사와 날짜를 넣었습니다.
- 백업을 게임별 폴더에 모으면 선택한 위치의 `WIPI-X/Backups` 아래에 게임마다 폴더가 생깁니다. 진단 파일은 `WIPI-X/Reports`에 모을 수 있습니다.
- 구판 백업을 복원하기 전에 현재 진행 기록을 먼저 내보내면 두 기록을 모두 보관할 수 있습니다.

### 통신과 인증

- ‘오프라인 통신 모의’는 기본으로 꺼져 있습니다. 이 기능을 켠 뒤 접속 대기가 길어지면 게임을 종료하세요. 게임함에서 해당 게임을 길게 누르고 ‘이번만 통신 모의 끄고 실행’을 선택하면 다른 게임의 설정은 바뀌지 않습니다.
- 게임은 외부 서버에 접속하지 않습니다. 서버 인증, 구매, 서버에만 남아 있는 저장 데이터 복구는 지원하지 않습니다.

### 알려진 문제

- 액션퍼즐패밀리 4의 시작 오류를 고쳤습니다. 원작 인증서가 없으면 타이틀 이후 진행이 막힐 수 있습니다.
- 이노티아 연대기 2(KTF)는 원작 인증서가 없으면 시작할 수 없습니다.
- 슈퍼액션히어로 3(LGT)은 튜토리얼 3에서 적이 나타날 때 화면이 1~2초씩 끊길 수 있습니다.

[Google Play에서 업데이트](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

### English

- Google Play production update · Version 0.1.101 · Build 101
- Submitted for review on December 15, 2026 at 08:22 KST
- Confirmed available on Google Play on December 17, 2026 (KST)

We fixed a problem with older KTF saves in MiniGame Paradise 2, MiniGame Paradise 4 and Action Puzzle Family. If a game stopped opening after an update, launch it again from your library. You do not need to remove or reimport it. You can also play immediately after restoring a backup.

### Library and controls

- Choose a grid or a list in Games. Set the number of games per row. Press and hold a game to add it to Favorites or find out why it has a red alert.
- “Unverified version” means the file differs from a version we checked. “Activation required” means the game needs its original certificate.
- In Game speed, choose a preset or fine-tune the speed in 0.05× steps between 1× and 1.5×.
- Light key feedback and game vibration are on by default. We keep your existing preferences.
- Tap the seaside scene to see the clock and calendar. In Test keys, use the D-pad to steer the plane.
- We redesigned the keypad and lowered the default opacity of overlay keys to 35%. Your own setting is preserved.
- The pause button is smaller. In portrait, a library shortcut appears when there is room at the top left. You can also return to the library from the pause menu and keep the game open.

### Saves and reports

- Backup and report filenames now include the game, carrier and date.
- Group backups by game under `WIPI-X/Backups` and collect diagnostic reports under `WIPI-X/Reports` in the folder you choose.
- Export your current progress first if you want to keep it alongside an older backup.

### Offline connections

- “Simulate a network connection” is off by default. If a game stalls after you turn it on, close the game. Press and hold it in Games and choose “Start once without simulation” to leave the setting unchanged for other games.
- Games stay offline. Carrier authentication, purchases, and recovery of server-only saves are unavailable.

### Known issues

- Fixed a startup error in Action Puzzle Family 4. The game may still require an original certificate to proceed past the title screen.
- Inotia 2 (KTF) requires the original certificate to start.
- In Super Action Hero 3 (LGT), the screen may freeze for one or two seconds when enemies appear in the third tutorial.

[Update on Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [Report an issue](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

## WIPI-X 0.1.100 — 지원 게임 17종 추가(총 88종), 0.05배 배속·라이브러리 정리 및 6버튼·QWERTY 지원

실기에서 기동·조작·사운드와 재실행을 확인한 게임 17종을 추가해 총 88개 판본을 지원하며, 사용자 문의를 통해 요청된 미세 배속, 라이브러리 게임 제거, 6버튼 레트로 게임기 및 물리 QWERTY 키보드 입력 지원을 반영했습니다. [전체 지원 목록](https://wipix.valiostudio.com/ko/#first-release)

- 정식 출시 업데이트 · Google Play 프로덕션 · 전 세계 제공 지역
- 앱 버전 / 빌드 번호: 0.1.100 / 100
- 2026년 12월 14일 18:25 심사 요청 · 같은 날 20:29 한국 Google Play에서 제공 확인 (한국 시간)

### 새로운 기능

- **0.05배 미세 배속 조절**: `1.00배~1.50배` 구간을 `0.05배` 단위로 세밀하게 조절할 수 있으며, 일시정지 퀵메뉴에서도 현재 배속을 바로 확인·변경할 수 있습니다.
- **안전한 라이브러리 게임 제거**: 게임 상세 화면에서 원하지 않는 게임을 라이브러리에서 제거할 수 있습니다. 기본값으로 저장 파일은 보존되며, 필요할 때만 저장 파일 함께 삭제를 선택할 수 있습니다.
- **6버튼 레트로 게임기 & 물리 QWERTY 키보드 지원**: Retroid Pocket Classic 등 6버튼 기기의 `C`/`Z` 버튼 및 비표준 스캔코드 캡처·프리셋과 BlackBerry KEY2 등 물리 QWERTY 키보드용 `WASD` 프리셋을 추가하고, 키 해제 누락(이동 고착) 방지를 강화했습니다.

### 새로 지원하는 게임 (+17종, 총 88종)

**KTF AOT Java (Jlet) (+9종)**
- 하베스트 타이쿤, 서울타이쿤2, 박정석-영웅탄생, 드래곤나이트 EX, 2006프로야구, 부루마불2007, 보글보글-프리미엄, 보글보글2, 스노우브라더스2

**KTF Native Clet (+4종)**
- 드래곤로드, KBO프로야구2009, 테트리스2006, 테트리스2008

**LGT Native Clet · AOT Java (+4종)**
- 블레이드마스터4, SEED, SEED2, 부루마불2009

*(전체 챕터·엔딩 및 모든 서브 모드는 미확인이며, 판본·통신사가 정확히 일치하는 원본 ZIP만 지원합니다.)*

### 개선 및 수정

- **천지인 문자 입력 및 KTF 호환성 보강**: 서울타이쿤2 등의 이름 입력 화면에서 천지인 조합·삭제 복원과 `InputStreamReader` CP949 읽기를 지원하도록 개선했습니다.
- **KTF Jlet 표시 순서 및 오디오 안정화**: 멀티 워커 `showNotify`/`pushCard` 표시 순서를 정렬하고, 2006프로야구·보글보글2·테트리스2008의 실제 플레이 진입 및 SMAF 오디오 처리를 보강했습니다.
- **부루마불2009 / 블레이드마스터4 / SEED 1·2**: LGT 오프라인 실행 흐름과 동의·안내 화면 진입을 정리했습니다.

### 알려진 제한

- 바람의나라(LGT)는 원작 온라인 정식사용자 인증이 필수여서 오프라인 실행을 지원하지 않습니다.
- 이노티아 연대기 2(KTF · 1.0.1)는 원작 가입자 인증서(`3001`) 확인이 필요해 기존과 동일하게 `지원 준비 중`으로 표시되며 저장 백업 기능은 유지됩니다.

### 업데이트 안내

- 업데이트 전 게임 안의 저장을 마치고 정상 종료한 뒤, 라이브러리에서 게임 카드를 길게 눌러 **저장 파일 내보내기**로 백업해 주세요.
- [Google Play 스토어](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [문제 제보](https://github.com/hun99999/wipi-x-releases/issues)

### English

Added 17 hardware-verified game editions (bringing the playable lineup to 88 editions) along with four user-requested upgrades: fine 0.05x speed control, safe library game removal, 6-button retro console mapping, and physical QWERTY keyboard presets. [Full supported lineup](https://wipix.valiostudio.com/en/#first-release)

- Production release update · Google Play · All available regions
- App version / build number: 0.1.100 / 100
- Submitted for production review on December 14, 2026 at 18:25 KST · Availability confirmed on Google Play in South Korea at 20:29 KST that day

### What's New

- **Fine 0.05x Speed Control**: Adjust gameplay speed in `0.05x` steps across `1.00x–1.50x` with drift-free audio resampling and live pause-menu speed indicator.
- **Safe Library Game Removal**: Remove games cleanly from the library detail view; saves are kept by default unless you explicitly opt in to delete them.
- **6-Button Retro Console & Physical QWERTY Support**: Added `C`/`Z` and raw scan-code capture/presets for 6-button consoles (such as Retroid Pocket Classic) plus a `WASD` preset and hardened key-release tracking for physical QWERTY keyboards (such as BlackBerry KEY2).

### Newly Supported Games (+17 editions, 88 playable total)

- **KTF AOT Java (Jlet, +9)**: Harvest Tycoon, Seoul Tycoon 2, Hero Park, Dragon Knight EX, Baseball 2006, Blue Marble 2007, Bubble Bobble Premium, Bubble Bobble 2, Snow Bros 2.
- **KTF Native Clet (+4)**: Dragon Lord, KBO Baseball 2009, Tetris 2006, Tetris 2008.
- **LGT Native Clet & Jlet (+4)**: Blade Master 4, SEED, SEED 2, Blue Marble 2009.

### Improvements & Known Limitations

- Hardened CP949 `InputStreamReader`, Cheonjiin text composition/backspace restoration, multi-worker KTF Jlet `showNotify` ordering, and SMAF playback compatibility across the newly added titles.
- Full chapters, endings, and every side mode have not been verified; only exact matching carrier/edition ZIPs are supported.
- **Kingdom of the Winds (LGT)** requires mandatory original online subscriber authentication and cannot launch offline. **Inotia 2 (KTF · 1.0.1)** remains marked unavailable due to certificate check (`3001`) while preserving save backup.

### Update Notes

- Before updating, save inside each game, exit cleanly, and back up your save via long-press → export in the library.
- [Google Play store](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [Report an issue](https://github.com/hun99999/wipi-x-releases/issues)

## WIPI-X 0.1.99 — 지원 게임 58종 추가(총 71종), 도트 UI 리뉴얼 및 전면 성능 최적화

실기에서 기동·조작·사운드와 재실행을 확인한 게임 58종을 추가해 총 71개 판본을 지원하며, 독자 도트 UI/UX 리뉴얼과 전 게임 GPU 화면 출력 및 엔진 성능 최적화를 적용했습니다. [전체 지원 목록](https://wipix.valiostudio.com/ko/#first-release)

- 정식 출시 업데이트 · Google Play 프로덕션 · 전 세계 제공 지역
- 앱 버전 / 빌드 번호: 0.1.99 / 99
- 2026년 12월 14일 오전 1시 33분 (한국 시간) 심사 요청 · 같은 날 Google Play 프로덕션 정식 출시 완료 (스토어 제공 확인)

### 새로운 기능 및 UI/UX

- **독자 도트 UI/UX 전면 리뉴얼**: 3D 도트 게임 카트리지, 입체 방향키·숫자 키패드, 휴대용 게임기 스타일 크롬 및 촉감 애니메이션(시스템 애니메이션 축소 설정 존중)을 적용했습니다.
- **1:1 정사각형 핸드헬드 대응 및 일시정지 퀵메뉴**: `720×720` 정사각형 화면에서 겹침 없는 좌우 윙 키패드와 일시정지 퀵메뉴(`배속 / 음량 / 키 매핑`)를 제공합니다.
- **독자 AOT Java(Jlet) 런타임 및 GC**: KTF·LGT Jlet 25종 지원 및 O(N) Mark-Sweep GC로 장시간 플레이 안정성을 확보했습니다.

### 새로 지원하는 게임 (+58종, 총 71종)

**KTF Native Clet (+16종)**
- 액션퍼즐 패밀리 1, 크로노스 윙, 던전앤파이터, 던전앤파이터 거너편, 영웅서기 3, 영웅서기 4, 미니게임천국 4, 질주쾌감 스케쳐 1, 질주쾌감 스케쳐 2, 메이플스토리 도적편, 이노티아 연대기 1, 크로이센, 짜요짜요타이쿤 3, 데몬헌터, 마스터오브소드 3, 짜요짜요타이쿤 4

**LGT Native Clet (+17종)**
- 액션퍼즐 패밀리 4, 하이브리드 1, 하이브리드 2, 슈퍼액션히어로 3, 템페스트, 오셔너스, 테일즈위버 막시민편, 테일즈위버 루시안 칼츠편 작업본, 테라: 영원의 혼돈, 와일드프론티어 2, 라테일 2, 창세기전 3 ep1, 라테일, 검은방 3, 메이플스토리 해적편, 블레이드마스터 3, 와일드프론티어

**KTF · LGT AOT Java (Jlet) (+25종)**
- KTF (22종): 던전앤파이터 격투가편, 놈투, 놈3, 영웅서기 1, 영웅서기 2, 영웅서기 Zero, 짜요짜요타이쿤, 짜요짜요타이쿤 2, 창세기전: 크로우 2, 어스토니시아 Ep1, 어스토니시아 3, 마스터오브소드 2, 블레이드마스터 2, 메이플스토리 마법사편, 메이플스토리 전사편, 메이플스토리 궁수편, 간호사 타이쿤, 냐옹타이쿤, 그랜드체이스, 어스토니시아 Ep2, 영웅전설 3, 영웅전설 4
- LGT (3종): 슈퍼액션히어로 1, 레전드오브마스터, 간호사타이쿤 2

*(전체 챕터·엔딩 및 모든 서브 모드는 미확인이며, 판본·통신사가 정확히 일치하는 원본 ZIP만 지원합니다.)*

### 개선 및 수정

- **전 게임 GPU `LcdSurface` 확장 (Android 10 / API 29+)**: 하드웨어 가속 `SurfaceView` 출력을 전 게임으로 확대하고, 주사율은 기기·OS 정책(60/90/120/144Hz·LTPO·ARR)을 그대로 존중하도록 분리해 고주사율 실기에서 프레임 드랍(Jank)을 대폭 줄였습니다.
- **엔진·JNI·오디오 전면 최적화**: Zero-copy JNI 프레임 업로드, KTF Thumb 단기 슬라이스 지연 컴파일, ARM64 Go Dynarmic Thumb 분기/다중 전송 가속, SMAF 오디오 원자적 롤백, 라이브러리 뷰 재활용 및 Android 15 `GridView` 복원 크래시 수정, 무할당 비트마스크 방향키를 적용했습니다.
- **문자 입력(천지인/CP949) 보강**: 게임 내 CP949·글리프·폰트 폴백과 LGT `507:304` 천지인 타자 입력을 경화했습니다.
- **와일드프론티어 1 (`PT_DYNAMIC` ELF) 지원**: 동적 ELF 로더와 `507:226` 리페인트 큐·ARM64 Go 패리티를 추가해 정상 실행을 지원합니다.
- **테라: 영원의 혼돈 / 와일드프론티어 2**: 테라는 원작 고객정보 활용동의 화면에서 `2.거부` 선택 시 메인 메뉴로 진행하며, 와일드프론티어 2는 첫 실행 설정 저장 후 재실행하면 타이틀로 진입합니다.

### 알려진 제한

- 이노티아 연대기 2(KTF · 1.0.1)는 원작 가입자 인증서 확인(`3001`)이 필요해 오프라인 실행을 지원하지 않으며, 라이브러리에는 `지원 준비 중`으로 표시되고 기존 저장 백업 기능은 유지됩니다.
- 영웅서기 1(KTF)은 원작 `Thread.sleep` 대기로 초기 `NOW LOADING`이 약 30초 소요됩니다.
- 크로노스 윙(KTF)은 초·중반 구간을 통과했으나 극후반 미구현 호스트 서비스(`selector 323`)가 남아 있습니다.
- 테일즈위버 이스핀편(LGT) 바이오리듬 화면의 날짜 표기가 원작 처리 영향으로 다르게 보일 수 있습니다.

### 업데이트 안내

- 업데이트 전 게임 안의 저장을 마치고 정상 종료한 뒤, 라이브러리에서 게임 카드를 길게 눌러 **저장 파일 내보내기**로 백업해 주세요.
- [Google Play 스토어](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [문제 제보](https://github.com/hun99999/wipi-x-releases/issues)

### English

Added 58 hardware-verified game editions (bringing the playable lineup to 71 editions), a bespoke pixel UI/UX overhaul with tactile animations, and engine/GPU rendering optimizations across all titles. [Full supported lineup](https://wipix.valiostudio.com/en/#first-release)

- Production release update · Google Play · All available regions
- App version / build number: 0.1.99 / 99
- Submitted on December 14, 2026 at 01:33 KST · Live on Google Play production (verified December 14, 2026 KST)

### Highlights

- **+58 hardware-verified game editions (71 playable total)**:
  - **+16 KTF Native Clet**: Action Puzzle Family 1, Chronos Wing, Dungeon & Fighter, Dungeon & Fighter: Gunner, Heroes Lore 3, Heroes Lore 4, Mini Game Paradise 4, Sketcher 1, Sketcher 2, MapleStory: Thief, Inotia 1, Kroisen, Jjayo Jjayo Tycoon 3, Demon Hunter, Master of Sword 3, Jjayo Jjayo Tycoon 4.
  - **+17 LGT Native Clet**: Action Puzzle Family 4, Hybrid 1, Hybrid 2, Super Action Hero 3, Tempest, Oceanus, TalesWeaver: Maximin, TalesWeaver: Lucian Kaltz (work build), TERA: Eternal Chaos, Wild Frontier 2, LaTale 2, War of Genesis 3 Ep1, LaTale, Black Room 3, MapleStory: Pirate, Blade Master 3, Wild Frontier 1 (`PT_DYNAMIC` ELF support added).
  - **+25 KTF/LGT AOT Java (Jlet)**: Dungeon & Fighter: Fighter, Nom 2, Nom 3, Heroes Lore 1, Heroes Lore 2, Heroes Lore Zero, Jjayo Jjayo Tycoon 1 & 2, War of Genesis: Crow 2, Astonishia Ep1/Ep2/3, Master of Sword 2, Blade Master 2, MapleStory Mage/Warrior/Archer, Nurse Tycoon 1 & 2, Nyaong Tycoon, Grand Chase, The Legend of Heroes 3 & 4, Super Action Hero 1, Legend of Master.
- **Bespoke pixel UI/UX & tactile animations**: Custom 3D pixel game cartridges, tactile handheld controls (respecting system reduced-motion settings), non-overlapping 1:1 square handheld wings, and an in-game pause quick-menu (speed, volume, key mapping).
- **All-title GPU `LcdSurface` & engine/JNI performance**: Expanded Android 10+ (API 29+) hardware-accelerated `SurfaceView` LCD rendering to every title while delegating refresh-rate selection cleanly to Android/OEM display policy across 60/90/120/144 Hz panels; added zero-copy JNI frame upload, KTF/Go Dynarmic CPU & SMAF audio optimizations, library view recycling, Android 15 `GridView` restore crash fix, and hardened CP949/Cheonjiin text entry.

### Known limitations

- Full chapters, endings, and every side mode have not been verified; only exact matching carrier/edition ZIPs are supported.
- **Inotia 2 (KTF · 1.0.1)** requires an original subscriber certificate (`3001`) and cannot launch offline (marked unavailable; existing save backup remains accessible).
- **Heroes Lore 1 (KTF)** spends ~30 seconds on initial `NOW LOADING` due to the original game's `Thread.sleep` pacing; **Chronos Wing (KTF)** still has an unimplemented late-game service (`selector 323`).
- **TERA: Eternal Chaos**: select in-game option `2` (decline) on the original consent screen. **Wild Frontier 2**: relaunch after saving its first-launch setup.

### Update notes

- Before updating, save inside each game, exit cleanly, and back up your save via long-press → export in the library.
- [Google Play store](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [Report an issue](https://github.com/hun99999/wipi-x-releases/issues)

## WIPI-X 0.1.97 — 지원 게임 7종 추가 (총 13종)

실기에서 플레이와 저장·재실행 복원을 확인한 게임 7종을 추가해, 총 13개 판본을 지원합니다. 아래에 새 판본의 검증 범위를 정리했습니다. [기존 1차 6종](https://wipix.valiostudio.com/ko/#first-release)

- 첫 정식 출시 · Google Play 프로덕션 · 177개 국가·지역과 Google Play의 기타 제공 지역
- 앱 버전 / 빌드 번호: 0.1.97 / 97
- 2026년 12월 6일 오전 7시 16분 (한국 시간) 심사 요청 완료 · Google Play 검토 중 · 스토어 제공 대기

### 새로 지원하는 게임 (7종)

- 검은방 2 (LGT · 1.0.2): 초반 탐색·대사·조사와 저장·재실행 확인 (전체 챕터·엔딩 미확인)
- 붕어빵타이쿤 3 (KTF · 1.0.1): 조리·판매 플레이와 저장·재실행 확인 (전체 스테이지·엔딩 미확인)
- 미니게임천국 1 (KTF · 2.0.3): 미니게임 플레이, 최고 점수 기록 및 저장·재실행 복원 확인
- 미니게임천국 2 (KTF · 1.0.1): 미니게임 플레이, 최고 점수 기록 및 저장·재실행 복원 확인
- 액션퍼즐패밀리 3 (LGT · 1.0.2): 퍼즐 플레이, 해금·별 획득 및 저장·재실행 복원 확인
- 놈 ZERO (LGT · 1.0.1): 스테이지 1 플레이와 이어하기 저장·재실행 복원 확인 (전체 스테이지·엔딩 미확인)
- 테일즈위버 이스핀편 (LGT · 1.0.2): 초반 이동·대사·플레이와 저장·재실행 확인

### 개선 및 수정

- 키패드 오버레이 투명도를 0%로 설정해도 터치 입력이 그대로 동작하도록 개선했습니다. (기존 0.1.95의 0% 터치 비활성화 동작 변경)
- 새 앱 아이콘과 한·영 스토어 표시 이름을 적용했습니다.
- 놈 ZERO(LGT): 스테이지 1 진입 시 중단되던 명령(`Thumb CMN`) 실행을 지원하도록 수정했습니다.

### 알려진 문제

- 테일즈위버 이스핀편(LGT): 바이오리듬 화면의 날짜 표기가 원작 게임의 날짜 처리 방식 영향으로 다르게 보일 수 있습니다.

### 업데이트 안내

- 업데이트 전 게임 안의 저장을 마치고 정상 종료한 뒤, 라이브러리에서 게임 카드를 길게 눌러 **저장 파일 내보내기**로 백업해 주세요.
- 같은 제목이라도 통신사와 판본에 따라 실행 여부가 달라집니다. 기존 1차 6종은 [홈페이지 1차 목록](https://wipix.valiostudio.com/ko/#first-release)에서, 추가 7종은 위 목록에서 확인하세요.
- [Google Play 스토어](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [문제 제보](https://github.com/hun99999/wipi-x-releases/issues)

### English

Added 7 hardware-verified game editions, bringing the supported lineup to 13 editions. The seven additions and their tested gameplay are listed below. [Original six editions](https://wipix.valiostudio.com/en/#first-release)

- First production release · Google Play · 177 countries and regions plus all other Google Play territories
- App version / build number: 0.1.97 / 97
- Submitted for production review on December 6, 2026 at 07:16 KST · Under Google Play review · Awaiting store availability

### Newly supported editions (7)

- Black Room 2 (LGT · 1.0.2): Early exploration, dialogue, inspection, saving, and relaunch verified (full chapters/endings unverified)
- Bungeoppang Tycoon 3 (KTF · 1.0.1): Cooking/serving gameplay, saving, and relaunch verified (full stages/endings unverified)
- Mini Game Paradise 1 (KTF · 2.0.3): Minigame play, high-score recording, saving, and relaunch recovery verified
- Mini Game Paradise 2 (KTF · 1.0.1): Minigame play, high-score recording, saving, and relaunch recovery verified
- Action Puzzle Family 3 (LGT · 1.0.2): Puzzle play, unlocks, star rewards, saving, and relaunch recovery verified
- Nom ZERO (LGT · 1.0.1): Stage 1 gameplay, continue-save recording, and relaunch recovery verified (full stages/endings unverified)
- TalesWeaver Ispin (LGT · 1.0.2): Early movement, dialogue, gameplay, saving, and relaunch verified

### Improvements & fixes

- Keypad touch input now remains active when overlay opacity is set to 0%.
- Applied the refreshed app icon and localized Korean/English store titles.
- Nom ZERO (LGT): Added `Thumb CMN` instruction support fixing the Stage 1 halt.

### Known issues

- TalesWeaver Ispin (LGT): The biorhythm screen date display may look abnormal due to the original game's date formatting.

### Update notes

- Before updating, save inside each game, exit cleanly, and back up your save via long-press → export in the library.
- Compatibility depends on the exact carrier and edition. See the [first-wave list](https://wipix.valiostudio.com/en/#first-release) for the original six editions and the list above for the seven additions.
- [Google Play store](https://play.google.com/store/apps/details?id=com.valiostudio.wipix) · [Report an issue](https://github.com/hun99999/wipi-x-releases/issues)

## WIPI-X 0.1.95 — 독립 엔진과 새 키패드 배치

WIPI-X가 독립 엔진으로 전환했습니다. 이번 비공개 테스트는 정확한 게임 판본 6종을 대상으로 합니다. 구판에서 플레이하던 분은 업데이트 전에 가지고 있는 판본을 확인하고 게임별 저장을 백업해 주세요. [1차 대상과 실기에서 확인한 플레이 범위](https://wipix.valiostudio.com/ko/#first-release)

- Google Play 비공개 테스트 Alpha · 대한민국
- 앱 버전 0.1.95 · 빌드 95
- 2026년 12월 4일 (한국 시간) 심사 요청 완료
- 같은 날 오후 1시 3분 (한국 시간) Play Console에서 대한민국 비공개 Alpha의 선택한 테스터에게 제공 중임을 확인했습니다.

### 화면과 조작

- 레트로 픽셀, 메탈 슬라이더, 파스텔 폴더의 세 테마에서 두 가지 색상씩 고를 수 있습니다. 여섯 가지 스타일에 맞는 키패드 스킨을 제공합니다.
- 세로에서는 다섯 가지 키패드 배치 중에서 고를 수 있습니다. 기본 배치에서는 게임 화면이 가로 폭을 채우고 하단 내비게이션 바가 자동으로 숨겨집니다. 가로에서는 전체 화면으로 플레이하며 키를 양옆에 두거나 게임 화면에 겹쳐 놓을 수 있습니다.
- 화면 키를 하나씩 움직이고 크기를 60~180%로 조절하거나 숨길 수 있습니다. 물리 버튼만 쓰려면 오버레이 불투명도를 0%로 설정하세요. 화면의 키가 사라지고 해당 터치 입력도 꺼집니다.
- WIPI 키 21개와 일시정지 단축키를 물리 버튼에 연결할 수 있습니다. 원하는 조합을 프리셋으로 저장하고 공통으로 쓰거나 게임별로 선택하세요.
- 키를 누를 때의 진동은 약함·보통·강함 중에서 고를 수 있습니다. 게임 자체의 진동은 별도로 켜거나 끌 수 있습니다.

### 구판에서 업데이트할 때

구판에서 지원하던 파일 중에는 새 엔진으로 아직 실행할 수 없는 판본이 있습니다. 같은 제목이라도 판본에 따라 결과가 달라집니다. 기존 앱에서 게임 안의 저장을 마치고 정상 종료한 뒤, 라이브러리에서 게임 카드를 길게 눌러 **저장 파일 내보내기**를 선택하세요. 백업과 원래 게임 파일을 함께 보관하고, 새 버전이 Google Play에 표시되면 기존 앱을 삭제하지 않고 업데이트하세요. [테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)

### English

WIPI-X now uses an independent engine. This closed test covers six specific game editions. If you play on the previous version, check your edition and back up each game's save before updating. [First-wave editions and gameplay tested on hardware](https://wipix.valiostudio.com/en/#first-release)

- Google Play closed testing (Alpha) · South Korea
- App version 0.1.95 · build 95
- Submitted for review on December 4, 2026 (KST)
- At 13:03 KST that day, Play Console showed the build was available to selected closed Alpha testers in South Korea.

Choose from six retro styles with matching keypad skins. Retro Pixel, Metallic Slider and Pastel Folder each come in two colors. In portrait, choose one of five keypad layouts. The default layout uses the full screen width for the game and hides the navigation bar. Landscape runs full screen with controls on either side or over the game.

Move, resize (60–180%) or hide individual keys. With overlay opacity at 0%, the on-screen keys and their touch input are both disabled for physical-controller play. Map all 21 WIPI keys and the pause shortcut to physical buttons, then save presets to use across games or select per game. Choose light, medium or strong keypad feedback and turn in-game vibration on or off independently.

Some editions that worked on the previous engine are still unsupported. Before updating, save in the game and exit normally. In the old app, long-press the game in your library and export its save. Keep the backup with the matching game file. When Google Play offers the update, install it over the existing app. [Testing instructions](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english)

## WIPI-X 0.1.35 — 미니게임천국 2·이노티아 2 지원 목록 반영

미니게임천국 2(KTF)와 이노티아 연대기 2(KTF)의 검증 결과를 앱 지원 목록에 반영했습니다. 확인을 마친 정확한 게임 파일은 라이브러리에서 ‘지원됨’으로 표시합니다.

- 배포 채널: Google Play 비공개 테스트 Alpha
- 앱 버전 / 빌드 번호: 0.1.35 / 36
- 심사 요청일: 2026년 9월 16일 (한국 시간)
- 상태: 심사 요청 완료 · Play 제공 대기. 현재 제공이 확인된 버전은 0.1.33입니다.

### 개선 및 수정

- 미니게임천국 2(KTF)와 이노티아 연대기 2(KTF)의 검증된 파일을 지원 목록에 반영했습니다.
- 지원 판정을 받은 파일은 기존 12개에서 14개로 늘었습니다. 다른 파일의 판정은 유지합니다.
- 기존 게임 ZIP·저장·설정과 이전 버전의 실행 동작을 유지합니다. 게임 파일을 다시 받을 필요는 없습니다.

### 확인 범위와 알려진 문제

두 게임은 대표 플레이·주요 기능·저장과 재실행 확인, 사용자 직접 플레이 피드백을 바탕으로 지원 판정을 반영했습니다. 같은 제목이라도 통신사나 파일 내용이 다른 판본에는 이 판정이 적용되지 않습니다. 모든 기기와 전체 진행을 검증한 결과는 아닙니다. 테라 타이틀·리듬스타 메인 화면 등 남아 있는 소리 문제는 계속 확인 중입니다.

### 업데이트 안내

공식 설치와 업데이트는 [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)에서 제공합니다. [테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)와 [문제 제보](https://github.com/hun99999/wipi-x-releases/issues)를 참고해 주세요.

### English

The verified files for MiniGame Paradise 2 (KTF) and Inotia Chronicles 2 (KTF) are now marked Supported in the library.

- Channel: Google Play closed testing, Alpha
- Version / build: 0.1.35 / 36
- Submitted for review: September 16, 2026 (KST)
- Status: Submitted for review; awaiting Play availability. Version 0.1.33 is currently confirmed available.

The number of Supported game files increases from twelve to fourteen. Other file classifications and the previous version's runtime behavior remain unchanged. Existing game ZIPs, saves and settings remain compatible; game files do not need to be downloaded again.

Support reflects representative play, main features, saving and relaunching, and direct-play feedback. It applies to the exact verified files, not other carrier editions or different files with the same title. It does not certify every device or a complete playthrough. Remaining audio issues, including the Tera title and Rhythm Star main screen, are still being investigated.

Install and update through [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix). See [testing instructions](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md) and [report issues](https://github.com/hun99999/wipi-x-releases/issues).

## WIPI-X 0.1.33 — 리듬스타 타이머 동작 복원

리듬스타(KTF)에서 곡이 진행될수록 싱크가 어긋난다는 제보에 따라 타이머 처리를 이전 동작으로 되돌렸습니다. 롤백 후 사용자 직접 플레이에서 싱크가 정상으로 느껴졌다는 피드백을 받았습니다.

- 배포 채널: Google Play 비공개 테스트 Alpha
- 앱 버전 / 빌드 번호: 0.1.33 / 34
- 심사 요청일: 2026년 9월 15일 (한국 시간)
- 상태: Google Play 알파 테스터에게 제공 중 · 전체 출시. Play Console의 최근 업데이트 시각은 2026-09-15 오후 11:11 (한국 시간)입니다.

### 개선 및 수정

- 리듬스타(KTF)의 해당 게임 파일에만 이전 타이머 동작을 복원했습니다.
- 다른 게임의 타이머 처리와 기존 소리 재생 개선은 유지합니다.
- 기존 게임 ZIP·저장·설정을 이어서 사용할 수 있습니다. 게임 파일을 다시 받을 필요는 없습니다.

### 알려진 문제

이번 직접 플레이 피드백은 사용자가 플레이한 범위의 결과입니다. 기기·곡·플레이 시간이 명시되지 않아 모든 기기와 곡의 싱크를 검증한 결과로 확대하지 않습니다. 리듬스타 메인 화면과 일부 게임에서 발생하는 소리 끊김은 계속 확인 중입니다. 지원 판정 파일 수는 기존 12개로 유지합니다.

### 업데이트 안내

공식 설치와 업데이트는 [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)에서 제공합니다. [테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)와 [문제 제보](https://github.com/hun99999/wipi-x-releases/issues)를 참고해 주세요.

### English

Restored the previous timer behavior for Rhythm Star (KTF) after a report of increasing chart/music sync drift as a song progressed. Direct-play feedback after the rollback reported that sync felt normal.

- Channel: Google Play closed testing, Alpha
- Version / build: 0.1.33 / 34
- Submitted for review: September 15, 2026 (KST)
- Status: Available to Google Play Alpha testers; fully rolled out. Play Console lists the latest update as September 15, 2026 at 23:11 KST.

The restoration applies only to the specific Rhythm Star game file. Other games retain their timer behavior and existing audio improvements. Existing game ZIPs, saves and settings remain compatible; game files do not need to be downloaded again.

The feedback covers the user's own play session. The device, song and duration were not specified, so this is not verification of every device or song. Audio interruptions in the Rhythm Star main screen and some other games remain under investigation. The existing twelve Supported game files remain unchanged.

Install and update through [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix). See [testing instructions](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md) and [report issues](https://github.com/hun99999/wipi-x-releases/issues).

## WIPI-X 0.1.32 — 일부 음원의 준비 처리 개선

일부 SMAF 음원을 처음 준비할 때 필요한 계산을 줄였습니다. 음원의 자연스러운 종료 시점을 찾는 처리를 개선했으며, 기존 소리의 길이와 파형은 유지합니다.

- 배포 채널: Google Play 비공개 테스트 Alpha
- 앱 버전 / 빌드 번호: 0.1.32 / 33
- 심사 요청일: 2026년 9월 15일 (한국 시간)
- 상태: Google Play 알파 테스터에게 제공 중 · 전체 출시. Play Console의 최근 업데이트 시각은 2026-09-15 오후 9:20 (한국 시간)입니다.

### 개선 및 수정

- 일부 SMAF 음원의 재생 준비 과정에서 반복 계산을 줄였습니다.
- 기존 소리 합성·재생 속도·게임 진행 및 저장 방식은 유지합니다.
- 기존 게임 ZIP·저장·설정을 이어서 사용할 수 있습니다. 게임 파일을 다시 받을 필요는 없습니다.

### 알려진 문제

이번 수정은 음원 준비 처리에 대한 개선입니다. 미니게임천국2·테라·이노티아2·리듬스타 등에서 재생 중 발생하는 일부 끊김은 계속 확인 중입니다. 모든 게임의 소리 문제를 해결한 버전은 아니며, 지원 판정 파일 수는 기존 12개로 유지합니다.

### 업데이트 안내

공식 설치와 업데이트는 [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)에서 제공합니다. [테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)와 [문제 제보](https://github.com/hun99999/wipi-x-releases/issues)를 참고해 주세요.

### English

Reduced the work needed to prepare some SMAF sounds for playback. The natural-length calculation is more efficient while preserving sound duration and PCM output.

- Channel: Google Play closed testing, Alpha
- Version / build: 0.1.32 / 33
- Submitted for review: September 15, 2026 (KST)
- Status: Available to Google Play Alpha testers; fully rolled out. Play Console lists the latest update as September 15, 2026 at 21:20 KST.

Existing sound synthesis, playback speed, game progress and saving behavior are preserved. Existing game ZIPs, saves and settings remain compatible; game files do not need to be downloaded again.

This update improves sound preparation. Some interruptions during playback in MiniGame Paradise 2, Tera, Inotia 2 and Rhythm Star remain under investigation. It does not resolve every audio issue. The existing twelve Supported game files remain unchanged.

Install and update through [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix). See [testing instructions](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md) and [report issues](https://github.com/hun99999/wipi-x-releases/issues).

## WIPI-X 0.1.31 — 짧은 소리의 끝부분 재생 개선

짧게 재생되는 소리의 마지막 부분이 남아 끝까지 출력되지 않던 문제를 수정했습니다. 이노티아2(KTF)의 타이틀에서 마지막 소리가 실제로 출력되는 것을 확인했습니다.

- 배포 채널: Google Play 비공개 테스트 Alpha
- 앱 버전 / 빌드 번호: 0.1.31 / 32
- 심사 요청일: 2026년 9월 15일 (한국 시간)
- 상태: Google Play 알파 테스터에게 제공 중 · 전체 출시. Play Console의 최근 업데이트 시각은 2026-09-15 오후 8:15 (한국 시간)입니다.

### 개선 및 수정

- 재생이 잠시 끊긴 뒤 마지막 짧은 소리가 끝까지 출력되지 않던 문제를 수정했습니다.
- 이노티아2(KTF) 타이틀의 재생 끝부분과 미니게임천국2(KTF)의 짧은 라운드·결과 전환을 확인했습니다.
- 기존 게임 ZIP·저장·설정을 이어서 사용할 수 있습니다. 게임 파일을 다시 받을 필요는 없습니다.

### 알려진 문제

이번 수정은 소리의 끝부분 재생에 대한 개선입니다. 이노티아2·미니게임천국2·테라·리듬스타 등에서 재생 중 발생하는 일부 끊김은 남아 있으며 계속 확인 중입니다. 모든 게임의 소리 품질이나 모든 기기의 실행을 보증하는 업데이트는 아닙니다. 지원 판정 파일 수는 기존 12개로 유지합니다.

### 업데이트 안내

공식 설치와 업데이트는 [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)에서 제공합니다. [테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)와 [문제 제보](https://github.com/hun99999/wipi-x-releases/issues)를 참고해 주세요.

### English

Fixed an issue that could leave the final portion of a short sound unplayed after a playback interruption. The ending of the Inotia 2 (KTF) title sound was checked on a device, along with a short MiniGame Paradise 2 (KTF) round and result transition.

- Channel: Google Play closed testing, Alpha
- Version / build: 0.1.31 / 32
- Submitted for review: September 15, 2026 (KST)
- Status: Available to Google Play Alpha testers; fully rolled out. Play Console lists the latest update as September 15, 2026 at 20:15 KST.

Existing game ZIPs, saves and settings remain compatible. Game files do not need to be downloaded again. The existing twelve Supported game files remain unchanged.

This update improves playback of sound endings. Some interruptions during playback in Inotia 2, MiniGame Paradise 2, Tera and Rhythm Star remain under investigation. It does not certify all audio quality or every device.

Install and update through [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix). See [testing instructions](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md) and [report issues](https://github.com/hun99999/wipi-x-releases/issues).

## WIPI-X 0.1.30 — 이노티아2 캐시 메뉴 진입 개선

이노티아2(KTF)의 일반 CASH 메뉴에 들어갈 때 남아 있던 옛 요금·서버 연결 안내를 생략했습니다. 처음 열거나 다시 들어갈 때 원래 아이템 목록으로 바로 이동합니다.

- 배포 채널: Google Play 비공개 테스트 Alpha
- 앱 버전 / 빌드 번호: 0.1.30 / 31
- 심사 요청일: 2026년 9월 15일 (한국 시간)
- 상태: Google Play 알파 테스터에게 제공 중 · 전체 출시. Play Console의 최근 업데이트 시각은 2026년 9월 15일 오후 7:45 (한국 시간)입니다.

### 개선 및 수정

- 이노티아2(KTF): 일반 CASH 메뉴의 오래된 요금한도·서버 동의 안내를 생략해 아이템 목록으로 바로 진입합니다.
- 두 품목의 무료 확인창, 기본 ‘아니오’ 선택과 취소 동작은 유지합니다. 부활의 기도문·강화세트의 지급 및 저장 방식도 그대로입니다.
- 기존 게임 ZIP과 저장을 이어서 사용합니다. 게임 파일을 다시 받을 필요는 없습니다.

### 알려진 문제

일반 CASH 메뉴의 복원 범위는 부활의 기도문·강화세트 두 품목입니다. 과거 서버의 전체 상품 목록이나 별도 전멸 후 부활 구매가 모두 복원된 것은 아닙니다. 일부 게임의 소리 끊김·재생 끝부분과 장시간 동작은 계속 확인 중입니다. 지원 판정 파일 수는 기존 12개로 유지합니다.

### 업데이트 안내

공식 설치와 업데이트는 [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix)에서 제공합니다. [테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)와 [문제 제보](https://github.com/hun99999/wipi-x-releases/issues)를 참고해 주세요.

### English

Inotia 2 (KTF) now skips obsolete charge and server-consent notices when opening the ordinary CASH menu. First and repeat visits go directly to the original item list.

- Channel: Google Play closed testing, Alpha
- Version / build: 0.1.30 / 31
- Submitted for review: September 15, 2026 (KST)
- Status: Available to Google Play Alpha testers; fully rolled out. Play Console lists the latest update as September 15, 2026 at 19:45 KST.

The free confirmation dialog, default No option and cancellation remain available. The two restored items use the existing grant and save behavior. Existing game ZIPs and saves remain compatible; game files do not need to be downloaded again.

Restoration covers the two ordinary CASH items, not the entire historical server catalogue or the separate party-wipe revival purchase. Audio interruptions, playback tails and longer sessions in some games remain under investigation. The existing twelve Supported game files remain unchanged.

Install and update through [Google Play](https://play.google.com/store/apps/details?id=com.valiostudio.wipix). See [testing instructions](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md) and [report issues](https://github.com/hun99999/wipi-x-releases/issues).

## WIPI-X 0.1.29 — 이노티아2 캐시 아이템 복원

이노티아 연대기2 KTF의 일반 CASH 메뉴에서 두 품목을 무료로 받을 수 있도록 복원한 Alpha 업데이트입니다.

배포 채널: Alpha
앱 버전/빌드: 0.1.29/code30
심사 요청일: 2026-09-15 (한국 시간)
배포 상태: Google Play 알파 테스터에게 제공 중 · 전체 출시. Play Console의 최근 업데이트 시각은 2026-09-15 오후 6:37 (한국 시간)입니다.

### 개선 및 수정

- **이노티아2 일반 CASH 메뉴:** 부활의 기도문·강화세트 두 품목을 무료로 받을 수 있습니다. 확인창은 기본 ‘아니오’이며 취소할 수 있습니다. 게임의 원래 가방 용량 확인과 아이템 지급·저장 처리를 사용합니다.
- **저장 복구 확인:** 실제 테스트 기기에서 취소·두 품목 지급·저장을 확인했고, 앱을 완전히 종료한 뒤 다시 실행해 기존 진행과 보유 아이템이 복구되는 것을 확인했습니다.

### 확인 범위와 알려진 문제

복원 범위는 위 두 품목이며 과거 서버의 전체 상품목록은 아닙니다. CASH 메뉴 진입 시 옛 요금 한도·서버 접속 안내가 남아 있지만 실제 결제나 외부 서비스 연결은 없습니다. 파티 전멸 뒤 나타나는 별도 부활 구매는 아직 연결 실패가 남아 있습니다.

이노티아2의 최종 지원 판정과 소리 확인은 진행 중입니다. 지원 판정 파일은 기존 12개로 유지합니다. 테라 타이틀의 소리 끊김·미니게임천국2의 짧은 소리 지연, 리듬스타·놈ZERO의 기존 소리 제보와 와일드프론티어2의 최종 소리 판정도 이번 업데이트의 해결 항목은 아닙니다.

기존 앱을 삭제하지 않고 Google Play에서 업데이트해 주세요. 게임 ZIP을 다시 받을 필요는 없으며 앱에는 게임 파일이 포함되지 않습니다. 새 버전 안내가 Play 제공보다 먼저 보일 수 있습니다.

테스트 참여: https://play.google.com/apps/testing/com.valiostudio.wipix
릴리즈 기록: https://github.com/hun99999/wipi-x-releases/releases

### English

This Alpha update restores two free items in the ordinary CASH menu of Inotia Chronicles 2 (KTF).

Channel: Alpha
Version/build: 0.1.29/code30
Submitted for review: September 15, 2026 (Korea time).
Status: Available to Google Play Alpha testers; fully rolled out. Play Console lists the latest update as September 15, 2026 at 18:37 KST.

### Improvements and fixes

- **Inotia 2 ordinary CASH menu:** The items 부활의 기도문 and 강화세트 are available free. Confirmation defaults to No and can be cancelled. The game retains its original inventory-capacity checks, item-grant and save handling.
- **Save recovery:** On the test device, checked cancellation, both item grants and saving, then fully restarted the app and confirmed recovery of existing progress and owned items.

### Scope and known issues

This restores the two named items, not the complete historical server catalogue. Old payment-limit and server-connection notices remain at CASH-menu entry, but this path makes no real payment or external service connection. The separate revival purchase shown after a party wipe still fails to connect.

Inotia 2's final Supported status and audio checks remain in progress. The existing twelve Supported game files are unchanged. Terra title-screen stutter, brief MiniGame Paradise 2 audio delays, existing Rhythm Star and Nom ZERO audio reports, and the final Wild Frontier 2 audio judgment remain follow-up work.

Update through Google Play without uninstalling. Existing game ZIPs remain usable and no games are bundled. The in-app update notice may appear before Play offers this version.

Join testing: https://play.google.com/apps/testing/com.valiostudio.wipix
Release history: https://github.com/hun99999/wipi-x-releases/releases

## WIPI-X 0.1.28 — 게임 호환성과 실행 성능 개선

0.1.22 이후의 게임 호환성과 실행 성능 개선을 묶은 Alpha 업데이트입니다.

배포 채널: Alpha
앱 버전/빌드: 0.1.28/code29
심사 요청일: 2026-09-15 (한국 시간)
배포 상태: Google Play 알파 테스터에게 제공 중 · 전체 출시. Play Console의 최근 업데이트 시각은 2026-09-15 오후 3:58 (한국 시간)입니다.

### 개선 및 수정

- **지원 게임 추가:** 테일즈위버 이스핀·막시민·루시안칼츠편 LGT의 정확한 검증 파일을 앱에서 ‘지원됨’으로 표시합니다. 기존 9개를 포함해 지원 판정 파일은 12개입니다.
- **미니게임천국2:** 화면 갱신이 요청한 간격보다 늦어지던 타이머 처리를 수정했습니다. 대표 라운드에서 화면 변화와 조작, 최고 기록의 저장·앱 재실행 복구를 확인했습니다.
- **실행 성능:** 일부 게임에서 반복되는 처리 비용을 줄이고, 짧은 처리 지연 뒤 게임 시간 진행을 회복하도록 보완했습니다. 성능 차이는 게임과 기기에 따라 다릅니다.
- **이노티아 연대기2 KTF:** 시작과 새 게임 진입을 막던 호환 문제를 수정했습니다. 도입부·전투·주요 메뉴와 첫 저장 후 앱을 완전히 종료하고 다시 실행했을 때의 진행 복구를 확인했습니다. 이 게임의 최종 지원 판정은 아직 검증 중입니다.

### 확인 범위와 알려진 문제

정확한 검증 파일을 대상으로 대표 기능·조작·화면과 저장 복구를 확인했습니다. 모든 Android 기기나 다른 판본, 후반·엔딩까지 확인한 결과는 아닙니다.

테라의 타이틀 소리 끊김과 미니게임천국2의 일부 짧은 소리 지연은 남아 있습니다. 이노티아2 CASH 메뉴의 오프라인 연결 실패와 일부 소리 확인도 후속 작업입니다. 와일드프론티어2의 최종 소리 판정, 기존 리듬스타의 소리 간격·놈ZERO의 배경음 겹침 제보도 해결 완료로 처리하지 않았습니다.

기존 앱을 삭제하지 않고 Google Play에서 업데이트해 주세요. 게임 ZIP을 다시 받을 필요는 없으며 앱에는 게임 파일이 포함되지 않습니다. 새 버전 안내가 Play 제공보다 먼저 보일 수 있습니다.

테스트 참여: https://play.google.com/apps/testing/com.valiostudio.wipix
릴리즈 기록: https://github.com/hun99999/wipi-x-releases/releases

### English

This Alpha update combines game compatibility and execution performance improvements made since 0.1.22.

Channel: Alpha
Version/build: 0.1.28/code29
Submitted for review: September 15, 2026 (Korea time).
Status: Available to Google Play Alpha testers; fully rolled out. Play Console lists the latest update as September 15, 2026 at 15:58 KST.

### Improvements and fixes

- **Supported games:** The exact verified LGT files for TalesWeaver: Ispin, Maximin and Lucian now appear as Supported. Together with the previous nine, twelve game files have this status.
- **MiniGame Paradise 2:** Fixed timer handling that delayed screen updates beyond the requested interval. Representative rounds covered screen changes, controls, and best-score recovery after fully restarting the app.
- **Execution performance:** Reduced recurring processing costs in some games and improved game-time recovery after brief processing delays. Results vary by game and device.
- **Inotia Chronicles 2 (KTF):** Fixed compatibility issues blocking startup and new-game entry. Checked the prologue, battles, main menus, and progress recovery after the first save and a full app restart. Final Supported status is still under verification.

### Scope and known issues

Checks cover representative features, controls, display and save recovery for exact game files. They do not certify every Android device, different editions, late-game content or endings.

Title-screen audio stutter in Terra and some short audio delays in MiniGame Paradise 2 remain. The offline connection failure in Inotia 2's CASH menu and further audio checks are follow-up work. Wild Frontier 2 still awaits a final audio judgment; previously reported Rhythm Star audio gaps and overlapping music in Nom ZERO remain unresolved.

Update through Google Play without uninstalling the existing app. Existing game ZIPs remain usable and no games are bundled. The in-app update notice may appear before Play offers the new version.

Join testing: https://play.google.com/apps/testing/com.valiostudio.wipix
Release history: https://github.com/hun99999/wipi-x-releases/releases

## WIPI-X 0.1.22 — 호환·저장·터치 조작 개선

0.1.11 이후의 게임별 호환 수정과 저장 보호, 터치 조작·화면 배치 개선을 하나의 Alpha 업데이트로 제공합니다.

배포 채널: Alpha
앱 버전/빌드: 0.1.22/code23
심사 요청일: 2026-09-15 (한국 시간)
배포 상태: Google Play 알파 테스터에게 제공 중 · 전체 출시. Play Console의 최근 업데이트 시각은 2026-09-15 오전 9:13 (한국 시간)입니다.

### 개선 및 수정

- **지원 게임 추가:** 정확한 검증 파일의 이노티아 연대기 KTF, 검은방2·오셔너스·와일드프론티어1 LGT를 앱에서 ‘지원됨’으로 표시합니다. 기존 5개를 포함해 지원 판정 파일은 9개입니다.
- **저장 보호:** 게임 안에서 저장한 뒤 Android 홈 화면으로 이동하는 등 앱이 백그라운드로 전환될 때 저장 내용을 기기에 반영하도록 보완했습니다. 게임 내 저장과 정상 종료, 필요한 저장 백업을 계속 사용해 주세요.
- **게임별 기능:** 이노티아 KTF와 테일즈위버 막시민편의 새 저장 날짜, 검은방2의 키워드·프로필 열쇠 해금, 오셔너스의 소리와 CASH 상품, 와일드프론티어1·2의 로컬 아이템 기능을 보완했습니다. 실제 외부 결제나 통신사 청구는 발생하지 않습니다.
- **추가 호환 보완:** 와일드프론티어2의 실행 파일 처리와 테일즈위버 이스핀·막시민·루시안칼츠편의 문자·대사·메뉴·소리 및 이미지 처리를 수정했습니다. 이 게임들의 앱 내 최종 지원 판정은 아직 검증 대기입니다.
- **터치 조작:** 한 손가락으로 키를 누른 상태에서 다른 손가락이 닿은 뒤, 먼저 누른 손가락을 다른 키로 옮길 때 입력이 반영되지 않던 문제를 수정했습니다.
- **화면 배치:** 일부 기기의 넓은 뒤로 가기 제스처 영역 때문에 게임·라이브러리·설정 화면에 과도한 좌우 여백이 생기거나 양손 키패드 배치가 제한되던 문제를 수정했습니다. 게임의 원래 비율과 필수 시스템 영역은 유지합니다.
- **KTF 화면 처리:** 화면 복사에 쓰는 임시 메모리 할당을 줄였습니다. 일부 구간의 끊김을 모두 해결한 것은 아니며 게임·기기별 성능을 계속 확인합니다.

### 확인 범위와 알려진 문제

지원 판정은 정확한 게임 파일의 대표 실행·조작·화면·소리·저장 및 앱 재실행 복구 확인에 근거합니다. 다른 판본이나 모든 Android 기기, 후반·엔딩까지 확인한 결과는 아닙니다. 터치와 화면 배치는 자동 검사 및 테스트기기 확인을 포함하며, 제보된 ZTE 기기와 S24 Ultra의 Android 16에서는 아직 직접 확인하지 못했습니다.

미니게임천국2의 속도·입력 지연과 테라의 타이틀 소리 끊김은 확인 중입니다. 와일드프론티어2의 실제 소리 판정과 테일즈위버 3편의 최종 지원 등록도 남아 있습니다. 이전에 안내한 리듬스타의 소리 간격, 놈ZERO의 배경음 겹침 제보 등은 해결 완료로 처리하지 않았습니다.

기존 앱을 삭제하지 않고 Google Play에서 업데이트해 주세요. 게임 ZIP을 다시 받을 필요는 없으며, 앱에는 게임 파일이 포함되지 않습니다. 앱의 새 버전 안내가 Play 제공보다 먼저 보일 수 있습니다.

테스트 참여: https://play.google.com/apps/testing/com.valiostudio.wipix
릴리즈 기록: https://github.com/hun99999/wipi-x-releases/releases

### English

This Alpha update combines game compatibility fixes, save protection, touch input and screen layout improvements made since 0.1.11.

Channel: Alpha
Version/build: 0.1.22/code23
Submitted for review: September 15, 2026 (Korea time).
Status: Available to Google Play Alpha testers; fully rolled out. Play Console lists the latest update as September 15, 2026 at 09:13 KST.

### Improvements and fixes

- **Supported games:** The exact verified files for Inotia Chronicles (KTF), Black Room 2, Oceanus and Wild Frontier 1 (LGT) now appear as Supported. Together with the previous five, nine game files have this status.
- **Save protection:** In-game saves are written to device storage when the app moves to the background, such as when returning to Android Home. Continue saving inside the game, exiting normally and exporting backups when needed.
- **Game features:** Improved new save dates in Inotia (KTF) and TalesWeaver: Maximin, keyword and profile key unlocks in Black Room 2, audio and CASH items in Oceanus, and local item features in Wild Frontier 1 and 2. No external payment or carrier billing occurs.
- **Additional compatibility:** Fixed executable handling in Wild Frontier 2 and text, dialogue, menu, audio and image handling in TalesWeaver: Ispin, Maximin and Lucian. These games still await final Supported status in the app.
- **Touch controls:** Fixed missing key changes when the first finger slides to another key after a second finger has touched the keypad.
- **Screen layout:** Fixed excessive side margins and restrictions on split keypad layouts caused by wide back-gesture areas on some devices. This covers the game, library and settings screens while retaining the original game aspect ratio and required system areas.
- **KTF rendering:** Reduced temporary memory allocation during screen copies. This does not resolve every stutter; game and device performance checks continue.

### Scope and known issues

Supported status applies to exact game files checked for representative execution, controls, display, audio, saving and recovery after restarting the app. It does not certify different editions, every Android device, late-game content or endings. Touch and layout checks include automated tests and test devices; the reported ZTE device and S24 Ultra running Android 16 have not been tested directly.

Investigations continue for MiniGame Paradise 2 speed and input latency, and title-screen audio stutter in Terra. Wild Frontier 2 still awaits the final listening judgment, and the three TalesWeaver editions await final support registration. Previously reported issues, including Rhythm Star audio gaps and overlapping music in Nom ZERO, remain unresolved.

Update through Google Play without uninstalling the existing app. Existing game ZIPs remain usable and no games are bundled. The in-app update notice may appear before Play offers the new version.

Join testing: https://play.google.com/apps/testing/com.valiostudio.wipix
Release history: https://github.com/hun99999/wipi-x-releases/releases

## WIPI-X 0.1.11 — 호환 게임 추가와 소리·날짜 수정

붕어빵타이쿤3 KTF와 레전드오브마스터 LGT의 대표 기능 검증을 지원 게임 목록에 반영하고, 일부 게임 음악의 음 종료와 붕어빵타이쿤3의 날짜 처리를 수정했습니다.

배포 채널: Alpha
앱 버전/빌드: 0.1.11/code12
심사 요청일: 2026-09-13 (한국 시간)
배포 상태: 심사 요청 완료 · 제공 대기. 현재 제공이 확인된 버전은0.1.10입니다.

### 개선 및 수정

- 붕어빵타이쿤3 KTF와 레전드오브마스터 LGT를 지원 게임으로 표시합니다. 대표 플레이·주요 기능·소리·저장 및 재실행 복구를 확인한 정확한 게임 파일에 적용됩니다.
- 일부 SMAF 음악에서 같은 음을 반복한 뒤 종료 신호가 잘못 전달되어 음이 길게 남는 문제를 수정했습니다.
- 붕어빵타이쿤3 KTF에서 새로 획득하는 장사일기 기록에 기기의 날짜를 사용합니다. 이미 저장된 과거 기록은 유지합니다.

### 확인 범위와 알려진 한계

지원 판정은 대표 기능 검증 범위이며 전체 스토리·후반·엔딩·장시간 플레이 검증을 뜻하지 않습니다. 이번 소리 수정은 모든 게임의 음질·성능이나 리듬스타의 별도 무음 간격 문제를 해결했다는 뜻은 아닙니다.

테스트 참여: https://play.google.com/apps/testing/com.valiostudio.wipix
릴리즈 기록: https://github.com/hun99999/wipi-x-releases/releases

### English

This update adds Bungeoppang Tycoon 3 (KTF) and Legend of Master (LGT) to the supported game list after representative feature checks, and fixes note release in some game music and the date used by Bungeoppang Tycoon 3.

Channel: Alpha
Version/build: 0.1.11/code12
Submitted for review: September 13, 2026 (Korea time).
Status: Submitted; Play availability is pending. Version 0.1.10 is currently confirmed available.

### Improvements and fixes

- Bungeoppang Tycoon 3 (KTF) and Legend of Master (LGT) appear as supported for the exact game files verified through representative gameplay, key features, audio, saving and recovery after relaunch.
- Fixed some repeated SMAF notes continuing too long because their note-off events were assigned to an older fading voice.
- New business diary achievements in Bungeoppang Tycoon 3 (KTF) use the device date. Previously saved records are preserved.

### Scope and limitations

The support status covers representative feature checks, not complete stories, late-game content, endings or extended play sessions. The sound fix does not establish full audio compatibility for every game or resolve Rhythm Star's separate audio-gap issue.

Join testing: https://play.google.com/apps/testing/com.valiostudio.wipix
Release history: https://github.com/hun99999/wipi-x-releases/releases

## WIPI-X 0.1.10 — 축구·야구·메이플 호환 개선

2010슈퍼사커·2010프로야구의 로컬 G포인트 기능과 메이플스토리 도적편의 화면·속도 문제를 개선했습니다. 기존 0.1.9의 새 키패드 스킨과 플레이 기록도 함께 사용할 수 있습니다.

- **배포 채널:** Google Play 비공개 테스트(Alpha)
- **앱 버전 / 빌드 번호:** 0.1.10 / 11
- **심사 요청일:** 2026-09-12 (한국 시간)
- **Play 상태:** 심사 요청 완료 · 제공 대기. GitHub 기록을 먼저 게시하며, Play에 업데이트가 표시되기까지 시간이 걸릴 수 있습니다. 현재 제공이 확인된 버전은 0.1.9입니다.

### 개선 및 수정

- **2010슈퍼사커(LGT):** G포인트 구매가 실패하던 문제를 수정했습니다. 게임 안에서 선택한 수량의 포인트를 로컬로 반영하고 정상 저장·재실행으로 이어갑니다. 실제 통신사 청구나 외부 결제는 발생하지 않습니다.
- **2010프로야구(LGT):** G포인트 충전 오류를 수정했습니다. 로컬 충전 포인트로 아이템을 사용하고, 선수 능력치와 남은 포인트를 정상 저장·재실행으로 유지할 수 있습니다.
- **메이플스토리 도적편(KTF):** 메뉴를 열 때의 이미지 크기 제한, 작은 수련 맵에서 화면이 위아래로 흔들리는 문제, 게임 속도 ‘상’에서 지나치게 빨라지는 동작을 보정했습니다. ‘중’ 설정과 앱의 배속 선택은 유지합니다.
- **지원 판정:** 정확한 검증 파일의 2010슈퍼사커·2010프로야구·메이플스토리 도적편을 앱에서 ‘지원됨’으로 표시합니다. 제목이 같아도 다른 통신사나 다른 파일에는 같은 판정을 적용하지 않습니다.
- **레전드오브마스터(LGT):** 새 게임 대사가 비거나 읽기 전에 넘어가는 문제를 수정하고, 메뉴 목록을 읽고 비우는 처리 누락을 보완했습니다. 이 게임은 계속 검증 대기 상태입니다.

### 지원 범위와 알려진 문제

이번 지원 판정은 대표 플레이, 주요 기능과 정상 저장·재실행 확인에 근거합니다. 장기 플레이·후반·엔딩, 모든 기기의 일정한 속도·소리 품질을 보장하지 않습니다. 축구·야구의 일부 구간에는 프레임 지연과 소리 간격이 남을 수 있고, 온라인 랭킹·선물·서버 백업은 지원 범위 밖입니다. 메이플의 속도 보정은 원래 피처폰과 같은 속도임을 확인한 결과는 아닙니다.

레전드오브마스터의 이전 메뉴 오류는 제보 당시와 같은 버튼 순서를 확보하지 못했습니다. 대사 개선과 제한된 메뉴 보완을 전체 플레이 완료로 안내하지 않습니다.

리듬스타(KTF) 메인 화면의 소리 간격, 놈ZERO(LGT)의 배경음 겹침 제보, 하이브리드1(LGT)의 일부 기기 속도 저하와 게임 전환 후 간헐적 입력 무반응은 계속 확인 중입니다. 입력이 멈추면 게임을 정상 종료하고 앱을 완전히 종료한 뒤 다시 실행해 주세요.

기존 앱을 삭제하지 않고 같은 Google 계정으로 업데이트해 주세요. 이번 호환 교정은 앱 실행에 적용하며 기존 게임 ZIP을 다시 받을 필요가 없습니다. 앱에는 게임 파일이 포함되지 않습니다. 앱의 업데이트 안내가 Play 반영보다 먼저 보일 수 있습니다.
[테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md) · [문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

### English

WIPI-X 0.1.10 (build 11) improves local G-point features in 2010 Super Soccer and 2010 Pro Baseball, plus menus, camera movement and the high-speed setting in MapleStory: Thief Edition. It retains the keypad skins and play-time history introduced in 0.1.9.

- **Channel:** Google Play closed test (Alpha).
- **Submitted for review:** September 12, 2026 (Korea time).
- **Play status:** Submitted; availability is pending. These notes precede Play availability. Version 0.1.9 is currently confirmed available.

- **2010 Super Soccer (LGT):** Fixed failed G-point purchases. Selected points are granted locally and persist through normal saving and relaunching, without carrier billing or external payment.
- **2010 Pro Baseball (LGT):** Fixed G-point charging. Locally granted points can be spent on items, with player stats and remaining points preserved by normal saving and relaunching.
- **MapleStory: Thief Edition (KTF):** Fixed the menu image-size limit and camera shaking on a small training map; constrained excessive speed under the game's High setting. The Medium setting and app speed selection remain available.
- **Support status:** The exact verified files for those three games are marked Supported in the app. This does not cover different files or carrier editions with the same title.
- **Legend of Master (LGT):** Fixed empty dialogue or dialogue advancing before it could be read, and completed missing menu-list read/clear handling. The game remains pending verification.

Support decisions cover representative play, main features and normal save/relaunch checks. They do not certify long sessions, late-game content, endings, or consistent speed and audio quality on every device. Soccer and baseball may still show frame delays or audio gaps; online rankings, gifts and server backups are outside scope. MapleStory's speed adjustment has not been validated against original feature-phone timing.

The exact button sequence behind the previously reported Legend of Master menu error remains unavailable. Dialogue improvements and limited menu fixes do not establish full-game compatibility.

Investigations continue for main-screen audio gaps in Rhythm Star (KTF), reported overlapping music in Nom ZERO (LGT), low speed on some devices in Hybrid 1 (LGT), and intermittent input loss after switching games. If input stops, exit the game normally, fully close the app, and reopen it.

Update through Google Play using the same account without uninstalling the app. The compatibility corrections apply during execution, so existing game ZIPs do not need to be downloaded again. No games are bundled with the app. The in-app notice may appear before Play offers the update.
See the [testing guide](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english) and [support guide](https://github.com/hun99999/wipi-x-releases/blob/main/SUPPORT.md).

## WIPI-X 0.1.9 — 키패드 스킨·플레이 기록·조작 개선

피처폰·레트로 키패드의 새 스킨과 게임별 플레이 기록을 추가하고, 화면 배치와 키 입력 진동을 개선했습니다. 키패드 오버레이 불투명도는 0%까지 조절할 수 있습니다.

- **배포 채널:** Google Play 비공개 테스트(Alpha)
- **앱 버전 / 빌드 번호:** 0.1.9 / 10
- **심사 요청일:** 2026-09-12 (한국 시간)
- **Play 상태:** 심사 요청 완료 · 제공 대기. GitHub 기록을 먼저 게시하며, Play에서 업데이트가 표시되기까지 시간이 걸릴 수 있습니다. 현재 제공이 확인된 버전은 0.1.8입니다.

### 새로운 기능과 개선

- **새 스킨 4종:** 피처폰용 초콜릿 블랙·블루블랙 슬라이더·롤리팝 밀크와 레트로 그래파이트를 추가했습니다. 숫자키에는 작은 한글·영문 표기를 함께 제공합니다. 개별 버튼 그림을 배치하는 방식으로 화면 크기에 대응하며, 기존 공통·게임별 키매핑을 사용합니다.
- **플레이 기록:** 전체·게임별 누적 시간과 최근 7일의 일별 막대 그래프를 확인할 수 있습니다. 기록 목록에 게임 아이콘·제목을 표시하고 해당 게임의 상세 기록으로 연결합니다. 이번 버전부터 기록되는 플레이 시간을 기기 안에 저장합니다.
- **더 큰 가로 게임 화면:** 내장 레트로 스킨의 가로 배치에서 불필요한 상하 여백을 줄이고, 버튼 영역을 고려해 게임을 원래 비율로 확대합니다. 게임 비율·기기 화면·선택한 배치에 따라 여백은 남을 수 있습니다.
- **피처폰 키패드 간격:** 게임 표시 크기를 유지하면서 메뉴·통화·취소 키와 숫자키 사이의 간격을 다듬고, 접었을 때 나타나는 방향키·OK 한 줄을 중앙에 맞췄습니다.
- **키 입력 진동:** 설정이 켜져 있어도 피처폰·레트로 화면 키에서 진동이 나오지 않던 문제를 수정했습니다. 지원되는 짧은 진동 효과를 사용하고, 필요한 기기에는 짧은 기본 진동을 적용합니다. 키 입력 진동과 게임 진동은 별도 설정입니다.
- **불투명도 0–100%:** 오버레이 편집의 최저값을 20%에서 0%로 넓혔습니다. 0%에서는 버튼 그림이 보이지 않아도 해당 위치의 터치 입력은 유지됩니다. 방향키·숫자키 영역을 각각 조절하고 저장할 수 있습니다.
- **설정과 글자:** 설정 항목을 보기 쉽게 정리하고 일반 UI에 Pretendard를 적용했습니다. 기존 도트 영역과 앱의 기본 디자인 방향은 유지합니다.
- **USB 디버깅 안내:** 출시 앱에서 USB 디버깅이 켜진 것으로 감지되면 끈 뒤 다시 확인하도록 안내합니다. 기기 설정을 자동으로 변경하지 않으며, 운영체제가 상태를 제공하지 않는 경우에는 감지되지 않을 수 있습니다.

### 지원 범위와 알려진 문제

새 내장 스킨은 버튼 부품을 분리해 그리지만, 버튼마다 자유롭게 위치·크기를 편집하는 기능은 이번 버전에 포함되지 않습니다. 기존 오버레이 그룹 편집과 키매핑을 사용할 수 있습니다. 스킨 이미지는 화면에 필요한 해상도로 읽고 재사용하며, 이 개선이 모든 게임·기기의 일정한 성능을 보장하지는 않습니다.

리듬스타(KTF) 메인 화면의 소리 간격, 놈ZERO(LGT)의 배경음 겹침 제보, 하이브리드1(LGT)의 일부 기기 속도 저하와 게임 전환 후 간헐적 입력 무반응은 계속 확인 중입니다. 입력이 멈추면 게임을 정상 종료하고 앱을 완전히 종료한 뒤 다시 실행해 주세요.

Play 반영 뒤 기존 앱을 삭제하지 않고 같은 Google 계정으로 업데이트해 주세요. 앱의 업데이트 안내가 Play 반영보다 먼저 보일 수 있습니다. Play에 업데이트 버튼이 아직 없으면 이후 다시 확인해 주세요.
[테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md) · [문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

### English

WIPI-X 0.1.9 (build 10) adds phone and retro keypad skins and per-game play-time history, improves game layout and key haptics, and extends touch-overlay opacity down to 0%.

- **Channel:** Google Play closed test (Alpha).
- **Submitted for review:** September 12, 2026 (Korea time).
- **Play status:** Submitted; availability is pending. These notes are published before Play availability. Version 0.1.8 is currently confirmed available.

- **Four new skins:** Chocolate Black, Blueblack Slider and Lollipop Milk phone keypads, plus Retro Graphite. Number keys include small Korean and English legends. Separate button artwork adapts to different screen sizes and uses existing global/per-game mappings.
- **Play-time history:** Overall and per-game totals, daily bars for the last seven days, and a history list with each game's icon and title linked to its details. Play time recorded from this version onward stays on the device.
- **Larger landscape game display:** Built-in retro layouts reduce unnecessary vertical space and fit the game at its original aspect ratio around the controls. Some spacing can remain depending on the game, screen and chosen layout.
- **Phone keypad spacing:** Improved separation between menu/call/cancel keys and the number pad without shrinking the game display, and centered the folded direction/OK row.
- **Key haptics:** Fixed enabled key feedback producing no vibration on phone and retro controls. Uses a supported short effect or a brief fallback vibration. Key feedback and in-game vibration remain separate settings.
- **0–100% opacity:** Reduced the overlay editor's minimum from 20% to 0%. Fully transparent buttons remain touchable. Direction and number-pad groups can be adjusted and saved separately.
- **Settings and text:** Clearer settings organization and Pretendard for general UI text, retaining the existing pixel-text areas and overall app design.
- **USB debugging notice:** The release app asks users to disable USB debugging when it detects it as enabled, then check again. It never changes the device setting automatically. Detection may be unavailable when the operating system hides the status.

The new built-in skins use separate button artwork; moving and resizing each individual button freely is not included in this release. Existing overlay-group editing and key mapping remain available. Skin images are decoded at bounded resolutions and reused; performance still varies by game and device.

Investigations continue for main-screen audio gaps in Rhythm Star (KTF), reported overlapping music in Nom ZERO (LGT), low speed on some devices in Hybrid 1 (LGT), and intermittent input loss after switching games. If input stops, exit the game normally, fully close the app, and reopen it.

Update through Google Play using the same account without uninstalling the existing app. The in-app notice may appear before the update is available in Play; check again later if Play does not yet offer it.
See the [testing guide](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english) and [support guide](https://github.com/hun99999/wipi-x-releases/blob/main/SUPPORT.md).

## WIPI-X 0.1.8 — 피처폰 키패드 배치 수정

세로 피처폰 키패드에서 왼쪽으로 치우쳤던 십자키를 중앙으로 돌리고, 기능키를 양쪽 가장자리에 나누어 배치했습니다.

- **배포 채널:** Google Play 비공개 테스트(Alpha)
- **앱 버전 / 빌드 번호:** 0.1.8 / 9
- **심사 요청일:** 2026-09-12 (한국 시간)
- **Play 상태:** 심사 요청 완료 · 제공 대기. GitHub 기록을 먼저 게시하며, Play에서 업데이트가 표시되기까지 시간이 걸릴 수 있습니다.

### 수정 사항

- **중앙 십자키:** 기본 세로 피처폰 배치에서 방향키와 OK를 화면 중앙에 맞췄습니다. 클래식과 플랫 키패드에 함께 적용됩니다.
- **양쪽 기능키:** 왼쪽 가장자리에는 좌메뉴·통화를 위아래로, 오른쪽 가장자리에는 우메뉴·취소를 위아래로 배치했습니다. 십자키와의 간격을 확보합니다.
- **접기와 게임 화면:** 접었을 때의 기능키 한 줄과 숫자키, 작은 하단 여백은 유지합니다. 기본 배율의 게임 표시 크기와 비율도 유지됩니다.

레트로 스킨·공통/게임별 키매핑과 제노니아 저장 날짜 수정은 0.1.7의 개선을 이어갑니다. 앱 전체 디자인과 게임 엔진은 이번 배치 수정에서 변경하지 않았습니다.

### 알려진 문제와 업데이트

리듬스타(KTF) 메인 화면의 소리 간격, 놈ZERO(LGT)의 배경음 겹침 제보, 하이브리드1(LGT)의 일부 기기 속도 저하와 게임 전환 후 간헐적 입력 무반응은 계속 확인 중입니다. 입력이 멈추면 게임을 정상 종료하고 앱을 완전히 종료한 뒤 다시 실행해 주세요.

Play 반영 뒤 기존 앱을 삭제하지 않고 같은 Google 계정으로 업데이트해 주세요. 앱의 업데이트 안내가 Play 반영보다 먼저 보일 수 있습니다. Play에 업데이트 버튼이 아직 없으면 이후 다시 확인해 주세요.
[테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md) · [문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

### English

WIPI-X 0.1.8 (build 9) corrects the portrait phone keypad: the D-pad is centered again, with function keys placed at the left and right edges.

- **Channel:** Google Play closed test (Alpha).
- **Submitted for review:** September 12, 2026 (Korea time).
- **Play status:** Submitted; availability is pending. These GitHub notes are published before Play availability, so the update may not appear in Play yet.

- **Centered D-pad:** Direction keys and OK are centered in the default portrait layout, for both Classic and Flat keypads.
- **Function keys at the edges:** Left Menu above Call on the left; Right Menu above Cancel on the right, with space between each group and the D-pad.
- **Folding and game display:** Keeps the folded function-key row, number keys and small bottom spacing. The game display size and aspect ratio at the default scale are preserved.

The retro skins, shared global/per-game mappings and Zenonia save-date fixes from 0.1.7 remain included. This layout correction does not change the overall app design or game engine.

Investigations continue for main-screen audio gaps in Rhythm Star (KTF), reported overlapping music in Nom ZERO (LGT), low speed on some devices in Hybrid 1 (LGT), and intermittent input loss after switching games. If input stops, exit the game normally, fully close the app, and reopen it.

Update through Google Play using the same account, without uninstalling the existing app. The in-app notice may appear before the update is available in Play; check again later if Play does not yet offer an update.
See the [testing guide](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english) and [support guide](https://github.com/hun99999/wipi-x-releases/blob/main/SUPPORT.md).

## WIPI-X 0.1.7 — 레트로 스킨·키패드·저장 날짜 개선

레트로 게임기 모양의 화면 컨트롤러를 추가하고, 피처폰 키패드의 배치와 접기 기능을 개선했습니다. 제노니아 시리즈의 저장 슬롯 표시와 저장 날짜도 바로잡았습니다.

- **배포 채널:** Google Play 비공개 테스트(Alpha)
- **앱 버전 / 빌드 번호:** 0.1.7 / 8
- **심사 요청일:** 2026-09-12 (한국 시간)
- **Play 상태:** 심사 요청 완료 · 제공 대기. GitHub 기록을 먼저 게시하며, Play에서 업데이트가 표시되기까지 시간이 걸릴 수 있습니다.

### 새로운 기능과 개선

- **레트로 화면 컨트롤러:** WIPI-X 16-bit 실버 스킨과 지원 형식의 `.deltaskin` 가져오기를 제공합니다. 스킨 선택 화면에서 그림 버튼을 눌러 키매핑으로 바로 이동할 수 있습니다.
- **공유 키매핑:** 화면 컨트롤러는 기존 공통·게임별 게임패드 매핑을 그대로 사용합니다. 실제 컨트롤러를 연결하지 않아도 화면에서 설정할 수 있습니다.
- **피처폰 키패드:** 좌메뉴·우메뉴·통화·취소 버튼의 외형을 줄이고, 십자키와 떨어진 오른쪽에 모았습니다. 하단 여백도 조정해 작은 화면의 불필요한 빈 공간을 줄였습니다.
- **십자키 접기:** 오른쪽 위 화살표로 접으면 기능키 네 개가 한 줄로 정리되고 숫자키는 유지됩니다. 확보한 공간에 게임 화면을 비율에 맞춰 배치하며, 게임 크기를 줄이지 않고 여유가 있을 때만 방향키·OK를 한 줄로 표시합니다.
- **저장 슬롯과 날짜:** 제노니아1·2·3(LGT)에서 새로 저장할 때 실제 저장 날짜와 시간이 기록되도록 수정했습니다. 저장이 있는데 EMPTY로 보이던 제노니아2의 슬롯 표시도 수정했습니다. 기존 슬롯의 잘못된 날짜는 게임에서 다시 저장하면 갱신됩니다.
- **작은 화면과 성능:** 스킨 이미지는 필요한 크기로 읽고 재사용합니다. 키패드가 숨겨진 상태에서는 스킨을 불러오지 않으며, 큰 글자에서 매핑 설명이 잘리던 부분도 다듬었습니다.

### 지원 범위와 알려진 문제

외부 Delta 스킨은 SNES·NES·GB·GBC·GBA의 디지털 버튼과 지원되는 PNG/PDF 표현을 대상으로 합니다. DS 다중 화면, 아날로그 입력, 일부 효과와 표현은 지원하지 않습니다. 한 장으로 합쳐진 외부 스킨의 개별 버튼 위치·크기 편집도 포함하지 않습니다.

제노니아 저장 날짜 수정은 확인한 LGT 판본에 적용됩니다. 게임 내부 저장을 사용하며 임의 시점 저장 기능이 추가된 것은 아닙니다. 앱 전체 디자인은 유지합니다.

리듬스타(KTF) 메인 화면의 소리 간격, 놈ZERO(LGT)의 배경음 겹침 제보, 하이브리드1(LGT)의 일부 기기 속도 저하와 게임 전환 후 간헐적 입력 무반응은 계속 확인 중입니다. 입력이 멈추면 게임을 정상 종료하고 앱을 완전히 종료한 뒤 다시 실행해 주세요. 게임·기기·장면에 따른 성능 차이가 있으며 전체 진행이나 모든 기기의 호환을 보증하지 않습니다.

### 업데이트와 문제 제보

Play 반영 뒤 기존 앱을 삭제하지 않고 같은 Google 계정으로 업데이트해 주세요. 앱의 업데이트 안내가 Play 반영보다 먼저 보일 수 있습니다. Play에 업데이트 버튼이 아직 없으면 이후 다시 확인해 주세요.
[테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md) · [문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

### English

WIPI-X 0.1.7 (build 8) adds retro on-screen controller skins, improves the feature-phone keypad layout and folding controls, and corrects save-slot dates in the Zenonia series.

- **Channel:** Google Play closed test (Alpha).
- **Submitted for review:** September 12, 2026 (Korea time).
- **Play status:** Submitted; availability is pending. These GitHub notes are published before Play availability, so the update may not appear in Play yet.

- **Retro controller skins:** Includes WIPI-X 16-bit Silver and import of supported `.deltaskin` files. Tap a button in the skin editor to open its mapping.
- **Shared mappings:** On-screen controls use the existing global and per-game controller mappings. A physical controller is not required to edit them.
- **Phone keypad:** Smaller menu/call/cancel button artwork, grouped to the right with separation from the D-pad, and reduced excess bottom spacing on small screens.
- **Foldable D-pad:** The arrow above the controls folds the direction pad, places the four function keys in one row, and keeps the number keys. The game fits the available space at its original aspect ratio. A single-row direction/OK strip appears only when it fits without reducing the game image.
- **Save slots and dates:** New in-game saves in the verified LGT versions of Zenonia 1, 2 and 3 record the actual save date and time. Fixed Zenonia 2 showing EMPTY despite an existing save. Save again inside the game to refresh an older slot's incorrect date.
- **Small screens and rendering:** Skin images are decoded at bounded sizes and reused, and are not loaded when the keypad is hidden. Improved clipped mapping labels at larger text sizes.

External skin support covers digital controls and supported PNG/PDF representations for SNES, NES, GB, GBC and GBA. DS multi-screen layouts, analog controls, some effects and representations, and moving/resizing individual buttons within a combined skin image are not supported. The overall app design is retained; these changes do not add save states.

Existing investigations continue for main-screen audio gaps in Rhythm Star (KTF), reported overlapping music in Nom ZERO (LGT), low speed on some devices in Hybrid 1 (LGT), and intermittent input loss after switching games. If input stops, exit the game normally, fully close the app, and reopen it. Performance varies by game, device and scene; this is not a complete-playthrough or all-device compatibility certification.

Update through Google Play using the same account, without uninstalling the existing app. The in-app notice may appear before the update is available in Play; check again later if Play does not yet offer an update.
See the [testing guide](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english) and [support guide](https://github.com/hun99999/wipi-x-releases/blob/main/SUPPORT.md).

## WIPI-X 0.1.6 — 도트 UI와 라이브러리 조작 개선

라이브러리의 정렬과 보기 전환을 간편하게 만들고, 작은 화면부터 태블릿까지 도트 UI의 배치와 여백을 다듬었습니다. 일시정지 메뉴와 오디오 재개·종료 처리의 안정성도 개선했습니다.

- **배포 채널:** Google Play 비공개 테스트(Alpha)
- **앱 버전 / 빌드 번호:** 0.1.6 / 7
- **배포 확인일:** 2026-09-11 (한국 시간)

### 개선 및 수정

- **바로 바뀌는 정렬:** 별도 선택 화면으로 이동하지 않고 라이브러리에서 최근 실행순과 제목순을 바로 바꿀 수 있습니다. 그리드·목록 전환 버튼의 크기와 선택 표시도 맞췄습니다.
- **즐겨찾기:** 그리드 위에 겹치던 별 버튼을 정리했습니다. 게임을 길게 눌러 게임 정보에서 즐겨찾기를 추가·해제할 수 있으며, 목록형의 오른쪽 별 버튼은 유지합니다.
- **도트 UI:** 라이브러리·즐겨찾기·탐색에 도트 글꼴을 적용하고, 반투명 탐색 영역과 아이콘·글자의 정렬을 다듬었습니다. 밝은 테마와 어두운 테마를 모두 지원합니다.
- **작은 화면과 태블릿:** 작은 앱 창에서는 여백과 UI 크기를 더 촘촘하게 조정합니다. 큰 글자·짧은 가로·정사각형·태블릿 화면에서 목록 공간과 탐색 배치를 개선했습니다.
- **일시정지:** 메뉴를 아이콘 없는 도트 글꼴 버튼으로 통일하고 여백을 줄였습니다. 내용이 넘치면 스크롤바가 표시됩니다. 회전 후 종료 확인 버튼이 잘리던 문제도 수정했습니다.
- **오디오 안정성:** 소리를 재개하거나 종료할 때의 버퍼 처리와 동시 접근을 보강했습니다.

### 알려진 문제

리듬스타(KTF)는 메인 화면에서 소리 끊김이 남을 수 있습니다. 실제 플레이와 구분해 확인 중이며, 이번 업데이트가 모든 소리 간격을 해결했다는 뜻은 아닙니다.

놈ZERO(LGT)의 배경음이 겹친다는 제보는 재현과 원인 확인을 계속하고 있습니다. 하이브리드1(LGT)의 일부 기기에서 큰 속도 저하와 게임·기기·장면별 화면 갱신 간격도 남아 있습니다. 1차 테스트 대상31개의 전체 진행과 모든 기기에서 정상 동작을 보증하는 호환성 승격은 아닙니다.

게임 전환 뒤 입력이 반응하지 않는 현상도 조사 중입니다. 발생하면 게임을 정상 종료하고 앱을 완전히 종료한 뒤 다시 실행해 주세요.

### 업데이트와 문제 제보

기존 앱을 삭제하지 않고 같은 Google 계정의 Google Play에서 업데이트해 주세요. 0.1.5 이상은 **더보기 → 앱 업데이트**에서도 새 버전을 확인할 수 있습니다. 업데이트 안내에서 지금 안 함을 선택했다면 수동으로 확인해 주세요.
새 참여자는 [테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)를 따라 주세요.
[문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)에는 기기 모델, Android 버전, WIPI-X 버전, 게임·통신사와 재현 순서를 적어 주세요.

### English

WIPI-X 0.1.6 (build 7) simplifies library sorting and view switching, refines the pixel-style interface for small screens and tablets, and improves the pause menu and audio resume/close handling. This Google Play closed-test (Alpha) update was confirmed available on September 11, 2026.

- **Immediate sorting:** Switch between recently played and title order directly in the library. Grid/list buttons now have consistent sizing and selection states.
- **Favorites:** Removed the overlapping star button from grid tiles. Long-press a game to manage favorites in its information screen. The star button on the right of list rows remains available.
- **Pixel-style interface:** Applied the pixel font to the library, favorites and navigation, and refined translucent navigation surfaces and icon/text alignment in both light and dark themes.
- **Small screens and tablets:** More compact sizing and spacing in small app windows, with improved library space and navigation layouts for large text, short landscape windows, square screens and tablets.
- **Pause menu:** Unified actions as centered text buttons using the pixel font, reduced spacing, and kept the scrollbar visible when content overflows. Fixed clipped exit-confirmation buttons after rotation.
- **Audio stability:** Hardened buffer and concurrent-access handling when audio resumes or closes.

Rhythm Star (KTF) may still have audio gaps on its main screen; this is being investigated separately from active gameplay. This update does not resolve every audio gap.

A report of overlapping background music in Nom ZERO (LGT) is still under investigation. Hybrid 1 (LGT) remains significantly slow on some devices, and frame pacing can vary by game, device and scene. This update does not certify complete playthroughs or compatibility across all devices for the 31 first-phase titles.

We are also investigating an observed loss of input after switching games. If this occurs, exit the game normally, close the app completely, and reopen it.

Update through Google Play using the same account, without uninstalling the app. Version 0.1.5 and later also support manual checks under More → App update. Check manually if you previously skipped the update notice.
See the [testing guide](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english), [support guide](https://github.com/hun99999/wipi-x-releases/blob/main/SUPPORT.md) and [privacy policy](https://wipix.valiostudio.com/privacy/).

## WIPI-X 0.1.5 — 더 편한 화면과 터치 오버레이 편집

화면을 더 촘촘하게 정리하고, 키패드를 직접 움직여 설정할 수 있도록 개선했습니다. 앱을 새로 실행할 때 새 버전도 확인할 수 있습니다.

- **배포 채널:** Google Play 비공개 테스트(Alpha)
- **앱 버전 / 빌드 번호:** 0.1.5 / 6
- **배포 확인일:** 2026-09-10 (한국 시간)

### 개선 및 추가

- **화면과 탐색:** 작은 화면, 큰 글자, 가로 화면과 태블릿에 맞춰 배치와 여백을 조정했습니다. 앱 전반에 공통 픽셀 아이콘을 적용했습니다.
- **더보기:** 세 번째 탭에서 설정, 앱 업데이트, GitHub와 문제 제보에 접근할 수 있습니다. 설정은 하위 화면으로 이동해 조정합니다.
- **설정과 편집:** 불필요한 모달을 줄이고 선택 버튼과 스위치를 정리했습니다. 스크롤이 필요한 영역에는 스크롤바를 표시하며 적용 버튼을 쉽게 찾을 수 있도록 배치했습니다.
- **오버레이:** 가상 게임 화면에서 방향키와 숫자키를 드래그해 옮기고, 모서리 또는 두 손가락으로 크기를 바꿀 수 있습니다. 세로·가로 배치를 각각 조정하고 적용 전 변경을 취소할 수 있습니다.
- **업데이트 안내:** 앱을 새로 실행하면 공개 GitHub 릴리스 정보를 확인합니다. 새 버전이 있으면 Google Play로 이동하거나 지금 안 함을 선택할 수 있습니다. 건너뛴 버전의 자동 안내는 반복하지 않으며 더보기에서 직접 확인할 수 있습니다. 자동 다운로드와 설치는 하지 않습니다.

### 알려진 문제

하이브리드1(LGT)은 일부 기기의 실제 플레이에서 큰 속도 저하가 남아 있습니다. 게임·기기·장면별 화면 갱신과 소리 간격도 계속 확인 중입니다. 1차 테스트 대상 31개의 모든 진행과 모든 기기에서의 정상 동작을 보증하는 호환성 승격은 아닙니다.

게임 전환 뒤 입력이 반응하지 않는 현상도 조사 중입니다. 발생하면 게임을 정상 종료하고 앱을 완전히 종료한 뒤 다시 실행해 주세요.

### 업데이트와 문제 제보

기존 앱을 삭제하지 않고 같은 Google 계정의 Google Play에서 업데이트해 주세요. 0.1.4에는 새 업데이트 안내 기능이 없으므로 이번 업데이트는 Google Play에서 직접 확인해 주세요.
새 참여자는 [테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)를 따라 주세요.
[문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)에는 기기 모델, Android 버전, WIPI-X 버전, 게임·통신사와 재현 순서를 적어 주세요.
업데이트 조회의 정보 처리는 [개인정보처리방침](https://wipix.valiostudio.com/privacy/)에서 확인할 수 있습니다.

### English

WIPI-X 0.1.5 (build 6) makes the interface more compact and introduces direct touch editing of the virtual keypad. This Google Play closed-test (Alpha) update was confirmed available on September 10, 2026 (Korea time).

- **Interface and navigation:** Adjusted spacing and layouts for small screens, large text, landscape and tablets, with shared pixel icons throughout the app.
- **More tab:** Access settings, updates, GitHub and issue reporting from the third tab. Settings open as nested screens.
- **Settings and editors:** Reduced unnecessary dialogs, refined selection buttons and switches, and made scrollbars and apply actions easier to find.
- **Overlay editing:** Drag the direction and number pads on a virtual game screen. Resize them using a corner handle or two fingers, edit portrait and landscape separately, and cancel changes before applying them.
- **Update notices:** A fresh app launch checks public GitHub releases. Open Google Play to update or skip the offered version. Automatic notices do not repeat for a skipped version, while manual checks remain available under More. Updates are never downloaded or installed automatically.

Hybrid 1 (LGT) still runs significantly below normal speed on some devices. Frame pacing and audio gaps can vary by game, device and scene. This update does not certify complete playthroughs or compatibility across all devices for the 31 first-phase titles.

We are also investigating an observed loss of input after switching games. If this occurs, exit the game normally, close the app completely, and reopen it.

Install through Google Play using the same account, without uninstalling the existing app. Version 0.1.4 has no in-app update notice, so check Google Play directly for this update.
See the [testing guide](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english), [support guide](https://github.com/hun99999/wipi-x-releases/blob/main/SUPPORT.md) and [privacy policy](https://wipix.valiostudio.com/privacy/).

## WIPI-X 0.1.4 — 투구 화면·입력 반응 개선

2010프로야구의 투구 중 화면이 지워지던 문제와 일부 게임의 추가 입력 지연을 수정했습니다.
LGT 게임의 실행 부담을 줄이고 정상 종료 안내도 바로잡았습니다.

- **배포 채널:** Google Play 비공개 테스트(Alpha)
- **앱 버전 / 빌드 번호:** 0.1.4 / 5
- **배포 확인일:** 2026-09-10 (한국 시간)

### 개선 및 수정

- **2010프로야구(LGT):** 나만의리그 투수편에서 공을 던질 때 점수판과 관중석 일부가 지워지던 화면 갱신 문제를 수정했습니다.
- **버튼 반응:** 제노니아2 등 일부 LGT 게임에서 앞선 처리가 끝난 뒤에도 키 전달이 추가로 기다리던 지연을 줄였습니다.
- **실행 성능:** LGT 게임의 반복 연산과 함수 복귀 처리를 개선해 실행 부담을 줄였습니다.
- **정상 종료:** 게임 안에서 종료했을 때 저장 처리가 끝나기 전에 오류 안내가 나타나던 문제를 수정했습니다.

### 알려진 문제

하이브리드1(LGT)은 일부 기기의 실제 플레이에서 큰 속도 저하가 남아 있습니다.
게임·기기·장면별 화면 갱신과 소리 간격도 계속 확인 중입니다. 이번 개선은 1차 테스트 대상 31개의 모든 진행과 모든 기기에서의 정상 동작을 보증하는 호환성 승격이 아닙니다.

게임 전환 뒤 입력이 반응하지 않는 현상도 조사 중입니다. 발생하면 게임을 정상 종료하고 앱을 완전히 종료한 뒤 다시 실행해 주세요.

### 업데이트와 문제 제보

업데이트는 기존 앱을 삭제하지 않고 같은 Google 계정의 Google Play에서 설치해 주세요.
새 참여자는 [테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)를 따라 주세요.
[문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)에는 기기 모델,
Android 버전, WIPI-X 버전, 게임·통신사와 재현 순서를 적어 주세요.

### English

WIPI-X 0.1.4 (build 5) fixes disappearing graphics during pitching in 2010 Pro Baseball,
reduces an extra input-delivery delay in some LGT games, lowers runtime overhead,
and fixes a misleading error message on a normal game exit. This Google Play closed-test
(Alpha) update was confirmed available on September 10, 2026 (Korea time).

- **2010 Pro Baseball (LGT):** Fixed the scoreboard and parts of the stadium disappearing when throwing a pitch in My League's pitcher mode.
- **Input:** Reduced an extra wait before ready key events reached games such as Zenonia 2 (LGT).
- **Performance:** Reduced overhead in repeated operations and function returns in LGT games.
- **Normal exit:** Fixed an error message appearing before save completion when exiting through a game's own menu.

Hybrid 1 (LGT) still runs significantly below normal speed on some devices. Frame pacing
and audio gaps can also vary by game, device, and scene. This update does not certify
complete playthroughs or compatibility across all devices for the 31 first-phase titles.

We are also investigating an observed loss of input after switching games. If this occurs, exit the game normally, close the app completely, and reopen it.

Install updates through Google Play using the same account, without uninstalling the existing app.
New testers can follow the [testing guide](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english).
See the [support guide](https://github.com/hun99999/wipi-x-releases/blob/main/SUPPORT.md) to report issues.

## WIPI-X 0.1.3 — 조작 반응·소리·프레임 개선

게임의 화면 처리가 오래 걸릴 때 버튼 반응까지 지연되던 문제를 개선했습니다.
슈퍼액션히어로3·액션퍼즐패밀리3의 실행 부담과 일부 게임의 소리 누락·끊김도 줄였습니다.

- **배포 채널:** Google Play 비공개 테스트(Alpha)
- **앱 버전 / 빌드 번호:** 0.1.3 / 4
- **배포 확인일:** 2026-09-09 (한국 시간)

### 개선 및 수정

- **버튼 반응:** 게임의 무거운 화면 처리 때문에 화면 키패드와 입력 전달이 함께 기다리던 문제를 수정했습니다.
- **프레임과 실행 성능:** 슈퍼액션히어로3·액션퍼즐패밀리3(LGT)의 실행 처리를 개선하고, 템페스트(LGT)의 반투명 화면 효과에서 발생하던 큰 속도 저하를 줄였습니다.
- **소리 끊김:** 일부 Android 기기에서 출력 버퍼에 쌓인 소리가 버려지던 문제를 수정했습니다.
- **누락된 효과음:** 질주쾌감스케쳐1·2(KTF)에서 일부 내장 음원이 재생되지 않던 문제를 수정했습니다.

### 알려진 문제

하이브리드1(LGT)은 일부 기기의 실제 플레이에서 큰 속도 저하가 남아 있습니다.
게임·기기·장면별 화면 갱신과 소리 간격도 계속 확인 중입니다. 이번 개선은 1차 테스트 대상
31개의 모든 진행과 모든 기기에서의 정상 동작을 보증하는 호환성 승격이 아닙니다.

### 업데이트와 문제 제보

업데이트는 기존 앱을 삭제하지 않고 같은 Google 계정의 Google Play에서 설치해 주세요.
새 참여자는 [테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)를 따라 주세요.
[문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)에는 기기 모델,
Android 버전, WIPI-X 버전, 게임·통신사와 재현 순서를 적어 주세요.

### English

WIPI-X 0.1.3 (build 4) improves input responsiveness during heavy rendering, reduces
processing overhead in Super Action Hero 3 and Action Puzzle Family 3, and addresses
missing effects and audio dropouts in some games. This Google Play closed-test (Alpha)
update was confirmed available on September 9, 2026 (Korea time).

- **Input:** Fixed input delivery and the on-screen keypad waiting for long game rendering operations.
- **Performance:** Improved execution in Super Action Hero 3 and Action Puzzle Family 3 (LGT), and reduced major slowdowns during translucent effects in Tempest (LGT).
- **Audio dropouts:** Fixed queued audio being discarded on some Android devices.
- **Missing effects:** Restored playback of some embedded sounds in Speed Sketcher 1 and 2 (KTF).

Hybrid 1 (LGT) still runs significantly below normal speed on some devices. Frame pacing
and audio gaps can also vary by game, device, and scene. This update does not certify
complete playthroughs or compatibility across all devices for the 31 first-phase titles.

Install updates through Google Play using the same account, without uninstalling the existing app.
New testers can follow the [testing guide](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english).
See the [support guide](https://github.com/hun99999/wipi-x-releases/blob/main/SUPPORT.md) to report issues.

## WIPI-X 0.1.2 — 소리와 실행 성능 개선

일부 게임에서 소리가 나오지 않던 문제를 수정하고, 게임 진행 중 속도 저하와 프레임
끊김을 줄였습니다. 장시간 실행할 때 임시 데이터가 계속 쌓이던 문제도 개선했습니다.

- **배포 채널:** Google Play 비공개 테스트(Alpha)
- **앱 버전 / 빌드 번호:** 0.1.2 / 3
- **배포 확인일:** 2026-09-09 (한국 시간)

### 개선 및 수정

- **소리 재생:** 일부 LGT 게임에서 배경음과 효과음이 나오지 않던 문제를 수정했습니다.
- **실행 성능:** 게임 진행 중 불필요한 처리 부담을 줄여 속도 저하와 프레임 끊김을 완화했습니다.
- **장시간 실행:** 사용이 끝난 임시 문자열 데이터를 회수해 메모리 누적으로 게임이 종료되는 문제를 개선했습니다.

### 업데이트와 문제 제보

업데이트는 기존 앱을 삭제하지 않고 같은 Google 계정의 Google Play에서 설치해 주세요.
새 참여자는 [테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)를 따라 주세요.

[문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)에는 기기 모델,
Android 버전, WIPI-X 버전, 게임·통신사와 재현 순서를 적어 주세요.

### English

WIPI-X 0.1.2 (build 3) fixes missing audio in some games, reduces runtime overhead that
caused slowdowns and uneven frame delivery, and improves memory use during extended play.
This Google Play closed-test (Alpha) update was confirmed available on September 9, 2026 (Korea time).

- **Audio:** Fixed missing background music and sound effects in some LGT games.
- **Performance:** Reduced unnecessary processing during gameplay to ease slowdowns and frame stutter.
- **Extended play:** Reclaim temporary string data that is no longer in use to reduce game exits caused by memory accumulation.

Install updates through Google Play using the same account, without uninstalling the existing app.
New testers can follow the [testing guide](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english).
See the [support guide](https://github.com/hun99999/wipi-x-releases/blob/main/SUPPORT.md) to report issues.

## WIPI-X 0.1.1 — 실행 안정성과 성능 개선

게임 중 연속으로 키를 누르거나 효과가 표시될 때 화면이 끊기는 현상을 줄였습니다.
이름 변경·캐릭터 생성 중 게임이 종료되는 문제와, 게임을 종료한 뒤에도 저장 파일을
내보낼 수 없던 문제를 수정했습니다.

- **배포 채널:** Google Play 비공개 테스트(Alpha)
- **앱 버전 / 빌드 번호:** 0.1.1 / 2
- **배포 확인일:** 2026-09-09 (한국 시간)
- **심사 요청일:** 2026-09-09 (한국 시간)

### 개선 및 수정

- **프레임과 실행 성능:** 리듬스타(KTF) 등에서 연속 키 입력과 효과 처리 중 화면 갱신이
  지연되는 현상을 개선했습니다.
- **이름 변경:** 액션퍼즐패밀리1(KTF)의 결과 화면에서 기존 이름 사용 여부에 ‘아니오’를
  선택해 이름을 바꾸려 하면 게임이 종료되는 문제를 수정했습니다.
- **캐릭터 생성:** 제노니아2(LGT)에서 새 캐릭터를 생성하는 도중 게임이 종료되는 문제를
  수정했습니다.
- **재실행 안정성:** 이전 실행의 오류가 다음 게임 실행에 영향을 주는 일부 경로를 수정했습니다.
- **저장 백업:** 게임을 정상 종료한 뒤에도 ‘게임을 정상 종료하고 다른 파일 작업이 끝난 뒤
  저장 관리를 이용해 주세요’라는 안내와 함께 내보내기가 차단되는 문제를 수정했습니다.

### 업데이트와 문제 제보

기존 테스터는 같은 Google 계정의 Google Play에서 0.1.1로 업데이트할 수 있습니다. 업데이트를 위해 기존 앱을 삭제할 필요는 없습니다. 새 참여자는
[테스트 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md)를
따라 주세요. 앱을 삭제하거나 데이터를 지우기 전에 필요한 저장을 앱 바깥에 백업해 주세요.

[문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)에는 기기 모델,
Android 버전, WIPI-X 버전, 게임·통신사와 재현 순서를 적어 주세요. 게임 원본·저장 파일·
개인정보는 공개 이슈에 첨부하지 마세요.

### English

WIPI-X 0.1.1 (build 2) reduces delayed frame updates during rapid input and visual effects,
fixes crashes during name editing and character creation, and fixes save export after a normal
game exit. This Google Play closed-test (Alpha) update was confirmed available on September 9,
2026 (Korea time), the same date the review request was submitted.

- **Performance:** Improved frame delivery during rapid input and effects in KTF games,
  including Rhythm Star.
- **Name editing:** Fixed a crash when selecting “No” to change the result name in
  Action Puzzle Family 1 (KTF).
- **Character creation:** Fixed a crash during new character creation in Zenonia 2 (LGT).
- **Restart stability:** Fixed some paths where an earlier error affected the next game launch.
- **Save backup:** Fixed save export being blocked by a message asking users to exit the game
  and finish other file operations, even after the game had already exited normally.

Existing testers can update to 0.1.1 through Google Play using the same account.
There is no need to uninstall the existing app to update. New testers can follow
the [testing guide](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english).
Back up important saves outside the app before uninstalling or clearing app data. See the
[support guide](https://github.com/hun99999/wipi-x-releases/blob/main/SUPPORT.md) to report issues.

## WIPI-X 0.1.0 — 첫 알파 테스트

WIPI-X의 첫 비공개 테스트를 시작했습니다. KTF·LGT WIPI 게임을 Android에서 실행하고, 화면 키패드와 게임패드로 조작할 수 있습니다.

- **배포 채널:** Google Play 비공개 테스트(Alpha)
- **앱 버전 / 빌드 번호:** 0.1.0 / 1
- **배포 확인일:** 2026-09-09 (한국 시간)
- **심사 요청일:** 2026-09-08
- **테스트 대상:** 대한민국의 만 18세 이상 사용자, Android 8.0 이상

### 이번 버전에서 사용할 수 있는 기능

- **게임 가져오기:** KTF·LGT 게임 파일을 여러 개 선택하거나 지정한 폴더에서 새 파일을 찾습니다.
- **피쳐폰 키패드:** 클래식·플랫 디자인과 가로·세로 배치를 제공합니다. 키패드를 숨겨 게임패드로 플레이할 수도 있습니다.
- **문자 입력:** 게임 속 이름 입력 등에 천지인 한글·영문 반복 누르기를 사용합니다.
- **게임패드:** 레트로·Xbox·PlayStation 배열과 공통·게임별 키매핑을 제공합니다. 매핑 화면에서 누른 버튼을 표시하며 RG Rotate의 L2·R2 디지털 입력을 지원합니다.
- **화면과 속도:** 화면 비율을 유지한 확대, 0.5–4배속, 라이트·다크·시스템 테마, 상태바와 진동을 설정합니다.
- **저장 백업:** 게임별 저장 내보내기·가져오기를 제공합니다. 앱 삭제나 데이터 지우기 전에 필요한 저장을 앱 바깥에 보관할 수 있습니다.
- **개인정보처리방침:** 앱 정보에서 오프라인으로 읽을 수 있습니다.

### 호환성과 알려진 제한

- 1차 테스트 대상은 **31개(KTF 18개 · LGT 13개)**입니다. 기존 28개에 리듬스타(KTF)·2010프로야구(LGT)·템페스트(LGT)를 포함합니다.
- 대상 선정은 전체 게임 진행이나 모든 기기에서의 정상 동작을 보증하지 않습니다. 게임·기기에 따라 실행, 문자 입력, 저장, 화면·소리 반응에 문제가 있을 수 있으며 테스트를 통해 확인하고 있습니다.
- 게임 파일은 앱에 포함되어 있지 않습니다. 이용 권한이 있는 파일을 직접 준비해 주세요. 게임 한 개짜리 ZIP은 압축을 풀지 않고 가져올 수 있습니다.
- 자세한 대상과 확인 범위는 [호환성 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/COMPATIBILITY.md)에서 확인하세요.

### 설치와 문제 제보

1. [WIPI-X 테스트 그룹](https://groups.google.com/g/wipi-x-testers/about)에 가입합니다.
2. **같은 Google 계정**으로 [Google Play 테스트 참여](https://play.google.com/apps/testing/com.valiostudio.wipix)를 신청합니다.
3. 참여 페이지의 Google Play 링크로 설치합니다. 앱 설치와 업데이트는 Google Play에서만 제공합니다.

[자세한 참여 안내](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md) · [문제 제보](https://github.com/hun99999/wipi-x-releases/issues/new/choose)

제보에는 기기 모델, Android 버전, WIPI-X 버전, 게임·통신사와 재현 순서를 적어 주세요. 게임 원본·저장 파일·개인정보는 공개 이슈에 첨부하지 마세요.

### English

WIPI-X 0.1.0 (build 1) is the first Google Play closed test (Alpha), confirmed available on September 9, 2026 (Korea time). It was submitted for review on September 8. The test is configured for users aged 18 or older in South Korea, on Android 8.0 or later.

This version includes KTF/LGT file import and folder scanning; classic and flat keypads; portrait and landscape layouts; Korean Cheonjiin and multi-tap English input; configurable retro, Xbox, and PlayStation controller layouts; live mapping feedback and RG Rotate L2/R2 input; playback speed, themes, status-bar and vibration settings; per-game save export/import; and an offline privacy policy in app information.

The initial roster contains 31 games (18 KTF and 13 LGT), including Rhythm Star, 2010 Pro Baseball, and Tempest. Roster inclusion does not establish full compatibility. Execution, text input, saves, graphics, and audio may vary by game and device. The app does not include game files.

Join the [testers group](https://groups.google.com/g/wipi-x-testers/about), [opt in to the Google Play test](https://play.google.com/apps/testing/com.valiostudio.wipix) using the same account, and install through Google Play. See the [testing guide](https://github.com/hun99999/wipi-x-releases/blob/main/docs/TESTING.md#english) and [support guide](https://github.com/hun99999/wipi-x-releases/blob/main/SUPPORT.md) for details.
