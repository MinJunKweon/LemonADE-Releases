# LemonADE for macOS

[**LemonADE v0.6.1 설치 파일 다운로드**](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.6.1/LemonADE-0.6.1-macos-arm64.dmg) · Apple Silicon · macOS 13 이상 · 23.3 MB

[릴리스 설명](https://github.com/MinJunKweon/LemonADE-Releases/releases/tag/v0.6.1) · [최신 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases/latest) · [이전 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases)

## v0.6.1에서 달라진 점

**분류나 채팅에 쓴 토큰을 Amazon Bedrock 요율로 비교할 수 있습니다.** Claude Code가 보고한 비용은 그대로 두고, 같은 토큰을 글로벌과 미국 지역에 적용한 추정액을 나란히 보여 줍니다.

- **분류 버튼 옆이나 채팅 답변 아래의 사용량**을 누르면 CLI 비용과 두 추정액을 확인할 수 있습니다.
- **AI 사용량 → 전체 사용량 기록(⌥⌘U)**에서 글로벌 또는 미국 지역 금액을 누르면 해당 금액의 일·주·월별 추이와 호출별 금액이 표시됩니다. **비교 가능한 호출만**으로 필터링하면 계산 근거가 있는 기록만 모아 볼 수 있습니다.
- **AI 사용량 → Bedrock 요금표**에서 Claude 모델 17종의 입력·출력, 캐시 읽기, 5분·1시간 쓰기 단가를 확인하세요. 요금표 조회와 계산은 Mac에서 처리합니다.

예를 들어 캐시 없이 Sonnet 4.6에 1,000토큰을 입력하고 100토큰을 출력하면 글로벌 **$0.0045**, 미국 지역 **$0.00495**입니다. [AWS가 2026년 12월 16일 게시한 요금표](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrockFoundationModels/20261216183610/us-east-1/index.json)의 `us-east-1` 표준 온디맨드 단가를 적용했습니다.

## 업데이트 안내

기존 리뷰와 사용량 기록을 유지합니다. Claude Code가 금액을 생략해도 모델과 사용량을 확인할 수 있으면 비교액을 계산합니다. 이전 버전에서 남긴 기록이나 모델·캐시 시간·토큰·요금 구간을 확인할 수 없는 호출은 비교액에서 제외하고 사유와 건수를 표시합니다. ‘—’는 미확인, 별표는 부분 집계를 뜻합니다.

Claude Code에서 인증 토큰을 사용해도 게이트웨이 경로나 실제 청구액은 확인되지 않을 수 있습니다. 비교액은 서로 더하지 마세요. 계약 할인, 도구 비용과 세금은 포함되지 않습니다. 실제 비용은 [AWS 비용 관리 안내](https://docs.aws.amazon.com/bedrock/latest/userguide/cost-mgmt-faq.html)에 따라 해당 계정에서 확인하세요. [Sonnet 4.6 등 AWS Marketplace 모델](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-sonnet-4-6.html#model-card-anthropic-claude-sonnet-4-6-pricing)은 Cost Explorer의 모델 공급자 항목에서 찾을 수 있습니다.

로컬 리뷰에는 Git이 필요합니다. JVM 클래스 디컴파일에는 JDK가 필요하며, 로컬 캐시에서 의존성 버전을 확인할 수 없는 경우 일부 정의를 찾지 못할 수 있습니다. 전체 소스와 변경 전 코드 탐색에서는 Gradle을 실행하지 않습니다. 바이트코드 조회와 기존 작업 리뷰의 일부 변경 후 탐색은 Gradle을 실행할 수 있으므로 신뢰하는 프로젝트에서만 사용하세요. AI를 사용하면 선택한 공급자에 작업 자료가 전달될 수 있습니다.

## 리뷰에서 자주 쓰는 기능

- **설정 → 모델**에서 변경 분류용 공급자와 모델을 정합니다. 질문과 코드를 수정하는 작업에는 각각 별도 모델을 지정할 수 있습니다.
- **통합·분할 diff**에서 접힌 구간의 화살표를 누르면 20줄씩, 줄 수를 누르면 구간 전체가 열립니다. 펼친 줄에서도 질문하고 심볼을 따라갈 수 있습니다.
- **정의·호출 위치·구현 후보**가 여러 곳이면 방향키와 Return, 숫자 1~9 또는 클릭으로 고릅니다. **리뷰로 돌아가기**를 누르면 원래 줄과 스크롤 위치가 복원됩니다.
- **전체 소스**는 중간 폴더를 한 줄로 묶어 표시합니다. JDK나 라이브러리의 원본을 찾지 못하면 내장 CFR로 클래스를 디컴파일합니다. YAML·YML 강조도 지원합니다.

[이전 버전의 변경 사항](https://github.com/MinJunKweon/LemonADE-Releases/releases/tag/v0.6.0)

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
| 버전 | 0.6.1 (빌드 16) |
| 앱 식별자 | `app.lemonade.mac` |
| 아키텍처 | arm64 |
| DMG 크기 | 23,295,095바이트 |
| SHA-256 | `aab82e5dbdaf61002e8699968a93a51d535850028eb9b0847a48c8cfdda4f037` |

[SHA256SUMS](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.6.1/SHA256SUMS)를 DMG와 같은 폴더에 저장하고 해당 폴더에서 확인하세요.

```sh
shasum -a 256 -c SHA256SUMS
```

설치에는 DMG 한 개만 필요합니다. GitHub가 자동 생성한 Source code 압축 파일에는 앱이 없습니다.
