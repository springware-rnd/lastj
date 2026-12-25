# <img src="assets/icon.svg" width="40" height="40" alt="" align="top"> LastJ

개발 중인 알파판입니다. 최신 버전은 [Releases](https://github.com/springware-rnd/lastj/releases/latest)에서 확인합니다.

오래된 Java 시스템을 새 버전으로 옮기는 도구입니다. 지금 환경을 크게 바꾸지 않고 라이브러리만 올리는 것부터 Java 21 이관까지, 시스템에 맞는 길을 고를 수 있게 합니다. Spring, Spring Boot 등 일반 Java 시스템이 대상이며 전자정부 표준프레임워크도 지원합니다. 폐쇄망에서도 AI와 인터넷 없이 동작합니다.

## 내려받기

설치 없이 압축을 풀어 바로 실행합니다.

| 운영체제 | 파일 |
|---|---|
| Windows 64비트 | [lastj_windows_amd64.zip](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_windows_amd64.zip) |
| Windows 32비트 | [lastj_windows_386.zip](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_windows_386.zip) |
| Linux x86-64 | [lastj_linux_amd64.tar.gz](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_linux_amd64.tar.gz) |
| Linux ARM64 | [lastj_linux_arm64.tar.gz](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_linux_arm64.tar.gz) |
| macOS Apple Silicon | [lastj_darwin_arm64.tar.gz](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_darwin_arm64.tar.gz) |
| macOS Intel | [lastj_darwin_amd64.tar.gz](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_darwin_amd64.tar.gz) |

지난 판과 파일 확인값(`SHA256SUMS.txt`)은 [Releases](https://github.com/springware-rnd/lastj/releases)에 있습니다. macOS에서 「확인되지 않은 개발자」라며 실행이 막히면 `xattr -d com.apple.quarantine lastj`를 한 번 실행합니다.

## 주요 기능

- **배포본만 있어도 진단합니다.** WAR, EAR, 폴더, git·svn 저장소를 받습니다. Java, Maven, Gradle을 설치하지 않고 실행 파일 하나로 돕니다.
- **대상을 빌드하거나 실행하지 않습니다.** 빌드 파일을 읽어 간접으로 쓰는 라이브러리까지 계산합니다.
- **위험을 한 보고서에 모읍니다.** 취약점, 실제 공격에 쓰인 취약점, 지원 종료일.
- **쓰는 라이브러리인지 가립니다.** 업무 코드에서 참조를 따라가 직접 사용, 간접 사용, 사용 안 함으로 나누고 근거를 적습니다.
- **라이브러리 버전을 올리는 방법까지 적습니다.** 작업 순서, 고칠 파일과 줄, 받을 파일, 올린 뒤 오류가 날 때의 해결.
- **지금 환경에 맞는 길을 고릅니다.** 라이브러리만 올리기부터 Java 21 이관까지. 전자정부 표준프레임워크의 판도 고를 수 있습니다.
- **폐쇄망에서 씁니다.** 진단 팩을 반입하면 인터넷 없이 진단합니다. AI를 쓰지 않습니다.
- **소스를 자동으로 수정합니다.** `--fix`는 저장소 사본에서 javax → jakarta, 패키지 이름, 라이브러리 버전, JVM 옵션 등을 고칩니다.

## 다른 도구와의 비교

2026-12-25에 각 제품의 공개 자료를 보고 적었습니다. 제품은 자주 바뀌므로 도입 전에 다시 확인하십시오.

O는 됩니다, △는 일부만 되거나 조건이 있습니다, X는 안 되거나 공개 자료에서 그 기능을 찾지 못했다는 뜻입니다.

| 기능 | **LastJ** | OpenRewrite | Red Hat MTA | GitHub Copilot modernization | OWASP Dependency-Check |
|---|:-:|:-:|:-:|:-:|:-:|
| 소스 없이 WAR·EAR 진단 | O | X | O | X | O |
| Java·빌드 도구 없이 실행 | O | X | △ (컨테이너 필요) | X | X (Java 필요) |
| 인터넷 없이 사용 | O | △ (내부 저장소 구성) | △ (결과가 줄 수 있음) | X | △ (자료를 미리 준비) |
| 알려진 취약점(CVE) | O | O | X | O | O |
| 지원 종료 | O | X | X | O | X |
| 라이브러리 사용 여부 확인 | O | △ (소스 필요) | X | X | X |
| 올릴 라이브러리 버전과 고칠 파일 안내 | O | △ | △ | O | X |
| 소스 자동 수정 | O | O | △ (AI 기능) | O | X |

| 구분 | **LastJ** | OpenRewrite | Red Hat MTA | GitHub Copilot modernization | OWASP Dependency-Check |
|---|---|---|---|---|---|
| 주된 일 | **라이브러리 취약점·지원 종료 진단, 버전 업그레이드 방법 안내** | 레시피로 코드 변환 | 이관 분석 | AI로 업그레이드와 수정 | 취약점 점검 |
| 비용·라이선스 | **비영리·자체 사용 무료, 돈 받는 프로젝트는 유료** | 핵심은 Apache 2.0, 일부는 별도 라이선스·유료 | Red Hat 제품 | Copilot 요금제 | 무료 (Apache 2.0) |

자료: [OpenRewrite 라이선스](https://docs.openrewrite.org/licensing/openrewrite-licensing), [OpenRewrite 취약점 레시피](https://docs.openrewrite.org/recipes/java/dependencies/dependencyvulnerabilitycheck), [OpenRewrite 미사용 의존성 레시피](https://docs.openrewrite.org/recipes/java/dependencies/removeunuseddependencies), [MTA CLI 안내](https://docs.redhat.com/en/documentation/migration_toolkit_for_applications/7.3/html-single/cli_guide/index), [Kantra](https://github.com/konveyor/kantra) (MTA의 기반인 Konveyor의 CLI), [Copilot modernization FAQ](https://learn.microsoft.com/en-us/azure/developer/java/migration/migrate-github-copilot-app-modernization-for-java-faq), [Dependency-Check 분석기](https://dependency-check.github.io/DependencyCheck/analyzers/index.html)

## 사용법

```
lastj scan app.war
lastj scan app.ear -o result.html
lastj scan https://git서버/그룹/저장소.git --ref main --user 계정
lastj scan https://svn서버/svn/프로젝트/trunk --user 계정
lastj scan svn://svn서버/프로젝트/trunk --user 계정
lastj --help           # 전체 선택 항목
```

Windows에서는 `lastj.exe`를 더블클릭하고, 열린 창에 WAR 파일이나 폴더를 끌어다 놓아도 됩니다. 실행 파일 아이콘 위에 바로 끌어다 놓아도 됩니다. 이때 보고서는 실행 파일과 같은 폴더에 생깁니다.

보고서는 실행한 폴더에 `lastj-report.html`로 만들어집니다. 다른 이름은 `-o`로 정합니다. 같은 이름의 보고서가 있으면 만든 시각을 붙여 같은 곳의 `report-backup` 폴더로 옮깁니다(예: `report-backup/lastj-report-20261225-103015.html`).

종료 코드는 0이 끝남, 1이 오류, 2가 잘못된 명령, 3이 끝났지만 읽지 못한 파일이 있음입니다. 3이어도 보고서는 만듭니다.

형상 클라이언트나 Java를 설치할 필요가 없습니다. 대상은 읽기만 하고, 받은 소스는 디스크에 쓰지 않습니다.

화면과 보고서의 언어는 `--lang`으로 정합니다. `ko`와 `en`이 있고 기본은 `ko`입니다. 환경 변수 `LASTJ_LANG`으로도 정할 수 있습니다.

```
lastj scan app.war --lang en
```

### 보고서에 담기는 것

| 구분 | 내용 |
|---|---|
| 먼저 할 일 | 급한 것부터 적은 할 일과 올릴 버전 |
| 취약점, 지원 종료 | 취약점이 있는 라이브러리, 실제 공격에 쓰인 것, 지원이 끝난 제품 |
| 올리는 방법 | 라이브러리 버전을 올리는 작업 순서. 고칠 파일과 줄, 붙여 넣을 내용, 받을 파일, 필요한 Java·Spring, 올린 뒤 확인 방법. 폐쇄망에 파일을 들여오는 방법 포함 |
| 살펴볼 코드 | Java 21에서 없어진 기능, javax → jakarta, 전자정부 패키지 이름, 파일만 보고 알 수 있는 이관 케이스 |
| 올린 뒤 오류가 날 때 | 오류 문구별 원인과 해결 |
| 확인하지 못한 것 | 읽지 못한 파일, 이름이나 버전을 모르는 라이브러리 |
| 전체 라이브러리 | 버전, 사용 여부와 근거 |

보고서는 HTML 파일 하나입니다. 위쪽의 버튼으로 PDF(인쇄), JSON, Markdown으로 저장합니다. JSON은 다른 프로그램이 읽는 자료이며 형식 이름은 `lastj-report/1`입니다.

### 라이브러리를 찾는 방법

배포본(WAR, EAR, 실행형 jar)이 있으면 그 안의 jar가 기준입니다. 없으면 빌드 파일을 읽어 간접으로 쓰는 라이브러리까지 계산합니다. 빌드 도구와 대상의 스크립트는 실행하지 않습니다.

| 구분 | 읽는 것 |
|---|---|
| 배포본 | WAR, EAR, EJB jar, RAR, SAR, HAR, PAR, AAR 등을 안에 든 것까지 끝까지 펼침. Spring Boot jar, jar 안의 jar, `lib` 폴더의 zip, 한 jar에 합쳐 넣은 라이브러리 |
| 빌드 도구 | Maven, Gradle(Groovy, Kotlin, 버전 카탈로그, 잠금 파일, `apply from`, `buildSrc`), Ant, Maven Ant Tasks, Ivy, Maven 1, sbt, Mill, Bazel, Buck, Leiningen, deps.edn, Buildr, Grails 2, Play 1 |
| 소스 안의 선언 | Groovy `@Grab`, Kotlin 스크립트 `@file:DependsOn`, JBang `//DEPS` |
| 개발 도구 설정 | Eclipse, IntelliJ, NetBeans (빌드 파일이 없을 때만) |
| 실행·배포 설정 | `MANIFEST.MF`, 셸과 배치 파일, Dockerfile, JNLP, Karaf, WebLogic, JEUS, JBoss |

라이브러리 정보는 내장 사전, 이 PC의 Maven·Gradle 저장 폴더, `--maven-repo`로 지정한 저장소, 공개 저장소의 사본 순서로 찾습니다. 공개 저장소의 사본은 인터넷이 될 때만 묻습니다. 대상에 jar 파일이 없으면 이 PC, 지정한 저장소, 공개 저장소(Maven 공개 저장소와 그 사본, 전자정부 저장소) 순서로 받아 업무 시스템이 쓰는지 확인합니다. 폐쇄망이면 `--maven-repo`로 사내 저장소 주소를 지정합니다. 공개 저장소에서 받은 파일은 이 PC의 사용자 캐시 폴더 `lastj/jars`에 두고 다시 쓰며, 읽기만 하고 실행하지 않습니다. 사내 라이브러리는 내장 사전에 없으므로 저장소를 지정해야 간접으로 쓰는 것까지 알 수 있습니다.

```
lastj scan 대상 --maven-repo https://nexus서버/repository/maven-public/ --maven-user 계정
lastj scan 대상 --deps deps.txt     # mvn dependency:tree 또는 gradle dependencies의 출력
```

암호는 실행하면 묻습니다. 환경 변수 `LASTJ_MAVEN_PASSWORD`로도 줄 수 있습니다. 계정은 첫 번째 주소의 서버에만 보냅니다. 공개 저장소에는 Maven Central에 이미 공개된 라이브러리(내장한 이름 표로 가립니다)와, 공개된 pom에 적힌 부모·BOM·의존 라이브러리의 이름만 보내고, 사내 라이브러리 이름은 지정한 저장소에만 보냅니다. `--offline`이면 공개 저장소에 접속하지 않습니다. 대상에 적힌 저장소에는 접속하지 않고 주소만 알려 줍니다. Confluent, Spring, JBoss처럼 제조사가 누구나 받게 연 저장소가 적혀 있으면 예외로, 다른 곳에 없는 라이브러리를 그 저장소에 묻습니다. 이때도 그 제조사가 내는 그룹과 이미 공개된 이름만 보냅니다.

### 자동 수정

라이브러리는 쓰는 법이 그대로인 버전까지만 올립니다. 메이저 버전이 바뀌어 코드를 고쳐야 할 수 있는 것은 `--fix-also major`를 붙여야 올리고, 붙이지 않으면 보고서에 남깁니다.

저장소(git, svn)를 진단할 때 `--fix`를 붙이면 저장소를 새 폴더에 내려받아, 보고서가 고치라고 한 것 가운데 글자를 바꾸면 끝나는 것을 고칩니다. 기본은 꺼져 있습니다. 저장소에는 올리지 않으며, 고친 폴더를 IDE로 열어 작업을 이어 갑니다. 폴더나 WAR처럼 소스 저장소가 아닌 대상은 고치지 않습니다.

```
lastj scan https://git.example.com/team/app.git --fix
lastj scan https://git.example.com/team/app.git --fix --fix-release 5.1 --fix-also charset=MS949,locale
```

| 구분 | 내용 |
|---|---|
| 고치는 것 | javax → jakarta, `egovframework.rte` → `org.egovframe.rte`, 옮겨진 클래스, 빌드 파일의 라이브러리 버전과 좌표, 빠진 JDK 기능의 라이브러리 추가, 없어진 JVM 옵션, JSP·web.xml의 옛 표기, 파일로 둔 jar 교체 |
| 골라야 고치는 것 (`--fix-also`) | `charset=문자셋`, `locale`, `do`, `controller`, `initbinder`, `libext`, `major`(메이저 버전이 바뀌는 것까지) |
| 고치지 않는 것 | 다시 짜야 하는 코드, 업무를 보고 판단할 것. 고친 폴더를 다시 점검한 보고서(`…-fixed.html`)에 남습니다 |

전자정부 표준프레임워크의 판이 여럿이면 가장 새 정식판으로 고치고, 다른 판(베타 포함)으로 고치는 방법을 결과에 알려 줍니다. `--fix-release 판`으로 고릅니다.

고친 폴더는 `<저장소 이름>-fixed`이고 `--fix-dir`로 바꿉니다. 고친 뒤에는 그 폴더를 다시 진단해 고치기 전과 견준 보고서를 함께 만듭니다.

고친 폴더가 이미 있으면 지우고 다시 할지 묻고, `yes`를 입력해야 지웁니다. 거기서 고친 것은 모두 사라집니다. 화면에서 물을 수 없는 실행(CI 등)에서는 멈춥니다.

빌드는 실행하지 않습니다. 인터넷이 없는데 새로 필요한 라이브러리를 구할 수 없으면 아무것도 고치지 않고 목록을 보고서에 적습니다. 그 파일들을 반입해 한 폴더에 모으고 `--fix-lib 폴더`를 붙여 다시 실행합니다.

### 라이브러리를 쓰는지 확인하는 방법

업무 코드에서 시작해 참조하는 클래스를 끝까지 따라가고, 「전체 라이브러리」 표에 라이브러리마다 아래 가운데 하나로 적습니다. 대상의 코드는 실행하지 않으며 Java가 없어도 됩니다.

| 사용 여부 | 뜻 |
|---|---|
| 직접 사용 | 업무 코드나 설정에서 바로 씁니다 |
| 간접 사용 | 업무 코드나 설정에는 없지만, 쓰이는 다른 라이브러리가 쓰거나 Java·WAS·프레임워크가 jar 안의 등록 정보(`META-INF/services` 등)를 보고 불러옵니다 |
| 사용 안 함 | 위 어디에서도 쓰는 곳을 찾지 못했습니다. 뺄 수 있는지 검토합니다 |
| 확인 못 함 | jar 파일을 구하지 못했거나 읽지 못한 업무 파일이 있는 등의 까닭으로 확인하지 못했습니다. 라이브러리 이름을 누르면 까닭이 나옵니다 |

- class 파일이 있으면 그 내용을, 없으면 Java 소스를 봅니다. JSP는 Tomcat의 변환 규칙에 따라 Java 코드로 바꾸어 봅니다.
- EAR의 EJB jar와 RAR, SAR 안의 클래스는 업무 코드로 봅니다. `WEB-INF/lib`의 jar는 그 WAR에서만 보입니다.
- 「사용 안 함」인 라이브러리의 취약점도 건수에서 빼지 않습니다. 할 일만 올리기에서 빼기로 바뀝니다.
- 실행 중에 이름을 만들어 부르는 코드는 찾지 못하므로, 라이브러리를 뺀 뒤에는 업무 시험이 필요합니다.

### 진단 팩

취약점, 실제 공격 목록, 지원 종료일을 담은 파일입니다. 인터넷이 되면 최신 자료를 받아 쓰고, 안 되면 반입한 팩을 씁니다. 대상 시스템의 정보는 밖으로 보내지 않습니다.

```
lastj pack             # 인터넷이 되는 곳에서 lastj-pack-날짜.lastjpack 만들기
lastj pack info lastj-pack-20261225.lastjpack
lastj scan app.war     # 같은 폴더의 팩을 스스로 찾습니다. 직접 지정은 --pack
```

| 자료 | 출처 |
|---|---|
| 취약점 | [OSV](https://osv.dev) Maven |
| 실제 공격 목록 | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| 지원 종료일 | [endoflife.date](https://endoflife.date) |
| 전자정부 지원 기간, 센터 패치판, 옮길 판과 고칠 것 | 직접 확인해 적음 |

### 아직 안 되는 것

- 실행해야 정해지는 빌드 내용(조건문 안의 선언, 직접 만든 외부 플러그인 등). 보고서에 「확인하지 못한 것」으로 적습니다. 빌드하는 PC의 출력을 `--deps`로 넘기면 채워집니다.
- `pom.groovy`, `pom.yml`, `build.kt`, `build.boot` 등 드문 빌드 파일. 있으면 「확인하지 못한 것」에 적습니다.
- 이름만 적힌 서버 공유 라이브러리(WebLogic, JEUS, JBoss). 서버에 있는 jar의 버전은 대상만으로 알 수 없습니다.
- `http(s)` SVN의 리비전 지정 (`svn://`는 `--ref 번호`로 됩니다), `svn+ssh://` 주소
- `WEB-INF/lib`에 jar로 넣은 자체 업무 코드. 라이브러리로 다루므로 Java 버전과 `javax` 집계에 들지 않습니다.
- 취약한 메서드를 실제로 부르는지. 라이브러리를 쓰는지까지만 확인합니다.
- 실행해야 드러나는 이관 케이스. 파일만 보고 알 수 있는 것을 찾습니다.
- 올릴 버전끼리의 전체 호환성. 필요한 Java·Spring과 함께 올릴 라이브러리는 적지만, 빌드와 업무 시험으로 확인해야 합니다.
- WAS 판정, CVS 저장소 (1차 범위에서 제외. CVS는 내려받은 폴더로 진단합니다)

## 문의

결함과 제안은 [Issues](https://github.com/springware-rnd/lastj/issues)에 남겨 주십시오. 누구나 볼 수 있는 곳이니 업무 소스, 보고서, 서버 주소와 계정은 올리지 마십시오.

## 라이선스

이 도구로 수익을 내면 유료, 아니면 무료입니다.

| 쓰는 경우 | 비용 |
|---|---|
| 개인의 학습, 연구, 취미 | 무료 |
| 법인(은행 등)이나 개인사업자가 자기 업무와 자기 시스템에 사용 | 무료 |
| 정부기관, 학교, 공익단체의 사용 | 무료 |
| 다른 곳의 프로젝트를 맡아 돈을 받는 사용 (SI, 외주, 컨설팅). 법인, 프리랜서 모두 해당 | 유료 |

은행이 자기 시스템을 직접 점검하는 것은 무료입니다. 그 일을 프로젝트로 발주해 SI가 수행하면서 쓰는 것은 유료입니다.

프로그램을 수정하거나 역분석하거나 다른 사람에게 재배포할 수 없습니다. 다른 사람에게는 파일 대신 내려받기 주소를 알려 주십시오. 정확한 조건은 [LICENSE](LICENSE)를 따릅니다. 상업 라이선스는 [스프링웨어](https://www.springware.kr)에 문의하십시오.

### 함께 든 오픈소스와 공개 자료

아래의 것은 LastJ 라이선스가 아니라 각자의 라이선스를 따릅니다.

- 실행 파일에 든 Go 라이브러리와 공개 자료: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). 실행 파일에서는 `lastj licenses`로 봅니다.

Java는 Oracle, Spring은 Broadcom의 상표입니다. 그 밖의 제품 이름도 각 소유자의 상표입니다. LastJ는 이들 회사와 관계가 없으며 보증을 받지 않았습니다.
