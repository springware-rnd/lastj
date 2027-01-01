# 다른 도구와의 비교

[처음 화면으로](../README.md)

2026년 12월 25일에 각 제품의 공개 자료를 기준으로 작성했고, 2027년 1월 1일에 도구를 더했습니다. Trivy, Grype, OSV-Scanner의 WAR·EAR 진단과 인터넷 없이 실행하는 것(취약점 자료를 받은 뒤)은 직접 실행해 확인했습니다. 이후 바뀌었을 수 있으므로 도입 전에 다시 확인하십시오.

O: 지원 &nbsp; △: 일부 지원하거나 조건이 있음 &nbsp; X: 지원하지 않거나 공개 자료에서 확인하지 못함

## 취약점 점검 도구

| 기능 | **LastJ** | Trivy | Grype | OSV-Scanner | OWASP Dependency-Check | Snyk | GitHub Dependabot | IntelliJ Package Checker |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **전자정부 표준프레임워크 전환** | O | X | X | X | X | X | X | X |
| **지원 종료 라이브러리** | O | X | X | X | X | X | X | X |
| **라이브러리 사용 여부 확인** | O | X | X | X | X | △ | X | △ |
| **올릴 버전과 고칠 파일 안내** | O | △ | △ | △ | X | △ | △ | △ |
| **소스 자동 수정** | O | X | X | △ | X | △ | △ | △ |
| Java·빌드 도구 없이 실행 | O | O | O | O | X | X | △ | X |
| 인터넷 없이 사용 | O | O | O | O | △ | X | X | X |
| 소스 없이 WAR·EAR 진단 | O | O | O | △ | O | △ | X | X |
| 취약점 자료: OSV | O | X | X | O | X | X | X | X |
| 취약점 자료: GitHub Advisory | O | O | O | O | X | X | O | X |
| 취약점 자료: NVD | X | △ | △ | X | O | △ | X | △ |
| 실제 악용 표시 (CISA KEV) | O | X | O | X | O | O | X | X |
| 그 밖의 자료 | - | - | - | - | OSS Index | 자체 DB | - | Mend.io |
| 비용 | 조건부 무료 | 무료 | 무료 | 무료 | 무료 | 무료 한도와 유료 | GitHub에서 무료 | IDE에 포함 |

- **사용 여부 △:** 소스가 있을 때 취약한 코드를 호출하는지 확인합니다.
- **올릴 버전 △:** 취약점이 고쳐진 버전을 알려 줍니다.
- **자동 수정 △:** 라이브러리 버전만 바꿉니다.
- **OSV-Scanner:** WAR·EAR는 `--x-plugins=java/archive` 옵션이 필요합니다.
- **Snyk:** 일반 WAR는 압축을 풀어 jar를 점검하며 Maven이 필요합니다.
- **Dependabot:** GitHub 저장소에서 동작합니다.
- **LastJ 비용:** 자기 시스템 점검과 비영리 사용은 무료, 대가를 받는 업무에 쓰면 유료입니다.
- **GitHub Advisory:** LastJ와 OSV-Scanner는 OSV를 통해 받습니다.
- **NVD △:** Trivy는 심각도에만 쓰고, Grype는 Java 라이브러리를 NVD에서 찾는 기능이 기본으로 꺼져 있습니다. Snyk와 Mend.io는 자체 자료에 반영합니다.

## 업그레이드·변환 도구

