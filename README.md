<div align="center">

<img src="assets/icon.svg" width="72" height="72" alt="">

# LastJ

**오래된 Java 시스템의 취약점과 지원 종료를 진단하고,<br>새 버전으로 옮기는 방법을 보고서로 정리하는 CLI 도구입니다.**

`lastj scan app.war`

[내려받기와 실행](#내려받기와-실행) &nbsp;·&nbsp; [사용 설명서](docs/guide.md)

</div>

![LastJ 진단 보고서](assets/report.jpg)

<div align="center"><sub>취약한 라이브러리를 넣어 만든 시험용 WAR 파일의 진단 결과입니다.</sub></div>

## 점검이 필요한 이유

**적용하지 않은 보안 패치는 사고로 이어질 수 있습니다.**<br>
2025년 한 카드사에서 약 297만 명의 신용정보가 유출됐습니다. 2017년에 배포된 보안 패치가 온라인 결제 서버에 적용되지 않은 상태였습니다. 이 회사는 일부 업무정지 1.5개월과 과징금 50억 원의 처분을 받았습니다. ([전자신문](https://www.etnews.com/20261019000149))

**전자정부 표준프레임워크 3.x의 지원 종료일은 2026년 12월 31일입니다.**<br>
3.10도 포함되며, 이후에는 보안 패치가 제공되지 않습니다. ([표준프레임워크센터 공지](https://egovframe.go.kr/home/ntt/nttRead.do?menuNo=74&bbsId=6&nttId=1971))

**Spring Framework 5.3의 무료 지원은 2024년 8월에 끝났습니다.** ([Spring 공지](https://spring.io/blog/2024/03/01/support-timeline-announcement-for-spring-framework-6-0-x-and-5-3-x))<br>
Spring Framework 4와 Log4j 1의 지원은 그보다 먼저 끝났습니다.

## 보고서에서 확인할 수 있는 것

| 항목 | 내용 |
|---|---|
| **취약점** | 취약점이 있는 라이브러리와 버전, 그중 실제 공격에 쓰인 취약점 |
| **지원 종료** | 지원이 끝난 제품과 종료일 |
| **먼저 할 일** | 급한 순서로 정리한 작업과 올릴 버전 |
| **고칠 곳** | 고칠 파일과 줄, 바꿀 내용 (소스를 진단할 때) |
| **오류 해결** | 버전을 올린 뒤 생길 수 있는 오류의 원인과 해결 방법 |

소스가 없어도 배포된 WAR 파일만으로 진단할 수 있습니다. 보고서 맨 위에 전체 상황이 요약되어 있어 보고 자료로도 쓸 수 있습니다.

## 진단 예

인터넷에 공개된 전자정부 3.10 프로젝트의 소스를 진단한 결과입니다. 진단에는 10초가 걸리지 않았습니다.

| 전체 라이브러리 | 알려진 취약점 | 실제 공격에 쓰인 취약점 | 사용하지 않는 라이브러리 |
|:-:|:-:|:-:|:-:|
| 69종 | 144건 | 1건 | 10종 |

옮길 수 있는 버전이 여럿이면 차이를 비교합니다. 아래는 보고서 내용의 일부입니다.

| | 전자정부 4.3.2 | 전자정부 5.1 |
|---|---|---|
| 알맞은 경우 | 수정 범위를 줄여야 할 때 | 오래 운영할 시스템일 때 |
| 지원 기간 | 2029년 6월까지 | 2032년 6월까지 |
| 필요한 Java | 8~21 | 17~25 |
| 배포 상태 | 정식 버전 | 베타 (2026년 12월 기준) |

표준프레임워크센터는 3.10에서 5.1로 옮길 때도 4.3.2를 먼저 거치도록 안내합니다.

## 이관 절차

| 단계 | 담당자가 하는 일 | LastJ가 하는 일 |
|---|---|---|
| **1.&nbsp;진&#8288;단** | WAR 파일이나 소스를 준비합니다 | 취약점과 지원이 끝난 제품을 찾아 보고서를 만듭니다 |
| **2.&nbsp;결&#8288;정** | 급한 취약점만 없앨지, 새 버전으로 옮길지 정합니다 | 옮길 버전별로 필요한 환경과 수정 범위를 비교합니다 |
| **3.&nbsp;수&#8288;정** | 소스를 고치고, 업무에 영향이 없는지 검토합니다 | 고칠 파일과 줄을 찾습니다. Git이나 SVN 저장소의 소스는 단순한 수정을 자동으로 합니다 |
| **4.&nbsp;시&#8288;험** | 로그인, 조회, 저장 등 주요 업무를 시험합니다 | 다시 진단해 수정 전후를 비교합니다 |
| **5.&nbsp;전&#8288;환** | 운영에 반영하고, 정상으로 동작하는지 확인합니다 | 이후 다시 진단하면 새로 알려진 취약점을 확인합니다 |

전문 인력이 필요한 단계는 [유료 기술 지원](#유료-기술-지원)을 이용할 수 있습니다.

## 내려받기와 실행

LastJ는 터미널에서 명령으로 실행합니다. 실행 파일 하나로 동작하며, Java나 다른 프로그램을 설치하지 않아도 됩니다. 자기 시스템에 쓰면 무료입니다. ([사용 조건](LICENSE))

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

`lastj-report.html`을 브라우저로 엽니다. 「먼저 할 일」부터 보면 됩니다.

### 3. 소스 진단

WAR 파일 대신 소스를 진단하면 고칠 파일과 줄까지 나옵니다.

| 대상 | 명령 |
|---|---|
| 소스 폴더 | `lastj scan /home/app/library` |
| Git 저장소 | `lastj scan https://git.example.com/team/app.git --user 계정` |
| SVN 저장소 | `lastj scan https://svn.example.com/svn/app/trunk --user 계정` |

Linux와 Mac에서는 `lastj`를 `./lastj`로 적습니다. 실행 환경, 프록시 설정, 전체 명령은 [사용 설명서](docs/guide.md)에 있습니다.

## 자료 보안

- **소스와 보고서를 외부로 보내지 않습니다.** 진단은 명령을 실행한 컴퓨터 안에서 하고, 보고서도 그 컴퓨터에만 저장합니다.
- **공개 저장소에는 이미 공개된 라이브러리의 이름과 버전만 전달합니다.** 사내 라이브러리의 이름은 보내지 않습니다.
- **진단 대상을 실행하거나 고치지 않습니다.** 파일을 읽기만 합니다. 운영 서버가 아닌 PC에 WAR 파일을 복사해 진단할 수 있습니다.
- **폐쇄망에서 쓸 수 있습니다.** 실행 파일과 취약점 자료 파일을 반입하면 인터넷 없이 진단합니다. ([폐쇄망에서 쓰기](docs/guide.md#폐쇄망에서-쓰기))

## 자주 묻는 질문

**비용은 어떻게 됩니까?**<br>
회사나 기관이 자기 시스템에 쓰면 LastJ 프로그램은 무료이며, 기간과 횟수 제한이 없습니다. 대가를 받고 다른 회사의 일을 하면서 쓰려면(SI, 외주, 컨설팅) 상업 라이선스가 필요합니다. 보고서 검토나 이관 작업처럼 인력이 하는 지원은 유료입니다. ([사용 조건](LICENSE))

**이관은 어디까지 자동으로 됩니까?**<br>
고칠 곳을 찾는 일과 라이브러리 버전, 패키지 이름을 바꾸는 단순한 수정까지 자동으로 합니다. 업무에 맞춘 수정과 시험은 사람이 해야 합니다.

**점검 범위는 어디까지입니까?**<br>
시스템에 포함된 라이브러리의 취약점과 지원 종료, 버전을 올릴 때 고칠 코드와 설정을 점검합니다. WebLogic, JEUS, Tomcat 같은 서버 제품과 운영체제의 패치, 직접 만든 코드의 보안 약점은 따로 점검해야 합니다.

**어떤 시스템을 진단할 수 있습니까?**<br>
Spring, Spring Boot, Struts, 전자정부 표준프레임워크 등으로 만든 Java 시스템을 진단합니다.

## 유료 기술 지원

LastJ는 자바 전문가 조직을 갖춘 **스프링웨어**가 개발했습니다. 보고서 검토, 이관 계획, 이관 작업을 유료로 지원하며, 범위와 비용은 협의해 정합니다.

문의: [koj@springware.kr](mailto:koj@springware.kr?subject=LastJ%20%EB%AC%B8%EC%9D%98)

시스템 구성, 해결할 문제, 희망 일정을 함께 적어 주십시오. 보고서를 첨부할 때는 회사의 반출 규정을 먼저 확인하십시오.

---

[사용 설명서](docs/guide.md) · [다른 도구와의 비교](docs/compare.md) · [결함 신고](https://github.com/springware-rnd/lastj/issues) · [사용 조건](LICENSE) · [오픈소스 고지](THIRD_PARTY_NOTICES.txt)

<sub>© 2026 스프링웨어. Java는 Oracle, Spring은 Broadcom의 상표입니다. LastJ는 이들 회사와 관계가 없습니다.</sub>
