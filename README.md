# 한결 HWP · Hangyeol

<img src="icon.png" width="120" alt="한결 앱 아이콘">

**맥에서 한글 문서를 읽는 가벼운 문서 뷰어**

한결은 HWP와 HWPX 문서를 macOS의 네이티브 화면에서 읽기 위한 독립 응용 프로그램입니다. AppKit·PDFKit 및 rhwp 문서 엔진을 활용합니다.

## 내려받기

[한결 HWP 1.2.2 시험판](https://github.com/Dalsontimes/hangyeol-hwp/releases/tag/v1.2.2-preview)

- Apple Silicon Mac (arm64), macOS 13 이상
- 압축을 풀어 Hangyeol.app을 응용 프로그램 폴더로 옮깁니다.
- Apple Developer ID 서명 및 공증 전 시험판입니다. macOS 보안 정책으로 첫 실행이 차단될 수 있습니다. [설치 안내](docs/INSTALL.md)를 읽어 주세요.

## 주요 기능

- HWP/HWPX 문서 열기와 페이지 탐색
- 확대·축소, PDF 저장 및 인쇄
- 텍스트 레이어가 있는 문서 검색
- 글꼴 대체 및 일부 보호 문서 암호 입력
- 원본을 유지하는 읽기 중심의 문서 처리

인터넷을 통한 문서 업로드가 필요하지 않습니다. 문서와 글꼴에 따라 원본 한컴 조판과 차이가 있을 수 있으며 모든 암호·수식·도형과 편집 기능을 보장하지 않습니다. Quick Look은 이 배포 범위에 포함하지 않습니다.

## 저작권과 감사

한결 자체 개발 부분: [PolyForm Noncommercial 1.0.0](LICENSE).

문서 처리의 기반인 [rhwp](https://github.com/edwardkim/rhwp)를 개발한 Edward Kim 님과 모든 기여자에게 감사드립니다. rhwp v0.9.1 기반 수정 엔진은 MIT 라이선스를 유지하며 외부 라이브러리와 글꼴은 각각의 조건을 따릅니다.

[저작권 및 외부 라이선스 전문](THIRD_PARTY_NOTICES.md) · [지원 범위](docs/SUPPORT.md)

한결은 한글과컴퓨터의 공식 제품이 아닙니다.
