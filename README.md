<div align="center">

<img src="assets/icon.svg" width="72" height="72" alt="LastJ">

# 우리 Java 시스템, 지금 안전합니까?

**LastJ는 오래된 Java 시스템의 위험과 이관 방법을 보고서로 만들어 주는 CLI 도구입니다.**<br>
터미널에서 명령 한 줄이면 됩니다. 자기 시스템에 쓰면 프로그램은 무료입니다.

`lastj scan app.war`

**[무료로 진단하기](#무료로-진단해-보십시오)**

</div>

![LastJ 진단 보고서](assets/report.jpg)

<div align="center"><sub>취약한 라이브러리를 일부러 넣은 시험용 시스템의 보고서입니다.</sub></div>

## 잘 돌아가는 시스템이 가장 위험할 수 있습니다

**2017년에 나온 패치가 2025년까지 빠져 있었습니다. 297만 명의 정보가 유출됐습니다.**<br>
한 카드사의 결제 서버에서 일어난 일입니다. 이 회사는 일부 업무정지 1.5개월과 과징금 50억 원을 받았습니다. ([전자신문](https://www.etnews.com/20261019000149))

**전자정부 표준프레임워크 3.x는 2026년 12월 31일로 지원이 끝납니다.**<br>
3.10도 포함됩니다. 그 뒤로는 보안 패치가 나오지 않습니다. ([표준프레임워크센터 공지](https://egovframe.go.kr/home/ntt/nttRead.do?menuNo=74&bbsId=6&nttId=1971))

**Spring 5.3의 무료 지원은 2024년 8월에 이미 끝났습니다.** ([Spring 공지](https://spring.io/blog/2024/03/01/support-timeline-announcement-for-spring-framework-6-0-x-and-5-3-x))<br>
Spring 4와 Log4j 1은 그보다 먼저 끝났습니다.

## 이 질문에 답하기 어렵다면

- "우리 시스템에도 그 취약점이 있습니까?"
- "수백 건이 나왔는데, 무엇부터 고쳐야 합니까?"
- "버전을 올리면 어디가 깨집니까?"
- "만든 사람도 소스도 없는데, 점검할 수 있습니까?"

**LastJ 보고서가 답합니다.**

| 보는 사람 | 보고서에서 알 수 있는 것 |
|---|---|
| **관리자** | 지금 조치가 필요한지, 그 이유는 무엇인지. 보고서 맨 위에 요약되어 있습니다 |
| **운영 담당자** | 무엇부터 해야 하는지. 급한 순서대로 정리되어 있습니다 |
| **개발자** | 어느 파일의 몇 번째 줄을 무엇으로 바꾸는지. 소스를 진단하면 나옵니다 |

## 실제 프로젝트로 해 봤습니다

인터넷에 공개된 전자정부 3.10 프로젝트의 소스를 진단했습니다. 10초가 걸리지 않았습니다.

| 라이브러리 | 알려진 취약점 | 실제 공격에 쓰인 취약점 | 쓰지 않는 라이브러리 |
|:-:|:-:|:-:|:-:|
| **69종** | **144건** | **1건** | **10종** |

여기서 끝나지 않고, 어디로 옮길지 고를 수 있게 비교해 줍니다.

| | 전자정부 4.3.2로 | 전자정부 5.1로 |
|---|---|---|
| 이런 경우에 | 고칠 것을 줄이고 싶을 때 | 오래 쓸 시스템일 때 |
| 지원 기간 | 2029년 6월까지 | 2032년 6월까지 |
| Java | 8 그대로 가능 | 17 이상 필요 |
| 지금 상태 | 정식판 | 베타 (2026년 12월 기준) |

3.10에서 5.1로 갈 때도, 표준프레임워크센터는 4.3.2를 먼저 거치도록 안내합니다.

## 진단부터 전환까지, 이렇게 진행됩니다

| 단계 | 우리 조직이 하는 일 | LastJ가 하는 일 |
|---|---|---|
| **1.&nbsp;진&#8288;단** | WAR 파일이나 소스를 준비합니다 | 위험한 곳과 지원이 끝난 제품을 찾아 보고서로 만듭니다 |
| **2.&nbsp;결&#8288;정** | 급한 취약점만 없앨지, 새 버전으로 옮길지 정합니다 | 옮길 버전별로 필요한 환경과 고칠 것을 비교합니다 |
| **3.&nbsp;수&#8288;정** | 소스를 고치고, 업무에 영향이 없는지 검토합니다 | 고칠 파일과 줄을 알려 줍니다. 소스가 Git이나 SVN에 있으면 단순한 것은 자동으로 고칩니다 |
| **4.&nbsp;시&#8288;험** | 로그인, 조회, 저장 같은 업무를 시험합니다 | 다시 진단해 고치기 전과 후를 비교합니다 |
| **5.&nbsp;전&#8288;환** | 운영에 반영하고, 정상으로 동작하는지 확인합니다 | 다시 진단할 때마다 새로 나온 취약점을 찾아 줍니다 |

**자기 시스템을 옮길 때 LastJ 프로그램은 모든 단계에서 무료입니다.** 전문 인력이 필요한 단계는 [유료 기술 지원](#유료-기술-지원)으로 맡기실 수 있습니다.

## 무료로 진단해 보십시오

LastJ는 터미널에서 명령으로 실행합니다. 실행 파일 하나로 동작하며, Java나 다른 프로그램을 설치하지 않아도 됩니다.

### 1. 내려받아 실행하기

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

### 2. 보고서 보기

진단이 끝나면 결과와 보고서 위치가 나옵니다.

```text
  라이브러리 11종, 취약점 134건
  완료  /home/app/lastj-report.html
```

`lastj-report.html`을 브라우저로 열어 「먼저 할 일」부터 보십시오.

### 3. 소스까지 진단하기

WAR 파일 대신 소스를 진단하면 고칠 파일과 줄까지 나옵니다.

| 진단할 것 | 명령 |
|---|---|
| 소스 폴더 | `lastj scan /home/app/library` |
| Git 저장소 | `lastj scan https://git.example.com/team/app.git --user 계정` |
| SVN 저장소 | `lastj scan https://svn.example.com/svn/app/trunk --user 계정` |

Linux와 Mac에서는 `lastj`를 `./lastj`로 적습니다. 실행 환경, 프록시 설정, 전체 명령은 [사용 설명서](docs/guide.md)에 있습니다.

## 회사 자료, 걱정하지 않아도 됩니다

- **소스와 보고서는 밖으로 나가지 않습니다.** 진단은 명령을 실행한 컴퓨터 안에서 하고, 보고서도 그 컴퓨터에만 생깁니다.
- **운영 시스템을 건드리지 않습니다.** 파일을 읽기만 하고, 시스템을 실행하거나 고치지 않습니다. WAR 파일을 다른 PC에 복사해 진단해도 됩니다.
- **폐쇄망에서도 됩니다.** 실행 파일과 취약점 자료 파일을 반입하면 인터넷 없이 진단합니다. [폐쇄망 안내](docs/guide.md#폐쇄망에서-쓰기)

## 자주 묻는 질문

**비용은 어떻게 됩니까?**<br>
LastJ 프로그램은 회사나 기관이 자기 시스템에 쓰면 무료입니다. 기간과 횟수 제한이 없습니다. 다른 회사의 일을 맡아 돈을 받고 쓰려면(SI, 외주, 컨설팅) 상업 라이선스가 필요합니다. 보고서 검토나 이관 작업처럼 사람이 하는 지원은 유료입니다. [사용 조건](LICENSE)

**이관은 어디까지 자동으로 됩니까?**<br>
고칠 곳을 찾는 일과 라이브러리 버전, 패키지 이름을 바꾸는 단순한 수정까지 자동으로 합니다. 업무에 맞춘 수정과 시험은 사람이 해야 합니다.

**점검 범위는 어디까지입니까?**<br>
시스템에 든 라이브러리의 취약점과 지원 종료, 버전을 올릴 때 고칠 코드와 설정을 점검합니다. WebLogic, JEUS, Tomcat 같은 서버 제품과 운영체제의 패치, 직접 만든 코드의 보안 약점은 따로 점검해야 합니다.

**어떤 시스템을 진단할 수 있습니까?**<br>
Spring, Spring Boot, Struts, 전자정부 표준프레임워크 등으로 만든 Java 시스템을 진단합니다.

## 유료 기술 지원

LastJ는 자바 전문가 조직을 갖춘 **스프링웨어**가 만들었습니다. 보고서 검토, 이관 계획, 실제 이관 작업을 유료로 수행하며, 범위와 비용은 협의해 정합니다.

문의: **[koj@springware.kr](mailto:koj@springware.kr?subject=LastJ%20%EB%AC%B8%EC%9D%98)**

어떤 시스템인지, 무엇이 고민인지, 언제까지 해야 하는지 적어 주십시오. 보고서를 함께 보내실 때는 회사의 반출 규정을 먼저 확인해 주십시오.

---

[사용 설명서](docs/guide.md) · [다른 도구와의 비교](docs/compare.md) · [결함 신고](https://github.com/springware-rnd/lastj/issues) · [사용 조건](LICENSE) · [오픈소스 고지](THIRD_PARTY_NOTICES.txt)

<sub>© 2026 스프링웨어. Java는 Oracle, Spring은 Broadcom의 상표입니다. LastJ는 이들 회사와 관계가 없습니다.</sub>
