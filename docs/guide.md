# LastJ 사용 설명서

[처음 화면으로](../README.md)

LastJ는 터미널에서 명령으로 실행하는 CLI 도구입니다. 이 설명서에 나오는 `lastj`는 운영체제에 따라 다음과 같이 입력합니다.

| 운영체제 | 입력 |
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

Java, Maven, Gradle, Git, SVN은 필요하지 않습니다. 진단할 시스템의 Java 버전에도 제한이 없습니다. 서버의 운영체제가 위 버전보다 오래됐으면 WAR 파일을 다른 PC에 복사해 진단하십시오.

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
3. 아래 명령을 실행합니다. 경로에 공백이 있으면 큰따옴표로 묶습니다.

```bat
cd /d C:\lastj
lastj scan "D:\배포 파일\app.war"
```

참고: `lastj.exe`를 더블클릭하고, 열린 창에 WAR 파일을 끌어다 놓아 진단할 수도 있습니다. 「Windows의 PC 보호」 창이 나오면 「추가 정보」, 「실행」을 차례로 누릅니다. 이때 보고서는 `lastj.exe`와 같은 폴더에 저장됩니다.

## 진단 대상

| 대상 | 명령 |
|---|---|
| WAR, EAR 파일 | `lastj scan app.war` |
| 배포 폴더, 소스 폴더 | `lastj scan /home/app/library` |
| Git 저장소 | `lastj scan https://git.example.com/team/app.git --user 계정` |
| Git 브랜치나 태그 | `lastj scan https://git.example.com/team/app.git --ref main --user 계정` |
| SVN 저장소 | `lastj scan https://svn.example.com/svn/app/trunk --user 계정` |
| SVN 저장소 (svn://) | `lastj scan svn://svn.example.com/app/trunk --user 계정` |

`--user`를 붙이면 암호를 묻습니다. GitHub처럼 암호 대신 토큰을 쓰는 곳은 토큰을 입력합니다.

운영 중인 시스템의 상태는 배포된 WAR 파일로, 고칠 파일과 줄은 소스로 확인합니다.

진단할 때는 대상을 읽기만 하고, 저장소에서 받은 소스는 디스크에 쓰지 않습니다. `--fix`를 붙이면 수정할 사본을 새 폴더에 만듭니다.

## 주요 선택 항목

| 선택 항목 | 하는 일 |
|---|---|
| `-o result.html` | 보고서 파일 이름을 정합니다. 기본은 실행한 폴더의 `lastj-report.html`입니다 |
| `--offline` | 인터넷에 접속하지 않습니다 |
| `--maven-repo 주소` | 사내 라이브러리 저장소(Nexus 등)에서도 라이브러리를 찾습니다 |
| `--fix` | 저장소의 사본을 자동으로 수정합니다 |
| `--lang en` | 화면과 보고서를 영어로 표시합니다. 환경 변수 `LASTJ_LANG`으로도 지정할 수 있습니다 |
| `--help` | 전체 선택 항목을 봅니다 |

같은 이름의 보고서가 이미 있으면, 이전 보고서에 만든 시각을 붙여 `report-backup` 폴더로 옮깁니다(예: `report-backup/lastj-report-20261225-103015.html`).

## 프록시 설정

회사 프록시를 거쳐 인터넷에 접속하는 환경에서는 실행하기 전에 프록시 주소를 지정합니다.

```sh
export HTTPS_PROXY=http://proxy.example.com:8080
```

Windows 명령 프롬프트에서는 다음과 같이 지정합니다.

```bat
set HTTPS_PROXY=http://proxy.example.com:8080
```

## 스크립트에서 실행하기

WAR 파일이나 폴더를 진단할 때는 입력을 요구하지 않으므로 cron이나 CI에서 실행할 수 있습니다. 저장소를 진단할 때는 암호를 환경 변수 `LASTJ_PASSWORD`로 지정하면 묻지 않습니다.

종료 코드는 다음과 같습니다. 취약점이 발견되어도 진단을 마치면 0입니다.

| 종료 코드 | 뜻 |
|:-:|---|
| 0 | 진단을 마침 |
| 1 | 오류 |
| 2 | 잘못된 명령 |
| 3 | 진단을 마쳤지만 읽지 못한 파일이 있음 (보고서는 만듦) |

## 자료 보안

- **읽기만 합니다.** 진단하는 시스템을 실행하거나 고치지 않습니다. 운영 서버가 아닌 PC에 WAR 파일을 복사해 진단할 수 있습니다.
- **소스, WAR 파일, 보고서를 외부로 보내지 않습니다.** 보고서는 명령을 실행한 컴퓨터에만 저장합니다.
- **인터넷에서는 자료를 내려받기만 합니다.** 최신 취약점 자료와 공개 라이브러리를 받으며, 이때 공개 저장소에 전달되는 것은 이미 공개된 라이브러리의 이름과 버전뿐입니다. 사내 라이브러리 이름은 공개 저장소에 보내지 않습니다.
- **인터넷 접속을 막을 수 있습니다.** WAR 파일이나 폴더를 진단할 때 `--offline`을 붙이면 인터넷에 접속하지 않습니다. 이때 취약점까지 확인하려면 아래 「폐쇄망에서 쓰기」의 자료 파일이 필요합니다.

## 폐쇄망에서 쓰기

1. 인터넷이 되는 PC에서 `lastj pack`을 실행합니다. 최신 취약점 자료가 `lastj-pack-날짜.lastjpack` 파일로 만들어집니다.
2. 실행 파일과 이 파일을 폐쇄망의 같은 폴더에 넣습니다.
3. `lastj scan app.war --offline`을 실행합니다.

이 파일이 없으면 라이브러리 목록은 나오지만 취약점은 확인할 수 없습니다. 새로 알려진 취약점까지 확인하려면 파일을 다시 만들어 반입하십시오.

실행 파일은 폐쇄망 컴퓨터의 운영체제에 맞는 것을 반입하십시오. 자료 파일은 모든 운영체제에서 같습니다.

소스를 진단하는데 라이브러리 파일이 소스에 없으면 `--maven-repo`로 사내 저장소 주소를 지정하십시오.

## 보고서 내용

| 항목 | 내용 |
|---|---|
| 취약점이 있는 라이브러리 | 라이브러리별 취약점과 등급, 실제 공격에 쓰인 취약점, 올릴 버전 |
| 지원 종료 | 지원이 끝났거나 곧 끝나는 제품과 종료일 |
| 먼저 할 일 | 급한 순서로 정리한 작업과 올릴 버전 |
| 올리는 방법 | 작업 순서, 고칠 파일과 줄, 붙여 넣을 내용, 내려받을 파일, 필요한 Java와 Spring 버전, 확인 방법. 폐쇄망에 파일을 반입하는 방법 포함 |
| 이관할 때 살펴볼 코드 | Java 21까지 없어진 기능, javax → jakarta, 전자정부 패키지 이름 등 버전을 올릴 때 문제가 되는 코드와 설정 |
| 올린 뒤 오류가 날 때 | 오류 메시지별 원인과 해결 방법 |
| 확인하지 못한 것 | 읽지 못한 파일, 이름이나 버전을 알 수 없는 라이브러리 |
| 전체 라이브러리 | 라이브러리 버전, 사용 여부와 그 근거 |

보고서는 HTML 파일 하나입니다. 보고서 위쪽의 버튼으로 PDF(인쇄), JSON, Markdown으로 저장할 수 있습니다. JSON은 다른 프로그램에서 읽기 위한 형식이며, 형식 이름은 `lastj-report/1`입니다.

## 라이브러리를 찾는 방법

배포본(WAR, EAR, 실행형 jar)이 있으면 그 안의 jar를 기준으로 합니다. 없으면 빌드 파일을 읽어 간접으로 쓰는 라이브러리까지 계산합니다. 빌드 도구나 대상의 스크립트는 실행하지 않습니다.

### 읽는 파일

| 구분 | 대상 |
|---|---|
| 배포본 | WAR, EAR, EJB jar, RAR, SAR, HAR, PAR, AAR과 그 안에 포함된 파일. Spring Boot jar, jar 안의 jar, `lib` 폴더의 zip, 여러 라이브러리를 합친 jar |
| 빌드 도구 | Maven, Gradle(Groovy, Kotlin, 버전 카탈로그, 잠금 파일, `apply from`, `buildSrc`), Ant, Maven Ant Tasks, Ivy, Maven 1, sbt, Mill, Bazel, Buck, Leiningen, deps.edn, Buildr, Grails 2, Play 1 |
| 소스 안의 선언 | Groovy `@Grab`, Kotlin 스크립트 `@file:DependsOn`, JBang `//DEPS` |
| 개발 도구 설정 | Eclipse, IntelliJ, NetBeans (빌드 파일이 없을 때만) |
| 실행·배포 설정 | `MANIFEST.MF`, 셸과 배치 파일, Dockerfile, JNLP, Karaf, WebLogic, JEUS, JBoss |

### 찾는 순서

라이브러리 정보는 다음 순서로 찾습니다.

1. 프로그램에 내장된 자료
2. 이 컴퓨터의 Maven, Gradle 저장 폴더
3. `--maven-repo`로 지정한 저장소
4. 공개 저장소의 사본 (인터넷에 연결된 경우)

대상에 jar 파일이 없으면 이 컴퓨터, 지정한 저장소, 공개 저장소(Maven 공개 저장소와 그 사본, 전자정부 저장소)의 순서로 내려받아 사용 여부를 확인합니다. 공개 저장소에서 받은 파일은 사용자 캐시 폴더의 `lastj/jars`에 저장해 다시 사용하며, 읽기만 하고 실행하지 않습니다.

### 사내 저장소 지정

사내 라이브러리는 내장된 자료에 없습니다. 사내 라이브러리가 간접으로 쓰는 것까지 확인하려면 저장소를 지정해야 합니다. 폐쇄망에서도 사내 저장소 주소를 지정합니다.

```
lastj scan 대상 --maven-repo https://nexus.example.com/repository/maven-public/ --maven-user 계정
```

암호는 실행할 때 입력하거나 환경 변수 `LASTJ_MAVEN_PASSWORD`로 지정합니다. 저장소를 여러 개 지정하면 계정 정보는 첫 번째 주소의 서버에만 보냅니다.

빌드 도구가 출력한 라이브러리 목록을 함께 진단할 수도 있습니다.

```
mvn dependency:tree > deps.txt
lastj scan 대상 --deps deps.txt
```

Gradle에서는 `gradle dependencies > deps.txt`로 만듭니다.

### 저장소에 전달하는 정보

- 공개 저장소에는 Maven Central에 이미 공개된 라이브러리와, 공개된 pom에 적힌 라이브러리의 이름과 버전만 보냅니다. 공개 여부는 내장된 목록으로 판단합니다.
- 사내 라이브러리의 이름은 `--maven-repo`로 지정한 저장소에만 보냅니다.
- 대상의 빌드 파일에 적힌 저장소에는 접속하지 않고 주소만 보고서에 표시합니다. 다만 Confluent, Spring, JBoss처럼 제조사가 공개한 저장소는 다른 곳에 없는 라이브러리를 찾을 때 접속합니다. 이때도 그 제조사의 라이브러리와 이미 공개된 이름만 보냅니다.
- `--offline`을 붙이면 공개 저장소에 접속하지 않습니다. 진단 대상으로 지정한 Git, SVN 저장소에는 접속합니다.

## 자동 수정

Git이나 SVN 저장소를 진단할 때 `--fix`를 붙이면, 저장소를 새 폴더에 내려받아 라이브러리를 새 버전으로 올리고, 그에 따라 바뀌는 코드와 설정을 자동으로 고칩니다. 원래 저장소에는 반영하지 않습니다. 나머지 작업은 수정된 폴더를 IDE로 열어 이어서 합니다. WAR 파일이나 폴더를 진단할 때는 쓸 수 없습니다.

```
lastj scan https://git.example.com/team/app.git --fix
lastj scan https://git.example.com/team/app.git --fix --fix-release 4.3.2
lastj scan https://git.example.com/team/app.git --fix --fix-release 5.1 --fix-also charset=MS949,locale
```

### 수정 범위

| 구분 | 내용 |
|---|---|
| 자동으로 수정 | javax → jakarta, `egovframework.rte` → `org.egovframe.rte`, 위치가 바뀐 클래스, 빌드 파일의 라이브러리 버전과 좌표, JDK에서 빠진 기능의 라이브러리 추가, 없어진 JVM 옵션, JSP와 web.xml의 옛 표기, 폴더에 넣어 둔 jar 교체 |
| 선택하면 수정 | 동작이 달라질 수 있는 항목과 주 버전이 바뀌는 라이브러리. `--fix-also`로 지정합니다 |
| 수정하지 않음 | 새로 작성해야 하는 코드, 업무를 알아야 판단할 수 있는 항목. 다시 진단한 보고서(`…-fixed.html`)에 표시합니다 |

라이브러리는 사용법이 바뀌지 않는 버전까지만 올립니다. 주 버전(버전의 첫 숫자)이 바뀌는 라이브러리는 코드를 고쳐야 할 수 있으므로 `--fix-also major`를 붙였을 때만 올립니다.

### 선택 항목 (`--fix-also`)

여러 항목은 쉼표로 이어 적습니다.

| 이름 | 수정 내용 |
|---|---|
| `charset=MS949` | 실행 옵션에 현재 서버의 문자셋을 지정합니다. 지정하지 않으면 Java 18부터 UTF-8이 기본값이 되어 한글이 깨질 수 있습니다 |
| `locale` | 날짜와 통화를 이전 형식으로 표시하는 실행 옵션을 추가합니다. Java 22까지만 쓸 수 있습니다 |
| `do` | 주소 매핑에 `.do`를 붙입니다. 붙이지 않으면 Spring 5.3부터 404 오류가 날 수 있습니다 |
| `controller` | `@RequestMapping`만 있는 클래스에 `@Controller`를 붙입니다. 붙이지 않으면 Spring 6부터 404 오류가 납니다 |
| `initbinder` | `initBinder` 메서드에서 새 Spring이 지원하지 않는 `WebRequest` 인자를 뺍니다 |
| `libext` | Java 9부터 없어진 `java.ext.dirs`, `java.endorsed.dirs` 옵션을 지웁니다. 해당 폴더의 jar는 직접 옮겨야 합니다 |
| `major` | 주 버전이 바뀌는 라이브러리까지 올립니다 |

### 전자정부 표준프레임워크 버전

`--fix`만 붙이면 전자정부의 주 버전은 바꾸지 않습니다. 주 버전을 바꾸려면 `--fix-release`로 옮길 버전을 지정합니다.

| 현재 버전 | `--fix`만 붙일 때 | 버전을 지정할 때 |
|---|---|---|
| 3.x | 전자정부는 그대로 두고, 사용법이 바뀌지 않는 라이브러리만 올립니다 | `--fix-release 4.3.2` 또는 `--fix-release 5.1`(베타) |
| 4.3.2 이전의 4.x | 전자정부를 4.3.2로 올립니다 | `--fix-release 5.1`(베타) |

`--fix-also major`를 붙이면 3.x도 최신 정식 버전인 4.3.2로 올립니다.

### 수정 결과

수정한 폴더의 이름은 `<저장소 이름>-fixed`이며 `--fix-dir`로 바꿀 수 있습니다. 수정이 끝나면 그 폴더를 다시 진단해 수정 전후를 비교한 보고서를 만듭니다. 빌드는 실행하지 않습니다.

같은 이름의 폴더가 이미 있으면 지우고 다시 만들지 묻습니다. `yes`를 입력하면 그 폴더에서 작업한 내용이 모두 지워집니다. CI처럼 입력할 수 없는 환경에서는 실행을 멈춥니다.

인터넷에 연결되지 않아 새 라이브러리를 구할 수 없으면 아무것도 수정하지 않고, 필요한 파일 목록을 보고서에 표시합니다. 그 파일들을 한 폴더에 모아 반입한 뒤 `--fix-lib 폴더`를 붙여 다시 실행하십시오.

## 라이브러리 사용 여부

업무 코드에서 시작해 참조하는 클래스를 따라가며, 라이브러리마다 사용 여부를 판단합니다. 대상의 코드는 실행하지 않습니다.

| 사용 여부 | 뜻 |
|---|---|
| 직접 사용 | 업무 코드나 설정에서 직접 사용합니다 |
| 간접 사용 | 사용 중인 다른 라이브러리가 사용하거나, Java·WAS·프레임워크가 jar 안의 등록 정보(`META-INF/services` 등)를 읽어 불러옵니다 |
| 사용 안 함 | 사용하는 곳을 찾지 못했습니다. 제거할 수 있는지 검토합니다 |
| 확인 못 함 | jar 파일을 구하지 못했거나 업무 파일을 읽지 못해 판단하지 못했습니다. 보고서에서 라이브러리 이름을 누르면 이유가 나옵니다 |

- class 파일이 있으면 class 파일을, 없으면 Java 소스를 분석합니다. JSP는 Tomcat의 변환 규칙에 따라 Java 코드로 바꾸어 분석합니다.
- EAR의 EJB jar와 RAR, SAR 안의 클래스는 업무 코드로 봅니다. `WEB-INF/lib`의 jar는 해당 WAR에서만 사용하는 것으로 봅니다.
- 「사용 안 함」으로 판단한 라이브러리의 취약점도 전체 건수에 포함합니다. 이 라이브러리는 올리는 대신 제거하도록 안내합니다.
- 실행 중에 클래스 이름을 만들어 호출하는 코드는 찾지 못합니다. 라이브러리를 제거한 뒤에는 반드시 업무 시험을 하십시오.
- 업무 코드를 jar로 만들어 `WEB-INF/lib`에 넣은 시스템은 판단이 정확하지 않을 수 있습니다. ([제한 사항](#제한-사항))

## 진단 팩

진단 팩은 취약점, 실제 공격에 쓰인 취약점 목록, 지원 종료일을 담은 파일입니다. 인터넷에 연결되어 있으면 최신 자료를 내려받아 쓰고, 연결되어 있지 않으면 진단 팩을 씁니다. 자료를 내려받을 때 진단 대상의 정보는 보내지 않습니다.

| 명령 | 하는 일 |
|---|---|
| `lastj pack` | `lastj-pack-날짜.lastjpack` 파일을 만듭니다. 인터넷이 필요합니다 |
| `lastj pack info 파일` | 진단 팩의 기준일과 건수를 표시합니다 |
| `lastj scan app.war --pack 파일` | 진단 팩을 직접 지정합니다. 실행 파일과 같은 폴더에 있으면 지정하지 않아도 됩니다 |

| 자료 | 출처 |
|---|---|
| 취약점 | [OSV](https://osv.dev) (Maven) |
| 실제 공격에 쓰인 취약점 | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| 지원 종료일 | [endoflife.date](https://endoflife.date) |
| 전자정부 표준프레임워크의 지원 기간, 보안 패치 버전, 전환 방법 | 스프링웨어가 정리 |

## 제한 사항

### 점검하지 않는 것

- **WebLogic, JEUS, Tomcat 같은 서버 제품과 운영체제의 패치 여부.** Tomcat 설치 폴더를 지정하면 취약점이 일부 나오지만 빠지는 것이 많습니다. 서버 점검에는 쓰지 마십시오
- **직접 만든 코드의 보안 약점.** 보안약점 진단 도구로 따로 점검해야 합니다
- **취약한 메서드를 실제로 호출하는지 여부.** 취약점이 있는 라이브러리를 사용하는지까지만 확인합니다
- **버전을 올린 뒤의 동작.** 필요한 Java와 Spring 버전, 함께 올릴 라이브러리는 표시하지만, 동작이 달라지는지는 빌드와 업무 시험으로 확인해야 합니다

### 일부만 확인하는 것

- **빌드를 실행해야 정해지는 내용**(조건문 안의 선언, 직접 만든 외부 플러그인 등). 「확인하지 못한 것」에 표시합니다. 빌드 도구의 출력을 `--deps`로 지정하면 보완됩니다
- **드물게 쓰는 빌드 파일**(`pom.groovy`, `pom.yml`, `build.kt`, `build.boot` 등). 내용은 읽지 않고 「확인하지 못한 것」에 표시합니다
- **WebLogic, JEUS, JBoss의 공유 라이브러리.** 설정 파일에 이름만 적혀 있으면 서버에 있는 jar의 버전은 알 수 없습니다
- **`WEB-INF/lib`에 jar로 넣은 업무 코드.** 업무 코드가 아니라 라이브러리로 처리합니다. Java 버전과 `javax` 집계에서 빠지고, 그 jar에서만 쓰는 라이브러리가 「사용 안 함」으로 나올 수 있습니다. 이런 시스템에서는 「사용 안 함」만 보고 라이브러리를 제거하지 마십시오

### 지원하지 않는 저장소

다음 저장소는 소스를 내려받은 폴더를 지정해 진단하십시오.

- `svn+ssh://` 주소
- `http(s)` SVN의 이전 리비전. 최신 리비전만 진단합니다. `svn://` 주소는 `--ref 번호`로 이전 리비전을 지정할 수 있습니다
- CVS 저장소
