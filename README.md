<div align="center">

<h1><img src="assets/icon.svg" width="40" height="40" alt="" align="top">&nbsp;LastJ</h1>

**오래된 Java 시스템의 취약점과 지원 종료를 진단하는 CLI 도구입니다.<br>라이브러리를 새 버전으로 올리고, 그에 따른 기계적인 코드 수정을 자동으로 처리합니다.<br>판단이 필요한 곳은 파일과 줄, 고치는 방법을 안내합니다.**

**취약점이 있는 많은 실제 프로젝트로 보고서를 철저히 검증했습니다.**

`lastj scan app.war`

[내려받기와 실행](#내려받기와-실행) &nbsp;·&nbsp; [사용 설명서](docs/guide.md)

</div>

![LastJ 진단 보고서](assets/report.jpg)

<div align="center"><sub>취약한 라이브러리를 넣어 만든 시험용 WAR 파일의 진단 결과입니다.</sub></div>

## 점검이 필요한 이유

지원이 끝난 제품에는 새 취약점이 발견되어도 무료 보안 패치가 나오지 않습니다. 오래된 Java 시스템에 많이 쓰인 제품의 지원 종료일은 다음과 같습니다.

| 제품 | 지원 종료 |
|---|---|
| 전자정부 표준프레임워크 3.x (3.10 포함) | 2026년 12월 31일 ([표준프레임워크센터 공지](https://egovframe.go.kr/home/ntt/nttRead.do?menuNo=74&bbsId=6&nttId=1971)) |
| Spring Framework 5.3 | 2024년 8월 31일, 무료 지원 기준 ([Spring 공지](https://spring.io/blog/2024/03/01/support-timeline-announcement-for-spring-framework-6-0-x-and-5-3-x)) |
| Spring Framework 4.x, Log4j 1.x | 위 제품보다 먼저 종료 |

배포된 보안 패치를 적용하지 않아 대형 사고가 난 사례가 있습니다. 2017년 미국 신용평가사 Equifax는 Java 라이브러리인 Apache Struts의 취약점 경보를 3월에 받고도 일부 시스템에 패치를 적용하지 않아, 약 1억 4,700만 명의 개인정보가 유출됐습니다. ([미국 연방거래위원회 발표](https://www.ftc.gov/news-events/news/press-releases/2019/07/equifax-pay-575-million-part-settlement-ftc-cfpb-states-related-2017-data-breach)) LastJ는 이 취약점(CVE-2017-5638)이 있는 라이브러리를 찾아 「실제 공격에 쓰인 취약점」으로 표시하고, 올릴 버전을 제시합니다.

## 문제 라이브러리와 올릴 버전을 한눈에

취약점이 있는 라이브러리마다 **지금 버전**과 **올릴 버전**을 나란히 제시합니다. 실제 공격에 쓰인 취약점이 있는 것부터 확인할 수 있습니다.

![라이브러리별 지금 버전과 올릴 버전](assets/report-libs.jpg)

<div align="center"><sub>취약한 라이브러리를 넣어 만든 시험용 WAR의 진단 보고서</sub></div>

- **올릴 버전:** 알려진 취약점이 없어지는 버전입니다. 올려도 남는 취약점이 있으면 그 수를 표시합니다.
- **바꿔야 하는 라이브러리:** Log4j 1.x처럼 버전을 올릴 수 없는 것은 대신 쓸 라이브러리를 제시합니다.
- **올리는 방법:** 「방법 보기」를 누르면 작업 순서, 필요한 Java와 Spring 버전, 확인 방법이 나옵니다.

## 보고서 내용

| 항목 | 내용 |
|---|---|
| **취약점** | 취약점이 있는 라이브러리와 버전, 그중 실제 공격에 쓰인 취약점 |
| **지원 종료** | 지원이 끝난 제품과 종료일 |
| **먼저 할 일** | 급한 순서로 정리한 작업과 올릴 버전 |
| **고칠 곳** | 고칠 파일과 줄, 바꿀 내용 (소스를 진단할 때) |
| **오류 해결** | 버전을 올린 뒤 생길 수 있는 오류의 원인과 해결 방법 |

소스가 없으면 배포된 WAR 파일로 진단합니다. 이때 고칠 파일과 줄은 나오지 않습니다. 보고서 첫머리에 전체 결과를 요약합니다.

## 철저히 검증한 보고서

**취약점과 지원 종료 문제를 안고 있는 실제 시스템으로 검증했습니다.** GitHub와 GitLab에 공개된 많은 Java 프로젝트가 대상이며, 전자정부 3.x, Struts, EJB처럼 오래전에 도입해 지금 문제가 되고 있는 기술로 만든 시스템이 들어 있습니다. 대부분 알려진 취약점이 있는 프로젝트입니다.

**보고서의 결과는 LastJ와 무관한 자료와 하나하나 대조해, 올바른지 확인했습니다.**

| 보고서 내용 | 확인한 방법 |
|---|---|
| **라이브러리와 버전** | 실제 배포본과 빌드 도구의 의존성 목록과 대조해, 빠지거나 잘못 들어간 것 없이 일치 |
| **취약점** | 공개 취약점 자료(OSV)와 건별로 대조해 일치 |
| **자동 수정** | 빌드할 수 있는 프로젝트는 고친 소스까지 실제로 빌드해 확인 |

검증 대상은 앞으로 계속 늘려 가겠습니다.

## 진단 예

인터넷에 공개된 전자정부 3.10 프로젝트의 소스를 진단한 결과입니다.

| 전체 라이브러리 | 알려진 취약점 | 실제 공격에 쓰인 취약점 | 사용하지 않는 라이브러리 |
|:-:|:-:|:-:|:-:|
| 69종 | 144건 | 1건 | 10종 |

옮길 수 있는 버전이 여럿이면 보고서에서 차이를 비교합니다. 다음은 그 일부입니다.

| | 전자정부 4.3.2 | 전자정부 5.1 |
|---|---|---|
| 적합한 경우 | 수정 범위를 줄여야 할 때 | 오래 운영할 시스템일 때 |
| 지원 기간 | 2029년 6월까지 | 2032년 6월까지 |
| 필요한 Java | 8~21 | 17~25 |
| 배포 상태 | 정식 버전 | 베타 (2026년 12월 기준) |

표준프레임워크센터는 3.10에서 5.1로 옮길 때도 4.3.2를 먼저 거치도록 안내합니다.

## 이관 절차

| 단계 | 담당자가 하는 일 | LastJ가 하는 일 |
|---|---|---|
| **1.&nbsp;진&#8288;단** | WAR 파일이나 소스를 준비합니다 | 취약점과 지원이 끝난 제품을 찾아 보고서를 만듭니다 |
| **2.&nbsp;결&#8288;정** | 급한 취약점만 없앨지, 새 버전으로 옮길지 정합니다 | 옮길 버전별로 필요한 환경과 수정 범위를 비교합니다 |
| **3.&nbsp;수&#8288;정** | 남은 곳을 고치고, 업무에 영향이 없는지 검토합니다 | Git이나 SVN 저장소의 소스는 라이브러리를 올리고 그에 따른 기계적인 코드 수정을 처리합니다. 판단이 필요한 곳은 고칠 파일과 줄을 안내합니다 |
| **4.&nbsp;시&#8288;험** | 로그인, 조회, 저장 등 주요 업무를 시험합니다 | 다시 진단해 수정 전후를 비교합니다 |
| **5.&nbsp;전&#8288;환** | 운영에 반영하고, 정상으로 동작하는지 확인합니다 | 운영 중에 다시 진단하면 새로 알려진 취약점을 확인합니다 |

## 내려받기와 실행

LastJ는 터미널에서 명령으로 실행합니다. 실행 파일 하나로 동작하며, Java나 다른 프로그램을 설치할 필요가 없습니다.

### 1. 실행

`app.war` 자리에 진단할 WAR 파일의 경로를 적습니다.

**Linux**

```sh
curl -LO https://github.com/springware-rnd/lastj/releases/latest/download/lastj_linux_amd64.tar.gz
tar xzf lastj_linux_amd64.tar.gz
./lastj scan app.war
```

**Mac** (M1 이후)

```sh
curl -LO https://github.com/springware-rnd/lastj/releases/latest/download/lastj_darwin_arm64.tar.gz
tar xzf lastj_darwin_arm64.tar.gz
./lastj scan app.war
```

**Windows**

[lastj_windows_amd64.zip](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_windows_amd64.zip)을 받아 `C:\lastj`에 압축을 풀고, 명령 프롬프트(CMD)를 열어 실행합니다.

```bat
cd /d C:\lastj
lastj scan D:\app.war
```

다른 파일: [Linux ARM64](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_linux_arm64.tar.gz) · [Mac Intel](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_darwin_amd64.tar.gz) · [Windows 32비트](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_windows_386.zip)

### 2. 보고서 확인

진단이 끝나면 결과와 보고서 위치가 나옵니다.

```text
  라이브러리 11종, 취약점 134건
  완료  /home/app/lastj-report.html
```

`lastj-report.html`을 브라우저로 엽니다. 급한 순서로 정리한 작업은 「먼저 할 일」에 있습니다.

### 3. 소스 진단

WAR 파일 대신 소스를 진단하면 고칠 파일과 줄까지 나옵니다.

| 대상 | 명령 |
|---|---|
| 소스 폴더 | `lastj scan /home/app/library` |
| Git 저장소 | `lastj scan https://git.example.com/team/app.git --user 계정` |
| SVN 저장소 | `lastj scan https://svn.example.com/svn/app/trunk --user 계정` |
| 전자정부 3.x를 4.3.2로 자동 수정 | `lastj scan https://git.example.com/team/app.git --user 계정 --fix --fix-release 4.3.2` |

자동 수정은 Git과 SVN 저장소에 쓸 수 있습니다. 원래 저장소는 그대로 두고, 새 폴더에 내려받은 사본을 고칩니다. 전자정부 3.x에서 `--fix`만 붙이면 전자정부 버전은 그대로 두고, 사용법이 바뀌지 않는 라이브러리만 올립니다. ([자동 수정](docs/guide.md#자동-수정))

Linux와 Mac에서는 `lastj`를 `./lastj`로 적습니다. 실행 환경, 프록시 설정, 전체 명령은 [사용 설명서](docs/guide.md)에 있습니다.

## 자료 보안

- **소스와 보고서를 외부로 보내지 않습니다.** 진단은 명령을 실행한 컴퓨터 안에서 하고, 보고서도 그 컴퓨터에만 저장합니다.
- **라이브러리 정보는 Maven Central 같은 공개 서버에서 내려받습니다.** 공개된 라이브러리만 요청하며, 사내에서 만든 라이브러리 이름은 보내지 않습니다.
- **진단 대상을 실행하거나 고치지 않습니다.** 파일을 읽기만 합니다. 운영 서버가 아닌 PC에 WAR 파일을 복사해 진단할 수 있습니다.
- **폐쇄망에서 쓸 수 있습니다.** 실행 파일과 취약점 자료 파일을 반입하면 인터넷 없이 진단합니다. ([폐쇄망에서 쓰기](docs/guide.md#폐쇄망에서-쓰기))

## 사용 조건과 범위

**비용**<br>
회사나 기관이 자기 시스템에 쓰는 것은 무료이며, 기간과 횟수 제한이 없습니다. 기관이나 회사의 시스템을 위탁받아 개발하거나 유지보수하는 업체는 상업 라이선스가 필요합니다. SI, 외주, 컨설팅도 같습니다. ([사용 조건](LICENSE))

**자동 수정 범위**<br>
라이브러리 버전, 바뀐 패키지와 클래스 이름, JSP와 web.xml의 옛 표기, JVM 옵션을 자동으로 고칩니다. 새로 작성해야 하는 코드, 업무 내용을 알아야 하는 수정, 시험은 담당자가 해야 합니다. ([자동 수정](docs/guide.md#자동-수정))

**점검 범위**<br>
시스템에 포함된 라이브러리의 취약점과 지원 종료, 버전을 올릴 때 고칠 코드와 설정을 점검합니다. WebLogic, JEUS, Tomcat 같은 서버 제품과 운영체제의 패치, 직접 만든 코드의 보안 약점은 따로 점검해야 합니다. ([제한 사항](docs/guide.md#제한-사항))

**진단할 수 있는 시스템**<br>
Spring, Spring Boot, Struts, 전자정부 표준프레임워크 등으로 만든 Java 시스템을 진단합니다.

## 유료 기술 지원

LastJ를 개발한 스프링웨어가 보고서 검토, 이관 계획 수립, 이관 작업을 유료로 지원합니다. 범위와 비용은 협의해 정합니다.

문의: [koj@springware.kr](mailto:koj@springware.kr?subject=LastJ%20%EB%AC%B8%EC%9D%98)

시스템 구성과 해결할 문제, 희망 일정을 적어 주십시오. 보고서를 첨부할 때는 회사의 반출 규정을 먼저 확인하십시오.

---

[사용 설명서](docs/guide.md) · [다른 도구와의 비교](docs/compare.md) · [결함 신고](https://github.com/springware-rnd/lastj/issues) · [사용 조건](LICENSE) · [오픈소스 고지](THIRD_PARTY_NOTICES.txt)

<sub>© 2026 스프링웨어. Java는 Oracle, Spring은 Broadcom의 상표입니다. LastJ는 이들 회사와 관계가 없습니다.</sub>
