# LemonADE for macOS

[**LemonADE v0.6.0 설치 파일 다운로드**](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.6.0/LemonADE-0.6.0-macos-arm64.dmg) · Apple Silicon · macOS 13 이상 · 23.2 MB

[릴리스 설명](https://github.com/MinJunKweon/LemonADE-Releases/releases/tag/v0.6.0) · [최신 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases/latest) · [이전 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases)

## v0.6.0에서 달라진 점

리뷰를 진행하면서 AI에 쓴 토큰과 비용을 확인하고, 필요한 코드를 열어 본 뒤 원래 줄로 돌아올 수 있습니다.

- **AI 사용량**에서 모든 리뷰의 사용량을 일·주·월별로 확인하세요. 기간, 공급자, 모델, 작업을 선택해 토큰·비용·호출 수를 비교할 수 있습니다. 분류 버튼 옆과 채팅 답변 아래의 사용량을 누르면 입력·출력 토큰과 캐시 사용량이 표시됩니다.
- **설정 → 모델**로 변경 분류 공급자와 모델 선택을 옮겼습니다. 모든 리뷰의 수동·자동 분류에 적용하며, 질문이나 수정에는 각각 지정한 모델을 사용합니다.
- **통합·분할 diff**에서 화살표로 위·아래 20줄씩, 접힌 줄 수를 눌러 해당 구간 전체를 펼치세요. 펼친 줄에서도 질문하거나 심볼을 따라갈 수 있습니다.
- **정의·호출 위치·구현 후보**가 한 곳이면 해당 파일로 바로 이동합니다. 여러 곳이면 중앙 목록에서 코드 미리보기를 확인하고 방향키와 Return, 숫자 1~9 또는 클릭으로 선택하세요. **리뷰로 돌아가기**로 보던 diff와 스크롤 위치를 복원합니다.
- **전체 소스**에서 중간 폴더를 한 줄로 합쳐 표시합니다. JDK와 라이브러리는 로컬 원본을 우선 열고 원본이 없으면 내장 CFR로 디컴파일합니다. 클래스 파일 직접 열기와 YAML·YML 강조도 지원합니다.
- **키보드 단축키**는 ⌘/로 확인할 수 있습니다. Tab과 ⇧Tab으로 항목을 고르고 Space나 Return으로 실행합니다. F6으로 스크롤 영역과 구분선을 옮겨 다니고 구분선에서 ←→로 폭을 조절할 수 있습니다.

## 업데이트 안내

기존 리뷰의 댓글과 확인 상태를 유지합니다. AI 사용량은 이 버전부터 이 Mac에서 실행한 요청을 기록합니다. 비용은 CLI가 제공한 USD 추정치로 실제 청구액과 다를 수 있습니다. ‘—’는 미제공, 별표는 부분 집계를 뜻합니다. 사용량 기록에는 코드·대화 원문과 인증 값을 저장하지 않습니다.

Claude Code에 인증 토큰을 사용하는 경우에도 [CLI가 보고한 비용](https://code.claude.com/docs/en/agent-sdk/cost-tracking)을 표시합니다. Amazon Bedrock의 지역별 요금이나 계약 할인이 반영되지 않을 수 있습니다. 실제 비용은 [AWS 결제 내역 및 Cost Explorer](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-faq.html)에서 확인하세요.

로컬 리뷰에는 Git이 필요합니다. JVM 클래스 디컴파일에는 JDK가 필요하며, 로컬 캐시에서 의존성 버전을 확인할 수 없는 경우 일부 정의를 찾지 못할 수 있습니다. 전체 소스와 변경 전 코드 탐색에서는 Gradle을 실행하지 않습니다. 바이트코드 조회와 기존 작업 리뷰의 일부 변경 후 탐색은 Gradle을 실행할 수 있으므로 신뢰하는 프로젝트에서만 사용하세요. AI를 사용하면 선택한 공급자에 작업 자료가 전달될 수 있습니다.

## 주요 단축키

| 작업 | 단축키 |
| --- | --- |
| 키보드 단축키 안내 | ⌘/ |
| Unstaged 리뷰 · 브랜치 비교 리뷰 | ⌘O · ⇧⌘O |
| 변경 사항 · 전체 소스 | ⌘1 · ⌘2 |
| 파일 검색 · 행 이동 | ⌘P · ⌘L |
| 파일 목록 접기·펼치기 | ⌃⌘S |
| 이전·다음 변경 파일 | ⌥⌘↑ · ⌥⌘↓ |
| 이전·다음 분류 탭 | `⇧⌘[` · `⇧⌘]` |
| 코드에 포커스 · 줄 이동 · 심볼 선택 | ⌘J · ↑↓ · ←→ |
| 인접한 줄 펼치기 · 모든 구간 펼치기 | ⌃⌘E · ⌃⇧⌘E |
| 정의 · 호출 위치 · 구현 후보 | ⌘B · ⇧⌘B · ⌥⌘B |
| 이전 위치로 돌아가기 | `⌘[` |
| 바이트코드 전환 | ⌃⌘B |
| 줄 · 파일 · 리뷰 전체에 질문 | ⇧⌘K · ⌥⌘K · ⌃⌘K |
| 채팅 목록 · 전체 사용량 기록 | ⇧⌘C · ⌥⌘U |
| 설정 | ⌘, |

## 설치

1. 기존 LemonADE를 종료하고 DMG를 엽니다.
2. **LemonADE.app**을 **Applications** 폴더로 드래그합니다. 이전 버전이 있으면 교체합니다.
3. 디스크 이미지를 추출한 뒤 응용 프로그램 폴더에서 앱을 엽니다.

## 서명 및 무결성

앱과 DMG 모두 Developer ID로 서명하고 Apple 공증 티켓을 부착했습니다. DMG와 설치한 앱의 Gatekeeper 검사를 통과했습니다.

| 항목 | 값 |
| --- | --- |
| 버전 | 0.6.0 (빌드 15) |
| 앱 식별자 | `app.lemonade.mac` |
| 아키텍처 | arm64 |
| DMG 크기 | 23,158,512바이트 |
| SHA-256 | `14b9abad0120736772ec42b9301ff34d45d6e1fbc6ceabd7232dc4797901a90c` |

[SHA256SUMS](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.6.0/SHA256SUMS)를 DMG와 같은 폴더에 저장하고 해당 폴더에서 확인하세요.

```sh
shasum -a 256 -c SHA256SUMS
```

설치에는 DMG 한 개만 필요합니다. GitHub가 자동 생성한 Source code 압축 파일에는 앱이 없습니다.
