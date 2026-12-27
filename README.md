<div align="center">

<h1><img src="assets/icon.svg" width="40" height="40" alt="" align="top">&nbsp;LastJ</h1>

<h3>오래된 Java 시스템,<br>무엇이 위험하고 무엇부터 고칠지 바로 확인하십시오.</h3>

WAR 파일 하나로 취약점과 지원이 끝난 제품을 찾아 급한 순서로 정리합니다.<br>소스 저장소를 지정하면 라이브러리를 올리는 데 필요한 기계적인 코드 수정까지 자동으로 처리합니다.

**취약점이 있는 많은 실제 프로젝트로 보고서를 철저히 검증했습니다.**

**자기 시스템 점검 무료** &nbsp;·&nbsp; **설치 없이 실행** &nbsp;·&nbsp; **폐쇄망 지원** &nbsp;·&nbsp; **소스를 외부로 보내지 않음**

[**내려받기**](#시작하기) &nbsp;·&nbsp; [사용 설명서](docs/guide.md) &nbsp;·&nbsp; [기술 지원 문의](mailto:koj@springware.kr?subject=LastJ%20%EB%AC%B8%EC%9D%98)

</div>

![LastJ 진단 보고서](assets/report.jpg)

<div align="center"><sub>시험용 시스템을 진단한 보고서의 첫 화면</sub></div>

## 지금 점검해야 하는 이유

**전자정부 표준프레임워크 3.x의 지원이 2026년 12월 31일에 끝납니다.** 지원이 끝난 제품은 새 취약점이 발견되어도 무료 보안 패치가 나오지 않습니다.

| 제품 | 지원 종료 |
|---|---|
| 전자정부 표준프레임워크 3.x (3.10 포함) | 2026년 12월 31일 ([표준프레임워크센터 공지](https://egovframe.go.kr/home/ntt/nttRead.do?menuNo=74&bbsId=6&nttId=1971)) |
| Spring Framework 5.3 | 2024년 8월 31일, 무료 지원 기준 ([Spring 공지](https://spring.io/blog/2024/03/01/support-timeline-announcement-for-spring-framework-6-0-x-and-5-3-x)) |
| Spring Framework 4.x, Log4j 1.x | 위 제품보다 먼저 종료 |

**패치하지 않은 라이브러리 하나가 대형 사고가 됩니다.** 2017년 미국 신용평가사 Equifax는 Apache Struts의 취약점에 패치를 적용하지 않아 약 1억 4,700만 명의 개인정보가 유출됐습니다([미국 연방거래위원회 발표](https://www.ftc.gov/news-events/news/press-releases/2019/07/equifax-pay-575-million-part-settlement-ftc-cfpb-states-related-2017-data-breach)). LastJ는 이 취약점이 있는 라이브러리를 「실제 공격에 쓰인 취약점」으로 표시하고 올릴 버전을 제시합니다.

## 문제 라이브러리와 올릴 버전을 한눈에

취약점이 있는 라이브러리마다 **지금 버전**과 **올릴 버전**을 나란히 제시합니다. 실제 공격에 쓰인 취약점이 있는 것부터 확인할 수 있습니다.

![라이브러리별 지금 버전과 올릴 버전](assets/report-libs.jpg)

<div align="center"><sub>취약한 라이브러리를 넣어 만든 시험용 WAR의 진단 보고서</sub></div>

- **올릴 버전:** 알려진 취약점이 없어지는 버전입니다. 올려도 남는 취약점이 있으면 그 수를 표시합니다.
- **바꿔야 하는 라이브러리:** Log4j 1.x처럼 버전을 올릴 수 없는 것은 대신 쓸 라이브러리를 제시합니다.
- **올리는 방법:** 「방법 보기」를 누르면 작업 순서, 필요한 Java와 Spring 버전, 확인 방법이 나옵니다.

## 보고서로 바로 답할 수 있습니다

| 질문 | 보고서의 답 |
|---|---|
| **우리 시스템은 위험한가?** | 취약점이 있는 라이브러리, 실제 공격에 쓰인 취약점, 지원이 끝난 제품 |
| **무엇부터 해야 하나?** | 급한 순서로 정리한 작업과 올릴 버전 |
| **얼마나 고쳐야 하나?** | 고칠 파일과 줄, 바꿀 내용, 필요한 Java와 Spring 버전 (소스를 진단할 때) |
| **올린 뒤 오류가 나면?** | 오류 메시지별 원인과 해결 방법 |

보고서는 PDF로 저장해 내부 보고와 일정 검토에 바로 쓸 수 있습니다.

## 철저히 검증한 보고서

**취약점과 지원 종료 문제를 안고 있는 실제 시스템으로 검증했습니다.** GitHub와 GitLab에 공개된 많은 Java 프로젝트가 대상이며, 전자정부 3.x, Struts, EJB처럼 오래전에 도입해 지금 문제가 되고 있는 기술로 만든 시스템이 들어 있습니다. 대부분 알려진 취약점이 있는 프로젝트입니다.

**보고서의 결과는 LastJ와 무관한 자료와 하나하나 대조해, 올바른지 확인했습니다.**

| 보고서 내용 | 확인한 방법 |
|---|---|
| **라이브러리와 버전** | 실제 배포본과 빌드 도구의 의존성 목록과 대조해, 빠지거나 잘못 들어간 것 없이 일치 |
| **취약점** | 공개 취약점 자료(OSV)와 건별로 대조해 일치 |
| **자동 수정** | 빌드할 수 있는 프로젝트는 고친 소스까지 실제로 빌드해 확인 |

검증 대상은 앞으로 계속 늘려 가겠습니다.

## 진단에서 수정까지

Git이나 SVN 저장소를 지정하면 라이브러리를 올리고, 그에 따라 바뀌는 패키지와 클래스 이름, JSP와 web.xml의 옛 표기, JVM 옵션을 자동으로 고칩니다. 원래 저장소는 그대로 두고 사본을 고친 뒤, 수정 전후를 비교한 보고서를 만듭니다. 판단이 필요한 곳은 파일과 줄, 고치는 방법을 안내합니다.

| 단계 | 담당자 | LastJ |
|---|---|---|
| **1.&nbsp;진&#8288;단** | WAR 파일이나 소스를 준비합니다 | 취약점과 지원이 끝난 제품을 찾습니다 |
| **2.&nbsp;결&#8288;정** | 급한 취약점만 없앨지, 새 버전으로 옮길지 정합니다 | 버전별 필요 환경과 수정 범위를 비교합니다 |
| **3.&nbsp;수&#8288;정** | 남은 곳을 고치고 검토합니다 | 라이브러리를 올리고 기계적인 코드 수정을 처리합니다 |
| **4.&nbsp;시&#8288;험** | 로그인, 조회, 저장 등 주요 업무를 시험합니다 | 다시 진단해 수정 전후를 비교합니다 |
| **5.&nbsp;전&#8288;환** | 운영에 반영합니다 | 다시 진단할 때마다 새로 알려진 취약점을 확인합니다 |

## 전자정부 시스템이라면

인터넷에 공개된 전자정부 3.10 프로젝트 하나를 진단한 결과입니다.

| 전체 라이브러리 | 알려진 취약점 | 실제 공격에 쓰인 취약점 | 사용하지 않는 라이브러리 |
|:-:|:-:|:-:|:-:|
| 69종 | 144건 | 1건 | 10종 |

어느 버전으로 옮길지도 보고서에서 비교해 정할 수 있습니다.

| | 전자정부 4.3.2 | 전자정부 5.1 |
|---|---|---|
| 적합한 경우 | 수정 범위를 줄여야 할 때 | 오래 운영할 시스템일 때 |
| 지원 기간 | 2029년 6월까지 | 2032년 6월까지 |
| 필요한 Java | 8~21 | 17~25 |
| 배포 상태 | 정식 버전 | 베타 (2026년 12월 기준) |

표준프레임워크센터는 3.10에서 5.1로 옮길 때도 4.3.2를 먼저 거치도록 안내합니다. Spring, Spring Boot, Struts로 만든 시스템도 같은 방법으로 진단합니다.

## 부담 없이 시작할 수 있습니다

- **설치할 것이 없습니다.** 실행 파일 하나이며, Java나 Maven이 없는 PC에서도 동작합니다.
- **소스가 없어도 됩니다.** 배포된 WAR·EAR 파일만으로 진단합니다. 운영 서버에 손대지 않고 PC에 복사해 확인합니다.
- **자료가 밖으로 나가지 않습니다.** 소스와 보고서를 외부로 보내지 않습니다. 라이브러리 정보는 Maven Central 같은 공개 서버에서 내려받으며, 사내에서 만든 라이브러리 이름은 보내지 않습니다.
- **폐쇄망에서도 씁니다.** 취약점 자료 파일을 반입하면 인터넷 없이 진단합니다([폐쇄망에서 쓰기](docs/guide.md#폐쇄망에서-쓰기)).

다른 도구와 무엇이 다른지는 [비교표](docs/compare.md)에 정리했습니다.

## 시작하기

**1. 내려받습니다.**

| 운영체제 | 파일 |
|---|---|
| Windows | [64비트](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_windows_amd64.zip) · [32비트](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_windows_386.zip) |
| Linux | [x86-64](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_linux_amd64.tar.gz) · [ARM64](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_linux_arm64.tar.gz) |
| Mac | [Apple 칩](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_darwin_arm64.tar.gz) · [Intel](https://github.com/springware-rnd/lastj/releases/latest/download/lastj_darwin_amd64.tar.gz) |

**2. 압축을 풀고 진단합니다.**

- **Windows:** `lastj.exe`를 더블클릭하고, 열린 창에 WAR 파일을 끌어다 놓습니다.
- **Linux, Mac:** 터미널에서 `./lastj scan app.war`를 실행합니다.

**3. 만들어진 `lastj-report.html`을 브라우저로 엽니다.**

실행할 때 보안 경고가 나오거나 소스 진단, 자동 수정이 필요하면 [사용 설명서](docs/guide.md#처음-실행하기)를 보십시오.

## 비용과 기술 지원

**회사나 기관이 자기 시스템에 쓰는 것은 무료입니다.** 기간과 횟수 제한이 없습니다. 다른 기관이나 회사의 시스템을 위탁받아 개발·유지보수하는 업체(SI, 외주, 컨설팅)는 상업 라이선스가 필요합니다([사용 조건](LICENSE)).

**이관까지 맡기실 수 있습니다.** LastJ를 만든 스프링웨어가 보고서 검토, 이관 계획 수립, 이관 작업을 유료로 지원합니다.

문의: [koj@springware.kr](mailto:koj@springware.kr?subject=LastJ%20%EB%AC%B8%EC%9D%98) (시스템 구성과 희망 일정을 적어 주십시오)

---

[사용 설명서](docs/guide.md) · [다른 도구와의 비교](docs/compare.md) · [오류 제보](https://github.com/springware-rnd/lastj/issues) · [사용 조건](LICENSE) · [오픈소스 고지](THIRD_PARTY_NOTICES.txt)

<sub>LastJ의 점검 대상은 시스템의 Java 라이브러리와 관련 코드·설정입니다. 서버 제품(WebLogic, JEUS, Tomcat 등)과 운영체제의 패치, 직접 작성한 코드의 보안 약점은 대상이 아닙니다([제한 사항](docs/guide.md#제한-사항)).</sub>

<sub>© 2026 스프링웨어. Java는 Oracle, Spring은 Broadcom의 상표입니다. LastJ는 이들 회사와 관계가 없습니다.</sub>
