# 저작권 및 외부 구성 요소 고지 / Copyright and third-party notices

## 한결 HWP (Hangyeol HWP)

Required Notice: Copyright (c) 2026 Dalsontimes — Hangyeol HWP application interface, original icon and documentation.

한결 자체 개발 부분(사용자 인터페이스, 자체 아이콘 및 자체 문서)은 [PolyForm Noncommercial License 1.0.0](LICENSE)을 따릅니다. 이 조건은 아래 외부 구성 요소의 원래 라이선스에 따른 권리를 제한하지 않습니다.

## rhwp 문서 엔진

Copyright (c) 2025-2026 Edward Kim and upstream contributors (original copyright notice retained verbatim in the license).

- 원 프로젝트: https://github.com/edwardkim/rhwp
- 기반 버전: [rhwp v0.9.1](https://github.com/edwardkim/rhwp/releases/tag/v0.9.1)
- 라이선스: [MIT 원문](licenses/rhwp/LICENSE)
- [업스트림의 외부 구성 요소 고지](licenses/rhwp/notices/THIRD_PARTY_LICENSES.md)

한결은 rhwp의 수정 빌드를 포함합니다. macOS PDF 렌더링 및 수식·특수문자 처리 경로를 보완하였고 수식 문자 복원은 선택적 시험 기능입니다. rhwp 및 그 수정 부분은 MIT 조건으로 배포하며, 외부 코드에 속하는 부분의 별도 고지는 유지합니다.

## Rust 의존성과 그래픽 엔진

- [Rust 의존성 목록 및 선언 라이선스](licenses/RUST_DEPENDENCIES.json): macOS arm64, native-skia 빌드의 normal/build 의존성 327항목. 빌드 전용 항목도 보수적으로 포함했습니다.
- [Rust 의존성별 라이선스 원문](licenses/rust-dependencies/)
- [원문 추가 확보 출처](licenses/RUST_LICENSE_SOURCES.json)
- [Skia BSD 고지](licenses/native-skia/LICENSE_SKIA), rust-skia 0.157.0 / Skia m157.2
- [Skia의 관련 네이티브 의존성 고지](licenses/native-skia/third-party/): ICU, HarfBuzz, libjpeg-turbo, libpng, zlib, Brotli, Expat, FreeType, libwebp, Wuffs. 일부는 보수적으로 포함한 후보이며 실제 링크 전체를 열거한 것으로 해석하지 않습니다.
- 업스트림 고지의 MIT, Apache-2.0, BSD, ISC, Zlib, Unicode, SIL OFL, GUST 및 기타 조건은 각 파일의 원문이 우선합니다.
- Independent JPEG Group: This software is based in part on the work of the Independent JPEG Group.

## 글꼴·상표

한결은 시스템에 설치된 글꼴을 사용할 수 있습니다. 함초롬 등 상용 글꼴 파일을 별도 동봉하지 않았습니다. rhwp 내부에 포함된 재배포 가능 글꼴 리소스와 윤곽 자료의 고지는 [원문](licenses/rhwp/notices/assets/fonts/)을 참조하세요. Noto, Source Han, Latin Modern Math 등은 각 저작권자의 조건을 따릅니다.

한글과컴퓨터, 한컴오피스, HWP/HWPX 등 제품·형식 이름은 호환 대상의 설명에만 사용합니다. 한결은 한글과컴퓨터의 공식 제품이 아니며 해당 회사와 제휴하거나 보증받은 제품이 아닙니다. Apple 및 macOS 관련 명칭은 Apple의 상표입니다. 각 상표 및 저작권은 해당 권리자에게 있습니다.

이 문서는 외부 라이선스를 변경하지 않습니다. 원래의 라이선스 및 저작권 문구가 우선하며, 전체 권리 관계를 법률적으로 보증하지 않습니다.
