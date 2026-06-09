# Modernization Plan: appsso-starter-java Modernization

**Project**: appsso-starter-java

---

## Technical Framework

- **Language**: Java 17
- **Framework**: Spring Boot 3.1.0 (Spring Security 6.x, OAuth2 Client)
- **Build Tool**: Gradle 8.x
- **Database**: None
- **Key Dependencies**: Spring Boot Web, Thymeleaf, Spring Security OAuth2 Client, Bootstrap

---

## Overview

> This migration modernizes the appsso-starter-java application to comply with the Enterprise Modernization Policy, targeting Java 21 LTS and ensuring all known security vulnerabilities are remediated. The application currently runs on Java 17 with Spring Boot 3.1.0 as a Spring Security OAuth2/OIDC SSO starter hosted on AWS. The new architecture will:
>
> - Upgrade the Java runtime to 21 LTS, the approved enterprise target, enabling modern language features and long-term support
> - Remediate all known CVEs in project dependencies to meet enterprise security standards before deployment
>
> The migration follows a Refactor strategy (per the Enterprise Modernization Policy) with code-level changes to upgrade the Java runtime, followed by a security scan and remediation pass.

---

## Migration Impact Summary

| Application          | Original Service | New Azure Service | Authentication | Comments                          |
|----------------------|------------------|-------------------|----------------|-----------------------------------|
| appsso-starter-java  | Java 17 runtime  | Java 21 LTS       | N/A            | Runtime upgrade per targets.md    |
| appsso-starter-java  | N/A              | N/A               | N/A            | CVE remediation for all deps      |

---

## Task List

| # | Task ID                  | Type    | Description                                  |
|---|--------------------------|---------|----------------------------------------------|
| 1 | 001-upgrade-java-21      | upgrade | Upgrade Java runtime from 17 to 21 LTS        |
| 2 | 002-security             | security| Scan and remediate CVEs in all dependencies   |

---

## Open Questions & Questionnaire

- [x] Q: Should the plan include environment/infrastructure provisioning? → A: No — no infrastructure configuration found; code migration only.
- [x] Q: Should the plan include integration testing? → A: No — user did not request integration testing and no environment was provided.
- [x] Q: Should the plan include a security scan and CVE remediation task? → A: Yes — default: always include security/CVE remediation.
- [x] Q: Which Azure deployment target should the plan use? → A: No deployment — user requested code modernization only.
