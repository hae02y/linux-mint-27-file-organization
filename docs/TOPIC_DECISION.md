# 리눅스 민트 27로 정리하는 업무 파일과 저장 공간

**기준일: 2026년 12월 28일 (Asia/Seoul)**. 공식 원문에 표시된 발표일을 기준으로 12월 15일부터 28일까지 양 끝을 포함한 14일간의 발표를 비교했다.

선정 주제는 **Linux Mint 27 ‘Adrien’의 Cinnamon 에디션에서 파일을 찾고, 저장 공간을 진단하고, 보관용 압축 파일을 검증하는 방법**이다. 독자가 답할 질문은 “업무 폴더가 커졌을 때 어떤 자료가 공간을 차지하는지 확인하고, 보관할 자료가 빠지지 않았는지 어떻게 점검할 수 있을까?”다.

## 후보 세 가지와 관심 신호

| 후보 | 최근 공식 발표와 확인된 변화 | 별도 관심 신호 | 실습 가능성과 제약 |
| --- | --- | --- | --- |
| **Linux Mint 27의 업무 파일 및 저장 공간 정리** | 12월 18일 정식 출시. 새 Superlight의 Storage 화면으로 파일·폴더별 공간 사용량을 탐색할 수 있다. Cinnamon의 Nemo 파일 관리자는 미디어 미리보기와 폴더 내 검색 결과 필터 보기를 제공하며, 새 Unfold는 압축 파일 생성·열기·풀기를 지원한다. [공식 출시 발표](https://blog.linuxmint.com/?p=5131) · [버전 27 새 기능](https://linuxmint.com/rel_adrien_whatsnew.php) | 12월 18일 Linuxiac은 새 시스템 모니터의 저장 공간 분석 기능과 Nemo의 미리보기를 소개했다. TechPowerUp도 12월 18일 정식 출시 소식을 갱신하면서 파일 검색과 새 기본 앱을 다뤘다. [Linuxiac](https://linuxiac.com/linux-mint-27-officially-released-with-full-wayland-support/) · [TechPowerUp](https://www.techpowerup.com/355280/linux-mint-27-goes-wayland-overhauls-system-apps-and-officially-fixes-hibernation) | 샘플 업무 폴더에서 공간 사용량과 파일 목록을 확인하고 압축을 푼 결과를 대조할 수 있다. Linux Mint 27 Cinnamon 환경이 필요하다. |
| **Fly.io Sprites 2.0으로 격리된 작업 환경 복제** | 12월 15일 일반 출시. 하나의 체크포인트에서 디스크와 설정을 물려받는 독립적인 작업 환경을 만들 수 있다. [Fly.io 공식 발표](https://fly.io/changelog/sprites-2-0-is-generally-available/) | 12월 16일 Enki는 에이전트별 작업 환경 복제의 활용처를 분석하면서 비용과 지원 범위도 비교했다. [Enki 기사](https://enkitools.com/news/fly-io-s-sprites-2-0-lets-one-agent-sandbox-fork-into-many-99ec5f) | 두 복제본의 파일을 달리 수정하며 독립성을 확인하는 실습이 가능하지만 클라우드 계정, 비용 관리, 셸 사용 지식이 필요하다. |
| **Google ADK for Java 2.0의 그래프 기반 에이전트 업무 흐름** | 12월 16일 공식 제품 발표. 그래프에서 에이전트·Java 함수·도구를 연결하고 인접 노드의 타입을 구성 시점에 검사한다. 노드별 재시도·제한 시간과 사람의 검토를 위한 실행 일시정지를 지원한다. [Google Developers Blog](https://developers.googleblog.com/announcing-adk-for-java-20-graph-based-workflows-for-production-jvm-agents/) | 12월 17일 Agent Signal은 노드 간 입력·출력 불일치와 재시도 시 부작용을 점검할 필요성을 다뤘다. 해당 브리핑은 Java 빌드나 API 호출을 실행하지 않았다고 명시한다. [Agent Signal 브리핑](https://www.rittikabuilds.com/reports/2026-12-17/) | 가상의 고객 요청 분류와 사람 검토 절차를 구성할 수 있다. Java 17 이상 및 SDK 설정과 프로그래밍 지식이 필요하다. |

관심 신호는 제품 제작사 이외의 매체가 공개적으로 다룬 내용과 활용 관점을 근거로 삼았다. 검색량, 조회수, 이용자 수는 확인하지 못했으므로 관심도의 수치나 순위를 제시하지 않는다. 후보의 기능은 공식 원문에서 확인한 범위에 한정하며, 이번 조사 단계에서 제품 실행·속도·비용을 실측하지 않았다.

## 선정 이유와 실습 범위

Mint 27은 파일 정리 업무를 GUI에서 수행하는 독자가 새 기능을 바로 이해하기 쉽다. 특히 Superlight에서 공간을 많이 차지하는 경로를 찾고 Nemo에서 이름과 미디어 내용을 확인한 다음, Unfold를 사용해 선정한 파일을 보관하는 과정이 하나의 업무 목표로 연결된다. 별도 기술 매체에서도 공간 분석과 미리보기 기능을 다뤘다. Sprites 2.0은 격리 작업에 유용하지만 클라우드 실습 진입 조건이 있고, ADK for Java 2.0은 그래프를 통한 통제에 유용하나 Java 개발 경험이 필요하다.

예를 들어 가상의 행사 운영팀이 사진, 짧은 영상, 자료 문서, 중복 복사본이 섞인 업무 폴더를 월말에 정리한다고 가정한다. 독자는 다음 과정을 따라간다.

- Superlight의 Storage에서 연습 폴더와 그 하위 경로의 공간 사용량을 살펴보고 측정값을 기록한다.
- Nemo에서 폴더 이름과 파일 이름을 확인하고 폴더 내 검색으로 후보를 좁힌다. 사진·영상·오디오의 미리보기로 보관 대상인지를 판단한다.
- 보관할 파일을 시험용 폴더에 복사하고 Unfold로 압축한 뒤 다른 폴더에 풀어 원본 목록과 파일 수, 크기, 열기 결과를 대조한다. 필요하면 내용 일치 여부를 추가 확인한다.
- 정리 전후의 공간 사용량과 보관 목록을 기록한다. 연습 폴더의 복사본만 정리하며 휴지통에 들어간 자료와 실제로 공간이 확보된 상태를 구분한다.

완성물은 **보관 대상 목록, 확인한 압축 파일, 정리 전후 저장 공간 점검표**다. 이 실습의 통과 기준은 보관 대상으로 고른 파일이 압축 해제 목록에 모두 나타나고 열 수 있으며, 공간 사용량이 달라진 원인을 독자가 설명할 수 있는 것이다. 요구 환경은 Linux Mint 27 Cinnamon이며 기존 업무 PC의 운영체제 교체나 실데이터 삭제를 요구하지 않는 별도의 실습 환경을 전제로 한다. 제품 공식 문서에서 지원이 확인되는 미리보기 형식과 검색 범위를 사용하고, 압축이 언제나 용량을 줄인다고 가정하지 않는다. [공식 새 기능](https://linuxmint.com/rel_adrien_whatsnew.php) · [공식 릴리스 노트](https://linuxmint.com/rel_adrien.php)

## 기존 책과의 중복 확인

12월 28일 위키독스 CLI의 `books list` 응답에서 저자 소유 목록 15건(추가 페이지 없음)의 제목을 확인하고, GitHub의 `hae02y` 저장소 목록에서 공개 저장소 53건의 이름과 설명을 비교했다. 확인 범위의 책 중 Linux Mint 27의 파일 탐색·저장 공간 점검·압축 보관을 결합한 같은 제목이나 실습 주제는 발견되지 않았다. [위키독스 저자 서가](https://wikidocs.net/profile/info/book/39209) · [GitHub 공개 저장소 목록](https://github.com/hae02y?tab=repositories)

| 인접한 기존 책 | 책의 기존 범위와 이번 기획 |
| --- | --- |
| [VS Code로 만드는 마크다운 인수인계서](https://wikidocs.net/book/22701) · [GitHub](https://github.com/hae02y/vscode-markdown-handoff) | 마크다운 문서의 표·코드 블록·순서도로 장애 대응 절차를 작성하고 검토한다. |
| [스캔한 소식지를 검색 가능한 EPUB으로](https://wikidocs.net/book/22514) · [GitHub](https://github.com/hae02y/scanned-newsletter-to-searchable-epub) | 스캔 지면을 검색 가능한 전자책으로 변환하고 읽기 순서를 점검한다. |
| [구글 드라이브에서 함께 검토하는 HTML 행사 보고서](https://wikidocs.net/book/22607) · [GitHub](https://github.com/hae02y/google-drive-html-event-report) | HTML 보고서를 한 파일로 공유하고 수신자가 그림과 표의 내용을 검토한다. |

다른 저자의 위키독스 책 [리눅스 민트 활용백서](https://wikidocs.net/273748)도 검색해 공개 목차를 확인했다. 설치, 초기 설정, 필수 앱, Wine, 원격 접속 등을 다룬 일반 입문서이며 확인한 설치 장의 최종 편집일은 2025년 1월 25일이다. 이번 기획은 2026년 12월 출시된 버전 27의 Nemo·Superlight·Unfold를 사용하는 월말 파일 보관과 공간 분석 문제에 집중한다. 중복 여부는 조회한 저자 목록과 검색으로 확인한 인접 도서 범위의 판단이다.
