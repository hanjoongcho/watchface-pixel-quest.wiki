> **이 위키는 열람용 미러입니다.** 정본(SSOT)은 저장소에 커밋된 문서입니다: [README.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/README.md), [README_ko.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/README_ko.md), [SPEC.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/SPEC.md). 이 페이지와 저장소 문서가 어긋나면 저장소 문서가 기준입니다.

[English](Home) | **한국어**

# Pixel Quest 워치페이스 위키

**갤럭시 워치 7**을 위한 레트로 픽셀 RPG 워치페이스입니다. APK 하나에 **맵 스킨 여섯 가지** — **숲 마을**, **해변 등대**, **설산 오두막**, **사막 오아시스**, **우주 기지**, **벚꽃 마을** — 를 담아 워치의 **꾸미기(Customize)** 에서 고릅니다. **Wear OS 5 이상**을 위한 **Watch Face Format(WFF) v2**로 만들었고, 워치가 XML·픽셀 아트 맵 여섯 장·캐릭터 프레임·아이콘·폰트 하나로 직접 그리며 실행 코드는 없습니다.

| 항목 | 내용 |
| --- | --- |
| 최신 릴리스 | [v0.1.3](https://github.com/hanjoongcho/watchface-pixel-quest/releases/tag/v0.1.3) (`versionCode 4`) |
| 패키지 | `me.blog.korn123.watchface.pixelquest` |
| 요구 사항 | 갤럭시 워치 7, 또는 **Wear OS 5 이상** 워치 (WFF 버전 2, `minSdk 34`) |
| 형식 | Watch Face Format(WFF) v2 — 선언형 XML만, `android:hasCode="false"` |
| 캔버스 | 450 × 450, 원형 디스플레이 |
| 라이선스 | GPL-3.0 |
| 저장소 | [hanjoongcho/watchface-pixel-quest](https://github.com/hanjoongcho/watchface-pixel-quest) |

## 여섯 개의 맵과 하늘 4단계

어느 맵에서든 캐릭터가 같은 길을 따라 좌하단 출발지에서 우상단 도착지로 걸어가고, 세 개의 체크포인트 깃발을 지나 100%에서 폭죽과 함께 도착합니다. 각 맵은 하늘 4단계 — **새벽 06:20**(25%), **낮 12:15**(50%), **노을 17:40**(75%), **밤 22:30**(100%) — 로 보여 줍니다. 우주 기지는 별밤 배경을 맵에 그대로 담아 모든 시간대가 밤처럼 보입니다. 데모샷은 저장소의 [`docs/images/`](https://github.com/hanjoongcho/watchface-pixel-quest/tree/main/docs/images)에 있습니다.

## 핵심 특징

- **걸음수로 걷는 여정** — 목표에 다가갈수록 캐릭터가 `0%`(하단 HUD 바로 위)에서 `100%`(도착 건물 문 앞)까지 길을 따라 이동하고, 진행바가 함께 차면서 아래에 반올림한 진행률이 표시됩니다.
- **캐릭터 상태** — 걷기 6fps, 심박수 120 이상일 때 달리기 10fps, 100%에서 폭죽과 축하 애니메이션, AOD에서는 정지 실루엣.
- **하늘 4단계** — 새벽 05:30–07:29, 낮 07:30–16:29, 노을 16:30–19:29, 밤 19:30–05:29. 태양과 달은 시계 숫자와 깃발을 피한 궤도를 돕니다.
- **체크포인트** — 25%·50%·75%에서 깃발이 켜지고, 도착 건물 앞 회색 도착 깃발이 100%에서 빨갛게 변하며 폭죽과 축하 애니메이션이 나타납니다.
- **HUD** — 상단 중앙 시간 단독 68px 픽셀 글씨; 날짜를 켜면 시간 아래 26px(`Dec 23, Wed` / `12월 23일 (수)`); 날짜 아래 중앙에 심박수 행(24px 하트 + 24px 숫자)이 미니 다크 필 위에 오고, 날짜를 끄면 시간 바로 아래로 올라갑니다. 하트 색은 파랑 1–59, 초록 60–99, 노랑 100–119, 빨강 120 이상, 측정 불가면 회색.
- **걸음수** — 하단 RPG 상태 바에 `5,000 / 10,000`이 26px로 다크 필 위 단독 중앙 정렬, 아래에 진행바와 진행률.
- **상단 배터리 게이지** — 상단 테두리 `<Arc>`(±33°)가 3색(≤20% 빨강, 21–50% 노랑, 51% 이상 초록)으로 차오르고, 왼쪽 끝 아래 미니 필 위 20px `%` 숫자.
- **알림 말풍선** — 읽지 않은 알림이 있으면 캐릭터 머리 위 노란 픽셀 말풍선이 개수를 보여 주며 따라다니고, 없으면 숨습니다.
- **AOD** — 검은 바탕에 점선 길, 정지 실루엣, 도착 깃발, 어두운 시간과 진행률만; 켜진 픽셀 15% 이하 목표.
- **언어** — 한국어·영어 시계 문자열, 날짜 형식, TalkBack 설명.

## 사용자 설정

| 설정 | 선택지 | 기본값 |
| --- | --- | --- |
| 맵 스킨 | 숲 마을, 해변 등대, 설산 오두막, 사막 오아시스, 우주 기지, 벚꽃 마을 | 숲 마을 (`0`) |
| 목표 걸음수 | 시스템 목표 (`[STEP_GOAL]`) 또는 3,000 / 4,000 / 5,000 / 6,000 / 7,000 / 8,000 / 9,000 / 10,000 / 12,000 / 15,000 / 20,000보 | 시스템 목표 (`0`) |
| 심박수 표시 | 켜기 / 끄기 | 켜기 |
| 날짜 표시 | 켜기 / 끄기 | 끄기 |

## 다운로드와 설치 (요약)

- 최신 APK: [GitHub Releases](https://github.com/hanjoongcho/watchface-pixel-quest/releases/latest)의 [`watchface-pixel-quest-0.1.3.apk`](https://github.com/hanjoongcho/watchface-pixel-quest/releases/download/v0.1.3/watchface-pixel-quest-0.1.3.apk). 릴리스는 SemVer `v*` 태그로 배포하며, 태그를 푸시하면 GitHub Actions가 서명 APK를 빌드해 GitHub Release에 첨부합니다.
- 워치에서 **무선 디버깅**을 켜고, 같은 Wi-Fi의 PC에서 `adb pair`, `adb connect`, `adb install -r watchface-pixel-quest-0.1.3.apk` 순서로 설치합니다. 워치에서 현재 워치페이스를 길게 누르고 끝까지 스와이프 → **워치페이스 추가** → **Pixel Quest**를 고른 뒤, **꾸미기**에서 맵·목표·심박수·날짜를 정합니다.
- 폰만 있을 때의 방법과 페어링/연결 포트 차이는 Octocat의 [워치 설치 가이드](https://github.com/hanjoongcho/watchface-octocat/blob/main/docs/watch-installation.ko.md)에 정리되어 있습니다.

## 저장소 정본 문서 (SSOT)

| 저장소 문서 | 내용 |
| --- | --- |
| [README.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/README.md) · [README_ko.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/README_ko.md) | 소개, 맵 6종 데모샷, AOD, 특징, 설정, 다운로드, 설치, 크레딧 |
| [SPEC.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/SPEC.md) | 제작 사양서 정본(v1.7): 레이아웃 좌표, 맵, 하늘, 캐릭터, 목표 공식, 심박수 표시, 설정, 레이어, 에셋 51개 목록, AOD, 메모리, 접근성, 라이선스, 구조, QA, 제작 순서 |
| [AGENTS.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/AGENTS.md) | AI 에이전트 작업 규칙: SSOT 구분, 생성 파일, 변경 전 검사 |
| [design/guides/guide_450x450.png](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/design/guides/guide_450x450.png) | 원형 베젤(r = 225)과 안전 원(r = 215) 위의 v1.7 좌표 가이드 |
| [LICENSES/README.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/LICENSES/README.md) | 폰트·제3자 라이선스 정책(GNU Unifont OFL 1.1, 제3자 아트워크 없음) |

## 위키 페이지 (미러)

| 페이지 | 정본 문서 |
| --- | --- |
| [사양 요약](사양-요약) | [SPEC.md](https://github.com/hanjoongcho/watchface-pixel-quest/blob/main/SPEC.md) |

- 저장소: <https://github.com/hanjoongcho/watchface-pixel-quest>
- 이슈: <https://github.com/hanjoongcho/watchface-pixel-quest/issues>
- 릴리스: <https://github.com/hanjoongcho/watchface-pixel-quest/releases>
