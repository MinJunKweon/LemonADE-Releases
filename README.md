# LemonADE for macOS

[**LemonADE v0.5.0 설치 파일 다운로드**](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.5.0/LemonADE-0.5.0-macos-arm64.dmg) · Apple Silicon · macOS 13 이상 · 22.6 MB

[릴리스 설명](https://github.com/MinJunKweon/LemonADE-Releases/releases/tag/v0.5.0) · [최신 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases/latest) · [이전 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases)

## v0.5.0에서 달라진 점

리뷰 중에 변경되지 않은 파일도 열고, 삭제된 코드가 어떤 정의를 호출했는지 변경 전 버전에서 확인할 수 있습니다.

- **전체 소스**에서 폴더를 펼치거나 경로와 파일명으로 검색하세요. 행 번호를 입력하면 해당 줄로 이동합니다. 변경 사항으로 돌아오면 선택한 줄과 분할 보기의 스크롤 위치가 유지됩니다.
- **변경 전 탐색**으로 삭제된 파일과 이름이 바뀌기 전의 파일을 확인하세요. 삭제 행과 분할 왼쪽에서 심볼을 따라가면 이전 버전이 유지됩니다.
- **Kotlin·Java 언어 서버**를 지원합니다. 설정에서 로컬 Kotlin LSP와 Eclipse JDT LS 실행 파일을 지정할 수 있습니다. 정의·호출·구현 탐색과 변경 사항 분류에 사용하며 메서드 참조와 실제 호출을 구분합니다.
- **분류 탭**이 한 줄을 넘으면 화살표로 이동하거나 목록에서 이름을 검색하세요. 변경 파일과 전체 소스 모두 파일명 옆 여백을 눌러도 파일이 열립니다.

## 업데이트 안내

기존 리뷰의 댓글과 확인 상태를 유지합니다. 로컬 리뷰에는 Git이 필요합니다. 언어 서버는 선택 사항이며 자동 설치하지 않습니다. 서버가 없거나 결과를 확인하기 어려우면 같은 버전에서 로컬 분석으로 후보를 찾습니다. 큰 프로젝트나 복잡한 오버로드에서는 결과가 일부만 표시될 수 있습니다.

전체 소스는 1 MiB 이하의 UTF-8 텍스트 파일을 지원합니다. 파일을 열어도 AI 요청에 해당 원문이 추가되지 않습니다. AI 기능 사용 시 선택한 공급자에 작업 자료가 전달될 수 있습니다. 전체 소스와 변경 전 코드 탐색에서는 Gradle을 실행하지 않습니다. 바이트코드 조회와 기존 작업 리뷰의 일부 변경 후 탐색은 Gradle을 실행할 수 있으므로 신뢰하는 프로젝트에서만 사용하세요.

## 주요 단축키

| 작업 | 단축키 |
| --- | --- |
| Unstaged 변경·미추적 파일 리뷰 | ⌘O |
| 브랜치 비교 리뷰 | ⇧⌘O |
| 파일 목록 접기·펼치기 | ⌃⌘S |
| 넘치는 분류 탭에서 이전·다음 이동 | `⇧⌘[` · `⇧⌘]` |
| 채팅 목록 | ⇧⌘C |
| Kotlin·Java 심볼 메뉴 | ⌘클릭 |
| 정의 · 호출 위치 · 구현 후보 | ⌘B · ⇧⌘B · ⌥⌘B |
| 현재 파일 바이트코드와 diff 전환 | ⌃⌘B |
| 설정 | ⌘, |

## 설치

1. 기존 LemonADE를 종료한 뒤 DMG를 엽니다.
2. **LemonADE.app**을 **Applications** 폴더로 드래그합니다. 이전 버전이 있으면 교체합니다.
3. 디스크 이미지를 추출한 뒤 응용 프로그램 폴더에서 앱을 엽니다.

## 서명 및 무결성

앱과 DMG 모두 Developer ID로 서명하고 Apple 공증 티켓을 부착했습니다. DMG와 복사한 앱의 Gatekeeper 검사를 통과했습니다.

| 항목 | 값 |
| --- | --- |
| 버전 | 0.5.0 (빌드 14) |
| 앱 식별자 | `app.lemonade.mac` |
| 아키텍처 | arm64 |
| DMG 크기 | 22,619,782바이트 |
| SHA-256 | `f37af3b793a6d9619d118fc12d71649268088884c9464cfe8d160559c3cfff31` |

[SHA256SUMS](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.5.0/SHA256SUMS)를 DMG와 같은 폴더에 저장하고 그 폴더에서 다음 명령으로 확인할 수 있습니다.

```sh
shasum -a 256 -c SHA256SUMS
```

설치에는 DMG 한 개만 필요합니다. GitHub의 자동 생성 Source code 압축 파일에는 앱이 없습니다.
