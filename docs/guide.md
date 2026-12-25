# LastJ 사용 설명서

[처음 화면으로](../README.md)

LastJ는 터미널에서 명령으로 실행하는 CLI 도구입니다. 이 설명서의 `lastj`는 운영체제에 따라 이렇게 적습니다.

| 운영체제 | 적는 법 |
|---|---|
| Linux, Mac | `./lastj` |
| Windows 명령 프롬프트(CMD) | `lastj` |
| Windows PowerShell | `.\lastj` |

## 실행 환경

| 운영체제 | 필요한 버전 |
|---|---|
| Linux | 커널 3.2 이상 (RHEL, CentOS는 7 이상). x86-64, ARM64 |
| Windows | Windows 10, Windows Server 2016 이상 |
| Mac | macOS 12 이상 |

Java, Maven, Gradle, Git, SVN은 없어도 됩니다. 서버가 이보다 오래됐으면 WAR 파일을 다른 PC에 복사해 진단하십시오. 진단할 시스템의 Java 버전은 상관없습니다.

## 처음 실행하기

**Linux**

```sh
curl -LO https://github.com/springware-rnd/lastj/releases/latest/download/lastj_linux_amd64.tar.gz
tar xzf lastj_linux_amd64.tar.gz
./lastj scan app.war
```

**Mac**

Intel Mac은 파일 이름의 `arm64`를 `amd64`로 바꿉니다.

```sh
curl -LO https://github.com/springware-rnd/lastj/releases/latest/download/lastj_darwin_arm64.tar.gz
tar xzf lastj_darwin_arm64.tar.gz
./lastj scan app.war
```

브라우저로 내려받아 「확인되지 않은 개발자」 경고가 나오면 `xattr -d com.apple.quarantine lastj`를 한 번 실행합니다.

**Windows**

1. [lastj_windows_amd64.zip](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_windows_amd64.zip)을 받아 `C:\lastj`에 압축을 풉니다.
2. 시작 메뉴에서 `cmd`를 찾아 명령 프롬프트를 엽니다.
3. 아래 명령을 실행합니다. 경로에 빈칸이 있으면 큰따옴표로 묶습니다.

```bat
cd /d C:\lastj
lastj scan "D:\배포 파일\app.war"
```

명령 창이 익숙하지 않으면 `lastj.exe`를 더블클릭해 열린 창에 WAR 파일을 끌어다 놓아도 됩니다. 이때 「Windows의 PC 보호」 창이 나오면 「추가 정보」, 「실행」을 차례로 누릅니다. 보고서는 `lastj.exe`와 같은 폴더에 생깁니다.

## 진단할 대상

