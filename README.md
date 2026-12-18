# LemonADE for macOS

[**LemonADE v0.4.0 설치 파일 다운로드**](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.4.0/LemonADE-0.4.0-macos-arm64.dmg) · Apple Silicon · macOS 13 이상 · 22.2 MB

[릴리스 설명](https://github.com/MinJunKweon/LemonADE-Releases/releases/tag/v0.4.0) · [최신 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases/latest) · [이전 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases)

## v0.4.0에서 달라진 점

**변경 사항 분류**가 Kotlin·Java의 호출 관계를 따라 관련 구현과 테스트를 함께 검토합니다.

- **기능별 분류** — 비교 전후의 코드를 로컬에서 분석해 Controller, Service, Repository와 테스트를 가능한 한 같은 요청에 담습니다. 같은 파일의 별도 기능은 구분하고, 공통 유틸리티를 함께 쓴다는 이유만으로 여러 기능을 합치지 않도록 했습니다.
- **큰 기능 나누기** — 모델 한도를 넘으면 연결이 약한 지점부터 나눕니다. 둘로 나뉜 요청에도 같은 기능 요약과 서로 이어지는 호출 근거를 담습니다.
- **중단한 작업 이어가기** — 다시 **변경 사항 분류**를 누르면 조건이 일치하는 묶음의 응답을 재검증하고, 필요한 부분만 모델에 다시 요청합니다. 모든 응답이 검증될 때까지 기존 그룹을 유지합니다.
- **실행 로그** — 분석한 변경 단위와 관계 수, 로컬에서 파악한 영향 범위, 캐시 사용과 재개 진행 상황을 확인할 수 있습니다.

분류를 위한 로컬 분석은 Gradle을 실행하지 않습니다. 변경되지 않은 영향 파일의 원문과 리뷰 대화는 분류 요청에 추가하지 않습니다. 관계를 판단하기 어렵거나 분석 한도를 넘은 부분은 기존 diff로 분류합니다.

## 업데이트 안내

기존 리뷰의 댓글과 확인 상태는 유지됩니다. 재개는 v0.4.0에서 시작한 분류부터 지원합니다. 모델, 연결 경로, 비교 범위, 기존 그룹이나 요청 내용이 달라지거나 로컬 기록이 만료되면 새로 요청합니다. 취소 시 ‘Agent run cancelled’가 표시될 수 있으며, 같은 조건에서 다시 분류하면 검증된 묶음을 복원할 수 있습니다.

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
| 버전 | 0.4.0 (빌드 13) |
| 앱 식별자 | `app.lemonade.mac` |
| 아키텍처 | arm64 |
| DMG 크기 | 22,158,056바이트 |
| SHA-256 | `61a3d53c20aba1e072eed2c22b23d0870130ab669cf2473d833d37c8dee235de` |

[SHA256SUMS](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.4.0/SHA256SUMS)를 DMG와 같은 폴더에 저장한 뒤 해당 폴더에서 다음 명령으로 확인할 수 있습니다.

```sh
shasum -a 256 -c SHA256SUMS
```

설치에는 DMG 한 개만 필요합니다. GitHub가 자동으로 생성하는 Source code 압축 파일에는 앱이 없습니다.
