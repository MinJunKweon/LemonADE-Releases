# LemonADE for macOS

[**LemonADE v0.3.1 설치 파일 다운로드**](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.3.1/LemonADE-0.3.1-macos-arm64.dmg) · Apple Silicon · macOS 13 이상 · 22.0 MB

[릴리스 설명](https://github.com/MinJunKweon/LemonADE-Releases/releases/tag/v0.3.1) · [최신 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases/latest) · [이전 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases)

## v0.3.1에서 달라진 점

큰 리뷰에서 **“분류할 변경이 너무 큽니다”** 오류로 작업이 시작되지 않던 문제를 해결했습니다.

- **대규모 변경 분류** — 기존 8회 호출 제한을 없앴습니다. 변경을 필요한 만큼 나눠 처리하고, 모델의 입력 한도를 넘거나 답변이 잘리면 해당 묶음만 더 작게 나눕니다.
- **실시간 진행 표시** — 하단에서 현재 묶음과 누적 처리 행 수를 확인합니다. 실행 로그에는 요청 크기와 재분할 시점도 기록됩니다.
- **기존 리뷰 보호** — 모든 묶음을 검증한 뒤 결과를 한 번에 적용합니다. 취소하거나 오류가 발생하면 기존 그룹을 유지합니다. 그룹이 많을 때 같은 ID가 다른 작업의 댓글과 잘못 연결되는 문제도 방지합니다.
- **화면 성능** — 분류 중 같은 파일의 표시 행과 분할 배치를 재사용하고, 주기적인 전체 변경 조회를 줄였습니다.

변경이 클수록 선택한 모델의 사용량과 처리 시간이 늘어날 수 있습니다. 긴 한 줄은 앞뒤를 발췌해 분석하며, 그룹에 배정되지 않은 행은 **기타**에 남습니다.

## 주요 단축키

| 작업 | 단축키 |
| --- | --- |
| 현재 폴더의 Unstaged 변경과 미추적 파일 리뷰 | ⌘O |
| 대상 브랜치와 현재 브랜치 + Unstaged 변경 비교 | ⇧⌘O |
| 변경 파일 패널 열기·닫기 | ⌃⌘S |
| 채팅 목록 열기 | ⇧⌘C |
| Kotlin·Java 심볼 탐색 메뉴 | ⌘클릭 |
| 정의 · 호출 위치 · 구현 후보 | ⌘B · ⇧⌘B · ⌥⌘B |
| 바이트코드와 diff 전환 | ⌃⌘B |
| 설정 및 설정 초기화 | ⌘, |

## 설치

1. 기존 LemonADE를 종료한 뒤 DMG를 엽니다.
2. **LemonADE.app**을 **Applications** 폴더로 드래그합니다. 이전 버전이 있으면 교체합니다.
3. 디스크 이미지를 추출한 뒤 응용 프로그램 폴더에서 LemonADE를 실행합니다.

로컬 리뷰에는 Git이 필요합니다. AI 기능을 사용하면 선택한 공급자에 코드가 전달될 수 있습니다. 심볼 탐색과 바이트코드 조회는 Gradle을 실행하므로 신뢰하는 프로젝트에서만 사용하세요.

## 서명 및 무결성

앱과 DMG 모두 Developer ID로 서명하고 Apple 공증 티켓을 부착했습니다. DMG와 복사한 앱의 Gatekeeper 검사를 통과했습니다.

| 항목 | 값 |
| --- | --- |
| 버전 | 0.3.1 (빌드 12) |
| 앱 식별자 | `app.lemonade.mac` |
| 아키텍처 | arm64 |
| DMG 크기 | 21,990,734바이트 |
| SHA-256 | `d14919036f3426486e8e4da96db5b9c34d44834eca88369328ce9b905b59b93f` |

[SHA256SUMS](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.3.1/SHA256SUMS)를 DMG와 같은 폴더에 저장한 뒤 해당 폴더에서 다음 명령으로 확인할 수 있습니다.

```sh
shasum -a 256 -c SHA256SUMS
```

설치에는 DMG 한 개만 필요합니다. GitHub가 자동으로 생성하는 Source code 압축 파일에는 앱이 없습니다.
