# LemonADE for macOS

[**LemonADE v0.3.0 설치 파일 다운로드**](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.3.0/LemonADE-0.3.0-macos-arm64.dmg) · Apple Silicon · macOS 13 이상 · 22.0 MB

[릴리스 설명](https://github.com/MinJunKweon/LemonADE-Releases/releases/tag/v0.3.0) · [최신 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases/latest) · [이전 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases)

## 이번 버전의 변경 사항

- **현재 폴더에서 리뷰** — ⌘O로 스테이징하지 않은 변경과 미추적 파일을 확인합니다. ⇧⌘O로 대상 브랜치를 선택하면 현재 브랜치의 커밋과 이 변경을 함께 비교합니다. 별도 워크트리를 만들지 않습니다.
- **분할 diff와 채팅** — 변경 전후를 나란히 보고 ⌃⌘S로 파일 목록을 접거나 펼칩니다. 줄·파일·리뷰 전체에 질문하고, 채팅 목록(⇧⌘C)에서 이전 대화를 검색해 이어갈 수 있습니다.
- **코드 탐색** — Kotlin·Java 심볼을 ⌘클릭해 탐색 메뉴를 엽니다. ⌘B는 정의, ⇧⌘B는 호출 위치, ⌥⌘B는 구현 후보로 이동합니다. ⌃⌘B로 바이트코드와 diff를 전환합니다.
- **AI 분류** — 분류 모델을 선택하고 진행 단계와 실행 로그를 확인할 수 있습니다. 대규모 변경은 관련 구현과 테스트를 함께 묶어 나누어 분석합니다.
- **설정 초기화** — 설정(⌘,)의 초기화 탭에서 연결 정보와 앱에 저장한 토큰을 지우고 기본값으로 돌아갑니다. 작업 파일과 리뷰 기록은 유지합니다.

## 설치

1. 기존 LemonADE를 종료한 뒤 DMG를 엽니다.
2. **LemonADE.app**을 **Applications** 폴더로 드래그합니다.
3. 디스크 이미지를 추출한 뒤 응용 프로그램 폴더에서 LemonADE를 실행합니다.

로컬 리뷰에는 Git이 필요합니다. AI 기능을 사용하면 선택한 공급자에 코드가 전달될 수 있습니다. 심볼 탐색과 바이트코드 조회는 Gradle을 실행하므로 신뢰하는 프로젝트에서만 사용하세요.

## 서명 및 무결성

앱과 DMG 모두 Developer ID로 서명하고 Apple 공증 티켓을 부착했습니다. DMG와 복사한 앱의 Gatekeeper 검사를 통과했습니다.

| 항목 | 값 |
| --- | --- |
| 버전 | 0.3.0 (빌드 11) |
| 앱 식별자 | `app.lemonade.mac` |
| 아키텍처 | arm64 |
| DMG 크기 | 22,010,203바이트 |
| SHA-256 | `1d81be187a5b8bf255d3047b67680a9370c72b71be364ae39e2cde821e1cab26` |

[SHA256SUMS](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.3.0/SHA256SUMS)를 DMG와 같은 폴더에 저장한 뒤 터미널에서 다음 명령으로 파일을 확인할 수 있습니다.

```sh
shasum -a 256 -c SHA256SUMS
```

설치에는 DMG 한 개만 필요합니다. GitHub가 자동으로 생성하는 Source code 압축 파일에는 앱이 없습니다.
