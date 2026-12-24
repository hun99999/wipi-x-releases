# WIPI-X 판본별 호환성

[프로젝트 홈](../README.md) · [전체 게임 카탈로그](https://wipix.valiostudio.com/ko/games/)

## 독립 엔진 0.1.122

- 새로 시작하는 KTF 게임에는 실제 휴대전화 번호 대신 가상 번호를 제공합니다. 기존 저장과 이전 백업은 게임에 전달하던 번호 정보를 그대로 유지합니다.
- 가상 번호를 사용하는 KTF 게임의 새 백업은 0.1.122 이상에서 복원하세요.

- New KTF games receive a virtual phone number. WIPI-X does not read your real number. Existing saves and older backups keep the phone number information the game received before.
- Use version 0.1.122 or later to restore new KTF backups that use a virtual number.

## 독립 엔진 0.1.121

- [테일즈위버 루시안칼츠편](https://wipix.valiostudio.com/ko/games/talesweaver-lucian-kaltz/#results-121)의 일부 LGT판이 첫 화면 전에 종료되던 문제를 고쳤습니다. RG Rotate에서 처음 실행한 뒤 약 1.5초 만에 첫 화면이 나타났습니다. 빈 저장 슬롯과 캐릭터 유형을 선택하고 첫 대화까지 진행했습니다. 이후 챕터와 엔딩은 확인하지 않았습니다.

We fixed a startup crash in some LGT editions of [TalesWeaver: Lucian Kaltz](https://wipix.valiostudio.com/en/games/talesweaver-lucian-kaltz/#results-121). On the RG Rotate, the first screen appeared in about 1.5 seconds. We selected an empty save slot and a character type, then reached the first dialogue. Later chapters and the ending remain untested.

## 독립 엔진 0.1.120

- [영웅서기 1](https://wipix.valiostudio.com/ko/games/heroes-lore-1/#results-120)(KTF)에서 캐릭터를 선택한 뒤 게임을 불러오는 시간이 두 기기에서 약 9초에서 약 4초로 줄었습니다. 방과 마을 사이 이동 시간도 짧아졌습니다.
- [테일즈위버 루시안칼츠편](https://wipix.valiostudio.com/ko/games/talesweaver-lucian-kaltz/#results-120)(LGT)에서 새 게임을 시작하고 저장 슬롯과 캐릭터 유형을 고른 뒤 첫 대화까지 진행했습니다.
- [슈퍼액션히어로 3](https://wipix.valiostudio.com/ko/games/super-action-hero-3/#results-120)(LGT)의 같은 전투 구간에서 화면이 멈춘 최장 시간이 902ms에서 308ms로 줄었습니다. 전투 중 끊김은 일부 남아 있습니다.

In [Heroes Lore 1](https://wipix.valiostudio.com/en/games/heroes-lore-1/#results-120) (KTF), loading after character selection fell from about nine seconds to about four on two devices. We reached the first dialogue in [TalesWeaver: Lucian Kaltz](https://wipix.valiostudio.com/en/games/talesweaver-lucian-kaltz/#results-120) (LGT). In the same combat sequence in [Super Action Hero 3](https://wipix.valiostudio.com/en/games/super-action-hero-3/#results-120) (LGT), the longest pause fell from 902 ms to 308 ms. Some pauses remain.

## 독립 엔진 0.1.119

[2010프로야구](https://wipix.valiostudio.com/ko/games/gamevil-baseball-2010/#results-119)(LGT)에서 이전 저장으로 최근 게임을 불러와 첫 투구까지 확인했습니다. 원작의 통신 인증 실패 안내가 표시될 수 있습니다. 시험한 판본에서는 안내를 확인한 뒤 메인 메뉴로 진행했습니다.

표준 규격의 KTF·LGT WIPI, SKT(SKVM), 자바(J2ME MIDP), 자바 기반 WIPI 게임 파일(`.zip`, `.jar`, `.wipix`)은 실기 확인 목록에 없는 판본이라도 게임함에 넣어 직접 실행하고 진행 기록을 백업할 수 있습니다.

홈페이지의 [지원 게임 목록](https://wipix.valiostudio.com/ko/games/?release=first)(290종 313판본)은 WIPI-X 실기기에서 실행·플레이 범위를 직접 확인한 판본을 안내합니다. 같은 제목이라도 통신사나 파일 내용, 원작의 가입자 인증·DRM 여부에 따라 동작이 다를 수 있습니다.

Standard KTF and LGT WIPI, SKT (SKVM), J2ME (MIDP), and Java-based WIPI game files (`.zip`, `.jar`, `.wipix`) can now be imported, played, and backed up even if they are not on the tested list. The [tested catalog](https://wipix.valiostudio.com/en/games/?release=first) (313 editions across 290 games) tracks hardware-verified editions and tested gameplay scopes. Behavior may still vary by carrier edition, DRM encryption, or original carrier authentication checks.

## 독립 엔진 0.1.97

첫 정식 버전은 기존 1차 6종과 추가 7종, 총 13개 판본을 지원합니다. 같은 제목이라도 통신사와 버전이 다르면 검증 범위가 달라집니다. [기존 6종](https://wipix.valiostudio.com/ko/#first-release) · [추가 7종의 버전과 확인한 플레이 구간](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.97)

The first production version supports 13 editions, including the six first-wave editions and seven additions. Check the carrier and version to match your game with its tested gameplay. [Original six editions](https://wipix.valiostudio.com/en/#first-release) · [Seven additions and their tested scope](https://github.com/hun99999/wipi-x-releases/releases/tag/v0.1.97)

## 독립 엔진 0.1.95

이번 비공개 Alpha의 1차 대상은 정확한 게임 판본 6종입니다. 홈페이지에서 보유한 파일의 판본과 실기에서 확인한 플레이 구간을 대조하세요. 구판 0.1.35에서 지원됨으로 표시한 14개 파일에는 새 엔진이 아직 실행할 수 없는 판본도 있습니다. [1차 대상 6종과 검증 범위](https://wipix.valiostudio.com/ko/#first-release)

The independent engine in 0.1.95 targets six specific editions in this closed Alpha. Check the edition you own and the gameplay tested for it. Some of the fourteen files marked Supported on the previous engine are still unsupported in this version. [First-wave editions and tested gameplay](https://wipix.valiostudio.com/en/#first-release)

<details>
<summary>구판 0.1.35의 호환성 기록 · Compatibility on the previous engine (September 2026)</summary>

갱신: 2026-09-16

1차 대상은 **31개(KTF 18개 · LGT 13개)**입니다. 기존 28개에 **리듬스타(KTF), 2010프로야구(LGT), 템페스트(LGT)**를 포함했습니다. 아래 목록은 초기 선정 기록입니다. **0.1.35는 정확히 검증한 2010슈퍼사커(LGT)·2010프로야구(LGT)·메이플스토리 도적편(KTF)·레전드오브마스터(LGT)·붕어빵타이쿤3(KTF)·이노티아 연대기(KTF)·검은방2(LGT)·오셔너스(LGT)·와일드프론티어1(LGT)·테일즈위버 이스핀편(LGT)·막시민편(LGT)·루시안칼츠편(LGT)·미니게임천국 2(KTF)·이노티아 연대기 2(KTF) 14개 파일을 지원됨으로 표시합니다.** 그 밖의 최종 판정은 대기 중입니다. 대표 플레이·주요 기능·정상 저장과 재실행을 확인했으며, 모든 Android 기기·전체 진행·엔딩을 확인한 결과는 아닙니다. [0.1.35 릴리즈 노트](UPDATES.md)의 범위와 알려진 문제를 확인하세요. **0.1.35 (Alpha)**는 심사 요청을 완료했으며 Play 제공을 기다리고 있습니다. 현재 제공이 확인된 버전은 **0.1.33**입니다.

1차는 시작 목록입니다. 이후에도 게임을 추가하고, 확인한 파일과 앱 버전을 기준으로 호환 결과를 누적합니다. 파일의 `_wipiX호환.zip` 이름이나 다운로드 제공 여부만으로 최종 지원을 판정하지 않습니다.

같은 이름의 게임도 통신사·판본·파일 내용에 따라 동작이 다릅니다. 대상에 포함되지 않은 게임이나 다른 통신사 판본의 호환성을 이 목록으로 판단하지 마세요. SKT는 현재 앱의 지원 대상이 아닙니다.

| 통신사 | 게임 | 현재 상태 |
| --- | --- | --- |
| KTF | 놈3 | 검증 중 |
| KTF | 놈투 | 검증 중 |
| KTF | 던전앤파이터 | 검증 중 |
| KTF | 던전앤파이터 거너편 | 검증 중 |
| KTF | 던전앤파이터 격투가편 | 검증 중 |
| KTF | 리듬스타 | 검증 중 |
| KTF | 미니게임천국 1 | 검증 중 |
| KTF | 미니게임천국 2 | 0.1.35 지원됨 — 정확한 검증 파일 |
| KTF | 미니게임천국 4 | 검증 중 |
| KTF | 액션퍼즐패밀리 1 | 검증 중 |
| KTF | 영웅서기 1 | 검증 중 |
| KTF | 영웅서기 2 | 검증 중 |
| KTF | 영웅서기 3 | 검증 중 |
| KTF | 영웅서기 4 | 검증 중 |
| KTF | 영웅서기 Zero | 검증 중 |
| KTF | 질주쾌감스케쳐 1 | 검증 중 |
| KTF | 질주쾌감스케쳐 2 | 검증 중 |
| KTF | 크로노스윙 | 검증 중 |
| LGT | 2010프로야구 | 0.1.10 지원됨 — 정확한 검증 파일 |
| LGT | 놈ZERO | 검증 중 |
| LGT | 레전드오브마스터 | 0.1.11 지원됨 — 정확한 검증 파일 |
| LGT | 슈퍼액션히어로 1 | 검증 중 |
| LGT | 슈퍼액션히어로 3 | 검증 중 |
| LGT | 액션퍼즐패밀리 3 | 검증 중 |
| LGT | 액션퍼즐패밀리 4 | 검증 중 |
| LGT | 제노니아 1 | 검증 중 |
| LGT | 제노니아 2 | 검증 중 |
| LGT | 제노니아 3 | 검증 중 |
| LGT | 템페스트 | 검증 중 |
| LGT | 하이브리드 1 | 검증 중 |
| LGT | 하이브리드 2 | 검증 중 |

호환 결과가 확정되면 기준 앱 버전, 검증한 판본과 알려진 제한을 함께 안내합니다. 이 문서는 게임 파일이나 다운로드 링크를 포함하지 않습니다.

## 추가로 확인한 게임

초기 목록 외에2010슈퍼사커(LGT)·메이플스토리 도적편(KTF)·붕어빵타이쿤3(KTF)·이노티아 연대기(KTF)·검은방2(LGT)·오셔너스(LGT)·와일드프론티어1(LGT)·테일즈위버 이스핀편(LGT)·막시민편(LGT)·루시안칼츠편(LGT)·이노티아 연대기 2(KTF)의 정확한 검증 파일도 지원 목록에 반영했습니다.

## English

The initial test roster contains **31 entries: 18 KTF and 13 LGT**. Rhythm Star (KTF), 2010 Pro Baseball (LGT), and Tempest (LGT) have been added to the previous 28. Version **0.1.35 marks the exact verified files for 2010 Super Soccer (LGT), 2010 Pro Baseball (LGT), MapleStory: Thief Edition (KTF), Legend of Master (LGT), Bungeoppang Tycoon 3 (KTF), Inotia Chronicles (KTF), Black Room 2 (LGT), Oceanus (LGT), Wild Frontier 1 (LGT), TalesWeaver: Ispin, Maximin and Lucian (LGT), MiniGame Paradise 2 (KTF), and Inotia Chronicles 2 (KTF) as Supported**. Other final decisions remain pending. This covers representative play, main features, normal saving and relaunching, without certifying complete playthroughs or every Android device. Version 0.1.35 has been submitted for review and is awaiting Play availability. Version 0.1.33 is currently confirmed available. See the [release notes](UPDATES.md) for scope and limitations. SKT is not currently supported by the app.

Compatibility depends on the exact game file, carrier edition, and WIPI-X version. The website's broader game catalog is a reference archive and does not imply that all listed titles are supported.

More games will be added as verification progresses. A compatibility filename suffix or a download link does not by itself confirm support.

</details>
