# LemonADE for macOS

[**LemonADE v0.2.1 설치용 DMG 다운로드**](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.2.1/LemonADE-0.2.1-macos-arm64-local-unnotarized.dmg) · Apple Silicon · macOS 13 이상 · 21.5 MB

[최신 릴리스](https://github.com/MinJunKweon/LemonADE-Releases/releases/latest) · [모든 버전](https://github.com/MinJunKweon/LemonADE-Releases/releases)

> [!IMPORTANT]
> 빌드 10은 로컬 서명본입니다. Developer ID 서명과 Apple 공증이 없으며, Gatekeeper 배포 검사에서 `rejected`로 판정되었습니다. 관리되는 Mac에서는 설치 전에 조직의 실행 정책을 확인하세요. macOS가 실행을 차단하면 설치를 중단하고 관리자에게 문의하세요. [Apple의 앱 보안 안내](https://support.apple.com/ko-kr/102445)

## 파일 검증

| 항목 | 값 |
| --- | --- |
| 버전 | 0.2.1 (빌드 10) |
| 앱 식별자 | `app.lemonade.mac` |
| 아키텍처 | arm64 |
| DMG 크기 | 21,518,086바이트 |

다운로드한 DMG의 SHA-256이 아래 값과 일치하는지 확인하세요.

```text
8e4ffef154bc4314255aac66e6678077d72cec7385b2d856deb5b2d2cff3f262
```

파일을 받은 폴더에서 다음 명령을 실행합니다.

```sh
shasum -a 256 "LemonADE-0.2.1-macos-arm64-local-unnotarized.dmg"
```

값이 다르면 파일을 열지 마세요. [SHA256SUMS](https://github.com/MinJunKweon/LemonADE-Releases/releases/download/v0.2.1/SHA256SUMS)도 함께 받았다면 같은 폴더에서 `shasum -a 256 -c SHA256SUMS`로 확인할 수 있습니다.

## 설치

1. 기존 LemonADE를 종료하고 확인한 DMG를 엽니다.
2. 왼쪽의 **LemonADE.app**을 오른쪽 **Applications** 폴더로 드래그합니다.
3. 복사가 끝나면 디스크 이미지를 추출하고 응용 프로그램 폴더에서 LemonADE를 실행합니다.

이 저장소에는 설치 및 파일 검증 정보만 있습니다. GitHub가 자동 생성한 Source code 압축 파일에는 앱이 들어 있지 않습니다.