| 기능 | **LastJ** | OpenRewrite | Red Hat MTA | GitHub Copilot modernization | Apache Tomcat Migration Tool | Renovate |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **전자정부 표준프레임워크 전환** | O | X | X | X | X | X |
| **Java·빌드 도구 없이 실행** | O | X | △ (컨테이너 필요) | X | X (Java 필요) | △ (서비스 또는 Node·Docker) |
| **라이브러리 사용 여부 확인** | O | △ (소스 필요) | X | X | X | X |
| **지원 종료** | O | X | X | O | X | △ (오래 갱신 없는 것) |
| **소스 없이 WAR·EAR 진단** | O | X | O | X | X (변환만) | X |
| **인터넷 없이 사용** | O | △ (내부 저장소 구성) | △ (결과가 줄 수 있음) | X | O | △ (저장소 접근 필요) |
| 취약점 자료 | OSV | GitHub Advisory | X | GitHub Advisory | X | GitHub, OSV |
| 올릴 버전과 고칠 파일 안내 | O | △ | △ | O | X | △ |
| 소스 자동 수정 | O | O | △ (AI 기능) | O | △ (javax→jakarta) | △ (버전만) |
| 주요 기능 | 취약점·지원 종료 진단, 업그레이드 안내 | 레시피로 코드 변환 | 이관 분석 | AI로 업그레이드와 수정 | Jakarta 변환 | 버전 갱신 요청 생성 |
| 비용·라이선스 | 조건부 무료 | 핵심은 Apache 2.0, 일부는 별도 라이선스·유료 | Red Hat 제품 | Copilot 요금제 | 무료 (Apache 2.0) | CLI 무료 (AGPL-3.0) |

## 자료

- [Trivy Java 지원](https://trivy.dev/docs/latest/guide/coverage/language/java), [Grype](https://github.com/anchore/grype)
- OSV-Scanner [지원 대상](https://google.github.io/osv-scanner/supported-languages-and-lockfiles), [오프라인](https://google.github.io/osv-scanner/usage/offline-mode), [자동 수정](https://google.github.io/osv-scanner/experimental/guided-remediation)
- [Dependency-Check 분석기](https://dependency-check.github.io/DependencyCheck/analyzers/index.html), [자료 출처](https://dependency-check.github.io/DependencyCheck/data/index.html)
- 취약점 자료: [OSV 출처](https://osv.dev/), [Mend.io](https://mend.io/vulnerability-database), [Snyk KEV](https://updates.snyk.io/identify-cisa-kev-vulnerabilities-for-compliance/), [Copilot CVE 점검](https://learn.microsoft.com/en-us/azure/developer/java/migration/migrate-github-copilot-app-modernization-for-java-secure-your-application), [LastJ](guide.md), [Trivy](https://trivy.dev/docs/latest/guide/scanner/vulnerability/), [Grype](https://oss.anchore.com/docs/reference/grype/data-sources), [Grype 설정](https://oss.anchore.com/docs/reference/grype/configuration), [Snyk](https://docs.snyk.io/scan-fix-and-prevent/scan-with-snyk/snyk-open-source/manage-vulnerabilities/snyk-vulnerability-database)
- Snyk [JAR 점검](https://docs.snyk.io/developer-tools/snyk-cli/scan-and-maintain-projects-using-the-cli/scan-all-unmanaged-jar-files), [호출 분석](https://docs.snyk.io/manage-risk/prioritize-issues-for-fixing/reachability-analysis)
- [Dependabot 지원 범위](https://docs.github.com/en/code-security/reference/supply-chain-security/supported-ecosystems-and-repositories), [IntelliJ 취약 의존성 점검](https://www.jetbrains.com/help/idea/package-analysis.html)
- [OpenRewrite 라이선스](https://docs.openrewrite.org/licensing/openrewrite-licensing), [취약점 레시피](https://docs.openrewrite.org/recipes/java/dependencies/dependencyvulnerabilitycheck), [미사용 의존성 레시피](https://docs.openrewrite.org/recipes/java/dependencies/removeunuseddependencies)
- [MTA CLI 안내](https://docs.redhat.com/en/documentation/migration_toolkit_for_applications/7.3/html-single/cli_guide/index), [Kantra](https://github.com/konveyor/kantra) (MTA의 기반인 Konveyor의 CLI)
- [Copilot modernization FAQ](https://learn.microsoft.com/en-us/azure/developer/java/migration/migrate-github-copilot-app-modernization-for-java-faq)
- [Apache Tomcat Migration Tool for Jakarta EE](https://github.com/apache/tomcat-jakartaee-migration), [Renovate 설정](https://docs.renovatebot.com/configuration-options)