| 대상 | 명령 |
|---|---|
| WAR, EAR 파일 | `lastj scan app.war` |
| 배포 폴더, 소스 폴더 | `lastj scan /home/app/library` |
| Git 저장소 | `lastj scan https://git.example.com/team/app.git --user 계정` |
| Git 브랜치나 태그 | `lastj scan https://git.example.com/team/app.git --ref main --user 계정` |
| SVN 저장소 | `lastj scan https://svn.example.com/svn/app/trunk --user 계정` |
| SVN 저장소 (svn://) | `lastj scan svn://svn.example.com/app/trunk --user 계정` |

`--user`를 붙이면 암호를 묻습니다. GitHub처럼 암호 대신 토큰을 쓰는 곳은 토큰을 입력합니다. 운영 중인 것을 확인하려면 실제로 배포된 WAR를, 고칠 곳까지 알려면 소스를 진단하십시오.

진단할 때는 대상을 읽기만 하고, 저장소에서 받은 소스는 디스크에 쓰지 않습니다. `--fix`를 붙이면 고칠 사본을 새 폴더에 만듭니다.

## 자주 쓰는 선택 항목

| 선택 항목 | 하는 일 |
|---|---|
| `-o result.html` | 보고서 파일 이름을 정합니다. 기본은 실행한 폴더의 `lastj-report.html`입니다 |
| `--offline` | 인터넷에 접속하지 않습니다 |
| `--maven-repo 주소` | 사내 라이브러리 저장소(Nexus 등)를 함께 찾습니다 |
| `--fix` | 저장소의 사본을 자동으로 고칩니다 |
| `--lang en` | 화면과 보고서를 영어로 만듭니다. 환경 변수 `LASTJ_LANG`으로도 정합니다 |
| `--help` | 전체 선택 항목을 봅니다 |

같은 이름의 보고서가 있으면 만든 시각을 붙여 `report-backup` 폴더로 옮깁니다(예: `report-backup/lastj-report-20261225-103015.html`).

## 프록시를 거쳐야 할 때

회사 프록시를 거쳐 인터넷에 접속하면 실행하기 전에 주소를 지정합니다.

```sh
export HTTPS_PROXY=http://proxy.example.com:8080
```

Windows 명령 프롬프트에서는 이렇게 합니다.

```bat
set HTTPS_PROXY=http://proxy.example.com:8080
```

## 스크립트에서 실행하기

WAR 파일이나 폴더를 진단할 때는 실행 중에 묻는 것이 없어 cron이나 CI에서 실행할 수 있습니다. 저장소를 진단할 때는 암호를 환경 변수 `LASTJ_PASSWORD`로 주면 묻지 않습니다. 종료 코드는 아래와 같습니다. 취약점이 나와도 진단이 끝나면 0입니다.

| 종료 코드 | 뜻 |
|:-:|---|
| 0 | 끝남 |
| 1 | 오류 |
| 2 | 잘못된 명령 |
| 3 | 끝났지만 읽지 못한 파일이 있음. 보고서는 만듭니다 |

## 밖으로 나가는 정보

- **읽기만 합니다.** 진단하는 시스템을 실행하거나 고치지 않습니다. 운영 서버에 올릴 필요 없이, WAR 파일을 다른 PC에 복사해 진단해도 됩니다.
- **소스, WAR 파일, 보고서를 밖으로 보내지 않습니다.** 보고서는 명령을 실행한 컴퓨터에만 생깁니다.
- **인터넷에서는 자료를 내려받기만 합니다.** 최신 취약점 자료와 공개 라이브러리를 받으며, 이때 공개 저장소에 전달되는 것은 이미 공개된 라이브러리의 이름과 버전뿐입니다. 사내 라이브러리 이름은 공개 저장소에 보내지 않습니다.
- **접속을 아예 막을 수도 있습니다.** WAR 파일이나 폴더를 진단할 때 `--offline`을 붙이면 인터넷에 접속하지 않습니다. 이때 취약점까지 보려면 아래 「폐쇄망에서 쓰기」의 자료 파일이 필요합니다.

## 폐쇄망에서 쓰기

1. 인터넷이 되는 PC에서 `lastj pack`을 실행합니다. 최신 취약점 자료가 `lastj-pack-날짜.lastjpack` 파일로 만들어집니다.
2. 실행 파일과 이 파일을 폐쇄망의 같은 폴더에 넣습니다.
3. `lastj scan app.war --offline`을 실행합니다.

이 파일이 없으면 라이브러리 목록은 나오지만 취약점은 확인할 수 없습니다. 새로 나온 취약점까지 보려면 파일을 다시 만들어 반입하십시오.

반입할 PC와 폐쇄망 서버의 운영체제가 다르면, 실행 파일은 폐쇄망 서버에 맞는 것을 받으십시오. 자료 파일은 운영체제와 상관없이 같습니다.

소스를 진단하는데 라이브러리 파일이 소스에 없으면 `--maven-repo`로 사내 저장소 주소를 지정하십시오.

## 보고서에 담기는 것

| 구분 | 내용 |
|---|---|
| 먼저 할 일 | 급한 것부터 적은 할 일과 올릴 버전 |
| 취약점, 지원 종료 | 취약점이 있는 라이브러리, 실제 공격에 쓰인 것, 지원이 끝난 제품 |
| 올리는 방법 | 라이브러리 버전을 올리는 작업 순서. 고칠 파일과 줄, 붙여 넣을 내용, 받을 파일, 필요한 Java·Spring, 올린 뒤 확인 방법. 폐쇄망에 파일을 들여오는 방법 포함 |
| 살펴볼 코드 | Java 21에서 없어진 기능, javax → jakarta, 전자정부 패키지 이름, 그 밖에 버전을 올리면 문제가 되는 코드와 설정 |
| 올린 뒤 오류가 날 때 | 오류 문구별 원인과 해결 |
| 확인하지 못한 것 | 읽지 못한 파일, 이름이나 버전을 모르는 라이브러리 |
| 전체 라이브러리 | 버전, 사용 여부와 근거 |

보고서는 HTML 파일 하나입니다. 위쪽의 버튼으로 PDF(인쇄), JSON, Markdown으로 저장합니다. JSON은 다른 프로그램이 읽는 자료이며 형식 이름은 `lastj-report/1`입니다.

## 라이브러리를 찾는 방법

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

암호는 실행하면 묻습니다. 환경 변수 `LASTJ_MAVEN_PASSWORD`로도 줄 수 있습니다. 계정은 첫 번째 주소의 서버에만 보냅니다. 공개 저장소에는 Maven Central에 이미 공개된 라이브러리(내장한 이름 표로 가립니다)와, 공개된 pom에 적힌 부모·BOM·의존 라이브러리의 이름만 보내고, 사내 라이브러리 이름은 지정한 저장소에만 보냅니다. `--offline`이면 공개 저장소에 접속하지 않습니다. 진단할 대상으로 적은 Git, SVN 주소에는 접속합니다. 대상에 적힌 저장소에는 접속하지 않고 주소만 알려 줍니다. Confluent, Spring, JBoss처럼 제조사가 누구나 받게 연 저장소가 적혀 있으면 예외로, 다른 곳에 없는 라이브러리를 그 저장소에 묻습니다. 이때도 그 제조사가 내는 그룹과 이미 공개된 이름만 보냅니다.

## 자동 수정

저장소(git, svn)를 진단할 때 `--fix`를 붙이면 저장소를 새 폴더에 내려받아, 보고서가 고치라고 한 것 가운데 글자를 바꾸면 끝나는 것을 고칩니다. 기본은 꺼져 있습니다. 저장소에는 올리지 않으며, 고친 폴더를 IDE로 열어 작업을 이어 갑니다. 폴더나 WAR처럼 소스 저장소가 아닌 대상은 고치지 않습니다.

라이브러리는 쓰는 법이 그대로인 버전까지만 올립니다. 버전의 첫 숫자가 바뀌어 코드를 고쳐야 할 수 있는 것은 `--fix-also major`를 붙여야 올리고, 붙이지 않으면 보고서에 남깁니다.

```
lastj scan https://git.example.com/team/app.git --fix
lastj scan https://git.example.com/team/app.git --fix --fix-release 5.1 --fix-also charset=MS949,locale
```

| 구분 | 내용 |
|---|---|
| 고치는 것 | javax → jakarta, `egovframework.rte` → `org.egovframe.rte`, 옮겨진 클래스, 빌드 파일의 라이브러리 버전과 좌표, 빠진 JDK 기능의 라이브러리 추가, 없어진 JVM 옵션, JSP·web.xml의 옛 표기, 파일로 둔 jar 교체 |
| 골라야 고치는 것 (`--fix-also`) | 동작이 달라질 수 있는 것. 아래 표에서 고릅니다 |
| 고치지 않는 것 | 다시 짜야 하는 코드, 업무를 보고 판단할 것. 고친 폴더를 다시 점검한 보고서(`…-fixed.html`)에 남습니다 |

`--fix-also`에 쉼표로 이어 적는 이름은 다음과 같습니다.

| 이름 | 고치는 것 |
|---|---|
| `charset=MS949` | 실행 옵션에 지금 서버의 문자셋을 적습니다. 적지 않으면 Java 18부터 UTF-8을 써서 한글이 깨질 수 있습니다 |
| `locale` | 날짜와 통화를 옛 형식으로 표시하는 실행 옵션을 더합니다. Java 22까지만 쓸 수 있습니다 |
| `do` | 주소 매핑에 `.do`를 붙입니다. 붙이지 않으면 Spring 5.3부터 404가 날 수 있습니다 |
| `controller` | `@RequestMapping`만 있는 클래스에 `@Controller`를 붙입니다. 없으면 Spring 6부터 404가 납니다 |
| `initbinder` | `initBinder` 메서드에서 새 Spring이 받지 않는 `WebRequest` 인자를 뺍니다 |
| `libext` | Java 9부터 없어진 `java.ext.dirs`, `java.endorsed.dirs` 옵션을 지웁니다. 그 폴더의 jar는 직접 옮겨야 합니다 |
| `major` | 버전의 첫 숫자가 바뀌어 코드를 고쳐야 할 수 있는 라이브러리까지 올립니다 |

전자정부 표준프레임워크의 판이 여럿이면 가장 새 정식판으로 고치고, 다른 판(베타 포함)으로 고치는 방법을 결과에 알려 줍니다. `--fix-release 판`으로 고릅니다.

고친 폴더는 `<저장소 이름>-fixed`이고 `--fix-dir`로 바꿉니다. 고친 뒤에는 그 폴더를 다시 진단해 고치기 전과 견준 보고서를 함께 만듭니다.

고친 폴더가 이미 있으면 지우고 다시 할지 묻고, `yes`를 입력해야 지웁니다. 거기서 고친 것은 모두 사라집니다. 화면에서 물을 수 없는 실행(CI 등)에서는 멈춥니다.

빌드는 실행하지 않습니다. 인터넷이 없는데 새로 필요한 라이브러리를 구할 수 없으면 아무것도 고치지 않고 목록을 보고서에 적습니다. 그 파일들을 반입해 한 폴더에 모으고 `--fix-lib 폴더`를 붙여 다시 실행합니다.

## 라이브러리를 쓰는지 확인하는 방법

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

## 진단 팩

취약점, 실제 공격 목록, 지원 종료일을 담은 파일입니다. 인터넷이 되면 최신 자료를 받아 쓰고, 안 되면 반입한 팩을 씁니다. 이 자료를 받을 때 대상 시스템의 정보는 보내지 않습니다.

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

## 아직 안 되는 것

- 실행해야 정해지는 빌드 내용(조건문 안의 선언, 직접 만든 외부 플러그인 등). 보고서에 「확인하지 못한 것」으로 적습니다. 빌드하는 PC의 출력을 `--deps`로 넘기면 채워집니다.
- `pom.groovy`, `pom.yml`, `build.kt`, `build.boot` 등 드문 빌드 파일. 있으면 「확인하지 못한 것」에 적습니다.
- 이름만 적힌 서버 공유 라이브러리(WebLogic, JEUS, JBoss). 서버에 있는 jar의 버전은 대상만으로 알 수 없습니다.
- `http(s)` SVN의 리비전 지정 (`svn://`는 `--ref 번호`로 됩니다), `svn+ssh://` 주소
- `WEB-INF/lib`에 jar로 넣은 자체 업무 코드. 라이브러리로 다루므로 Java 버전과 `javax` 집계에 들지 않습니다.
- 취약한 메서드를 실제로 부르는지. 라이브러리를 쓰는지까지만 확인합니다.
- 실행해야 드러나는 문제. 파일만 보고 알 수 있는 것을 찾습니다.
- 올릴 버전끼리의 전체 호환성. 필요한 Java·Spring과 함께 올릴 라이브러리는 적지만, 빌드와 업무 시험으로 확인해야 합니다.
- WebLogic, JEUS, Tomcat 같은 서버 제품과 운영체제의 패치 여부
- CVS 저장소 주소. 내려받은 폴더로 진단합니다.
