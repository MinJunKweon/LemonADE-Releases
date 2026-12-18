# LemonADE for macOS

[**LemonADE v0.2.1 공증 완료 DMG 다운로드**](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.2.1/LemonADE-0.2.1-macos-arm64.dmg) · Apple Silicon · macOS 13 이상 · 21.5 MB

[릴리스 설명](https://github.com/MinJunKweon/LemonADE-Releases/releases/tag/v0.2.1) · [최신 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases/latest) · [모든 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases)

> [!IMPORTANT]
> 2026년 12월 18일에 설치 파일을 공증본으로 교체했습니다. 이전에 v0.2.1을 받으셨다면 위 링크에서 다시 내려받으세요. 버전과 빌드 번호는 같고 파일명과 SHA-256이 변경되었습니다.

## 서명 및 공증

앱과 DMG 모두 Developer ID Application 인증서로 서명했고 Apple 공증 티켓을 각각 첨부했습니다. DMG와 설치 후 복사한 앱 모두 macOS Gatekeeper에서 `Notarized Developer ID`로 확인했습니다.

| 항목 | 값 |
| --- | --- |
| 버전 | 0.2.1 (빌드 10) |
| 앱 식별자 | `app.lemonade.mac` |
| 아키텍처 | arm64 |
| DMG 크기 | 21,525,954바이트 |

## SHA-256 확인

다운로드한 DMG의 SHA-256은 아래와 같습니다.

```text
aa5756d84df284d61e279e2734c76e7eee66d6b45bb553179ea44d6d3d057e9b
```

터미널에서 파일을 받은 폴더로 이동해 다음 명령을 실행하세요.

```sh
shasum -a 256 "LemonADE-0.2.1-macos-arm64.dmg"
```

[SHA256SUMS](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.2.1/SHA256SUMS)를 같은 폴더에 내려받았다면 `shasum -a 256 -c SHA256SUMS`로도 확인할 수 있습니다. 값이 다르면 설치를 중단하세요.

## 설치

1. 기존 LemonADE를 종료하고 Finder에서 DMG를 엽니다.
2. **LemonADE.app**을 오른쪽 **Applications** 폴더로 드래그합니다.
3. 복사가 끝나면 디스크 이미지를 추출하고 응용 프로그램 폴더에서 LemonADE를 실행합니다.

회사 관리 기기에서는 조직의 설치 정책을 따르세요. 설치에는 DMG 한 개만 필요합니다. GitHub가 자동 생성한 Source code 압축 파일에는 앱이 없으며 이전 안내문이 포함될 수 있습니다. 파일 검증에는 이 페이지의 SHA-256을 사용하세요.
