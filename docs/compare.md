# 다른 도구와의 비교

[처음 화면으로](../README.md)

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
| 비용·라이선스 | **자기 시스템 점검과 비영리 사용은 무료, 돈을 받고 맡은 일은 유료** | 핵심은 Apache 2.0, 일부는 별도 라이선스·유료 | Red Hat 제품 | Copilot 요금제 | 무료 (Apache 2.0) |

자료: [OpenRewrite 라이선스](https://docs.openrewrite.org/licensing/openrewrite-licensing), [OpenRewrite 취약점 레시피](https://docs.openrewrite.org/recipes/java/dependencies/dependencyvulnerabilitycheck), [OpenRewrite 미사용 의존성 레시피](https://docs.openrewrite.org/recipes/java/dependencies/removeunuseddependencies), [MTA CLI 안내](https://docs.redhat.com/en/documentation/migration_toolkit_for_applications/7.3/html-single/cli_guide/index), [Kantra](https://github.com/konveyor/kantra) (MTA의 기반인 Konveyor의 CLI), [Copilot modernization FAQ](https://learn.microsoft.com/en-us/azure/developer/java/migration/migrate-github-copilot-app-modernization-for-java-faq), [Dependency-Check 분석기](https://dependency-check.github.io/DependencyCheck/analyzers/index.html)
