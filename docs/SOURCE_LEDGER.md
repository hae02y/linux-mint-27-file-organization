# 공식 출처 장부

기능 기준일과 조사 단계의 원문 조회일은 2026년 12월 28일 (Asia/Seoul)이다. 이 장부는 당시 웹 원문에서 확인한 기능과 통합 편집한 원고의 적용 범위를 정리한다. 통합 편집에서는 기존 근거를 사용해 본문 인용과 대상 장을 대조했으며 Linux Mint 27 설치본의 직접 실행 결과는 아직 없다. 대상 장은 본문의 실제 인용을 기준으로 하며, 안내서 README의 인용도 함께 표시했다. 동일한 공식 새 기능 페이지는 전체 안내(M02)와 앱별 항목(A01, A03, A05)에서 공유한다.

## 제품 및 실습 환경

| ID | 공식 원문 | 확인 내용과 원고 적용 범위 | 대상 장 |
| --- | --- | --- | --- |
| M01 | Linux Mint 팀, [Linux Mint 27 “Adrien” released!](https://blog.linuxmint.com/?p=5131) | 2026-12-18 출시, 2031년까지 지원되는 LTS, Cinnamon 다운로드와 시스템 최소 요구 사항. 실제 실습에 필요한 여유 공간은 샘플 크기에 따라 별도 산정한다. | 00, 01 |
| M02 | Linux Mint, [New Features in Linux Mint 27 'Adrien'](https://linuxmint.com/rel_adrien_whatsnew.php) | 버전 27의 기능을 확인하는 기본 출처. Superlight, Unfold, Cinnamon의 Nemo 항목은 A01, A03, A05에서 적용 범위를 구체화한다. | 00, 01, 04~06, 09~10, 13 |
| M03 | Linux Mint, [Linux Mint 27 Release Notes](https://linuxmint.com/rel_adrien.php) | VMware의 Wayland 관련 주의 사항, 낮은 화면 해상도 및 부팅 관련 설명. 가상 머신 사용 시 공식 릴리스 노트에 따라 환경을 확인한다. | 01, README |
| M04 | Linux Mint Installation Guide, [Choose the right edition](https://linuxmint-installation-guide.readthedocs.io/en/latest/choose.html) | Cinnamon·MATE·Xfce 데스크톱의 구분과 64비트 조건. Nemo 중심 실습의 에디션 선택 근거로 사용한다. | 01, README |
| M05 | Linux Mint Installation Guide, [Verify your ISO image](https://linuxmint-installation-guide.readthedocs.io/en/latest/verify.html) | ISO 다운로드가 필요한 경우 공식 제공 해시와 서명을 검증하는 절차. 실습 파일의 SHA-256 대조는 내용 일치 확인에 사용한다. | 01, 11, README |

## 앱별 기능 근거

| ID | 공식 원문 | 확인 내용과 원고 적용 범위 | 대상 장 |
| --- | --- | --- | --- |
| A01 | Linux Mint, [New Features — Superlight](https://linuxmint.com/rel_adrien_whatsnew.php) (Superlight 항목) | Storage 페이지에서 디스크 사용량을 보고 Files에서 용량이 큰 파일과 폴더를 찾을 수 있다. Steam·Flatpak의 별도 보기도 안내된다. 각 보기의 집계 범위와 실제 화면의 탐색 방식은 설치본에서 확인한다. | 00, 01, 04, 13 |
| A02 | XApp 프로젝트, [Superlight 공식 저장소](https://github.com/xapp-project/superlight) (README 및 Notes) | Storage 기능 및 선택한 드라이브의 로컬 휴지통과 Nemo의 통합 휴지통에 관한 설명. 기본 브랜치와 Mint 27 설치본의 동작 차이는 실습 중 확인한다. | 04, 12 |
| A03 | Linux Mint, [New Features — Nemo](https://linuxmint.com/rel_adrien_whatsnew.php) (Cinnamon의 Nemo 항목) | F7 또는 상태 표시줄 버튼으로 미리보기 패널을 전환한다. 음성·사진·영상 미리보기 및 선택 미디어의 정보 표시를 설명한다. 폴더를 열고 입력하면 Interactive Search에서 현재 보기의 일치 항목이 나타난다. | 00, 01, 05~06 |
| A04 | Linux Mint 팀, [Nemo 공식 저장소](https://github.com/linuxmint/nemo) (README) | Cinnamon의 공식 파일 관리자로 경로 탐색, 파일 작업, 목록 보기 등을 제공한다. Mint 27의 구체적인 입력 검색 근거는 A03을 우선 사용한다. | 01, 02, 05, 08 |
| A05 | Linux Mint, [New Features — Unfold](https://linuxmint.com/rel_adrien_whatsnew.php) (Unfold 항목) | 압축 파일 생성·열기·해제, 7-Zip 기반과 지원 형식의 암호 보호 파일 열기를 설명한다. 실습은 자체 생성한 일반 ZIP에 집중한다. | 00, 01, 09~10 |
| A06 | XApp 프로젝트, [Unfold 공식 저장소](https://github.com/xapp-project/unfold) (README의 Formats, Command line) | 7-Zip 백엔드 사용, RAR 지원 패키지 조건, 압축 파일 열기 및 생성 기능을 확인했다. 저장소 기본 브랜치와 설치본의 실제 메뉴 레이블 및 생성 형식 차이는 실습에서 확인한다. | 09~10 |
| A07 | 7-Zip 공식 사이트, [7-Zip](https://www.7-zip.org/) (The main features of 7-Zip) | ZIP과 7z가 백엔드에서 생성·해제 지원되는 형식이고 RAR은 해제 전용 목록에 있다. Unfold에서 노출되는 형식은 설치본에서 확인하며 압축률은 예측값으로 제시하지 않는다. | 09 |

## 용량·파일 검증·휴지통 개념 근거

| ID | 공식 원문 | 확인 내용과 원고 적용 범위 | 대상 장 |
| --- | --- | --- | --- |
| U01 | Debian 공식 manpages, GNU coreutils [du(1)](https://manpages.debian.org/bookworm/coreutils/du.1.en.html) | 경로별 디스크 사용량, 겉보기 크기, 요약 및 바이트 표시 단위. 파일의 내용 길이와 할당된 공간은 차이가 날 수 있다. | 03, 04, 09, 12~13 |
| U02 | Ubuntu 공식 manpages, GNU coreutils [df(1)](https://manpages.ubuntu.com/manpages/noble/man1/df.1.html) | 지정 경로가 속한 파일 시스템의 공간, 블록 크기, 1000·1024 단위 구분. 동일 파일 시스템과 단위로 전후 값을 비교한다. | 03, 09, 12~13 |
| U03 | Ubuntu 공식 manpages, GNU coreutils [sha256sum(1)](https://manpages.ubuntu.com/manpages/noble/man1/sha256sum.1.html) | SHA-256 체크섬 계산과 -c 검증. 7장의 중복 비교, 8장의 압축 전 파일별 체크섬 확정과 준비 사본 검사, 9~10장의 ZIP 자체 식별, 11~12장의 검증과 정리 전 재확인에 사용한다. | 07~12 |
| U04 | Ubuntu 공식 manpages, GNU findutils [find(1)](https://manpages.ubuntu.com/manpages/noble/man1/find.1.html) | 지정한 시작 경로의 디렉터리 계층 탐색, 일반 파일 선택 및 상대 경로·바이트 크기 출력. 단순한 실습 파일명을 사용하며 추가·누락 파일은 전체 목록으로 검출한다. | 08, 10~11 |
| U05 | freedesktop.org, [Trash Specification 1.0](https://specifications.freedesktop.org/trash/latest/) (Introduction, Definitions, Trash directories) | 휴지통 보관 및 복원 개념, 원래 위치와 삭제 시각 정보, 드라이브별 휴지통. 휴지통 자료도 저장 공간을 사용하며 영구 제거 동작은 설치 환경에서 확인한다. | 12~13 |

## 원고에서 근거를 적용하는 기준

- Linux Mint 27의 새 기능은 버전이 명시된 공식 출시 문서 M01~M03을 우선 인용한다. 앱 저장소는 세부 개념 보조 근거로 사용한다.
- Interactive Search는 문서가 확인하는 폴더 내 필터를 설명한다. 하위 폴더 전체 검색, 파일 본문 검색, PDF 미리보기, 모든 미디어 코덱 지원은 별도 근거 또는 실제 확인 없이는 보장하지 않는다.
- Storage 화면의 수치와 OS 명령의 측정 범위·단위를 기록한다. ZIP 생성, 별도 추출, 작업 사본 유지가 같은 디스크의 여유 공간에 영향을 줄 수 있으므로 업무 폴더의 사용량과 디스크 전체 여유 공간을 각각 기록한다.
- 8장에서 보관 상대 경로·바이트 크기 목록과 파일별 체크섬을 복사 전에 확정한다. 9장에서는 ZIP 자체의 체크섬을 따로 기록한다. 10~11장에서 목록·열기·파일별 체크섬 및 ZIP 체크섬을 대조한다. 체크섬 목록에 없는 추가 파일도 전체 목록 비교로 확인한다. 일반 파일 실습이므로 파일 권한, 심볼릭 링크, 확장 속성의 보존은 별도 범위로 둔다.
- 샘플 파일과 측정값은 실습 중 생성하거나 직접 관찰한 결과를 기록한다. 예시를 설명에 쓰는 경우 가상 예시임을 표시한다.
- 출처 페이지의 공식 설명은 한국어로 요약한다. 장별 기능 주장에 해당하는 원문 링크를 본문 가까이에 둔다. 새 제품 기능이나 실측 결과는 직접 확인한 근거와 함께 장부에 보완한다.

## 실제 실습 환경에서 확인할 항목

| 항목 | 조사 단계의 근거 범위 | 실습 시 확인 방법 |
| --- | --- | --- |
| Mint 27 Cinnamon 환경 | 공식 출시 및 에디션 확보 가능성 | 별도 실습 환경에서 버전, 앱 존재 여부, 앱 실행 화면, 가용 공간 확인 |
| Superlight | Storage → Files 기능과 드라이브별 휴지통 개념 | 실습 폴더까지 탐색할 수 있는 실제 경로, 선택 드라이브, 표시 단위 확인 |
| Nemo | 폴더 내 필터 보기와 F7 미디어 패널 | 샘플 파일로 검색·해제 범위와 지원 미디어의 실제 미리보기 여부 확인 |
| Unfold | 7-Zip 기반으로 압축 생성·열기·해제 지원 | 일반 ZIP 선택 가능 여부, 생성·해제 동작, 경로 구조와 오류 조건 확인 |
| 용량 및 해시 | 공식 명령 문서에서 옵션과 의미 확인 | Mint 설치본의 명령 도움말과 샘플 출력 확인, 파일 목록 누락·변경 감지 및 전후 측정값 대조 |

GNU의 개별 HTML 매뉴얼과 Mint Adrien 패키지 목록은 조사 단계의 웹 조회에서 열리지 않아 확인 근거로 채택하지 않았다. GNU 명령의 의미는 위 공식 배포판 manpages로 보완했다. 설치된 앱의 정확한 패키지 버전, 버튼 레이블, 압축률, 실제 화면과 실측값은 현재 미검증 상태다. 목록 명령의 Bash 파이프 실패 처리 설명은 통합 편집 단계에서 로컬 Bash의 `help set` 출력으로 확인했다. 또한 로컬 macOS의 Bash와 sha256sum으로 임시 일반 파일 여섯 개의 기준·준비·복원 체크섬 및 ZIP 체크섬을 검사하고, 같은 길이의 복원 파일 변경과 ZIP 변경이 검출되는 것을 확인했다. ZIP의 생성과 해제는 임시 자료에서 Python 표준 라이브러리로 수행했다. 이 확인 범위는 Mint 앱의 실행이나 GNU find, du, df의 실측 검증과 구별된다.
