# Log4shell vulnerability identification and Remediation

## 1. Project Overview
**Project:** Log4Shell Vulnerability Remediation Lab  
**Vulnerability:** CVE-2021-44228  
**Application:** Spring Boot vulnerable application  
**Environment:** Kali Linux, Docker, Gradle  
**Purpose:** Identify a vulnerable Log4j dependency, upgrade it, rebuild the application, and verify the remediation.

## 2. Initial Findings
The original application contained:

- Log4j Core 2.14.1
- Spring Boot 2.6.1
- Java 8

Log4j 2.14.1 is affected by CVE-2021-44228 (Log4Shell).

## 3. Vulnerability Testing
A controlled test was performed against the local Docker application.

Evidence included:
- JNDI lookup activity in application logs.
- An HTTP request for Hello.class on the local test server.
- Confirmation that the original application used Log4j 2.14.1.

The observations confirmed a JNDI lookup and class-file retrieval attempt, not successful remote code execution.

## 4. Remediation
The following actions were completed:

1. Updated the Log4j dependency to version 2.17.2.
2. Rebuilt the Spring Boot application using Gradle.
3. Created a separate Docker image named `log4shell-patched:1.0`.
4. Started the patched application on port 8082.
5. Preserved the original vulnerable application on port 8080.

## 5. Verification Results

| Check | Original | Patched |
|---|---|---|
| Log4j Core | 2.14.1 | 2.17.2 |
| Docker container | vulnerable-app | patched-app |
| Port | 8080 | 8082 |
| HTTP test | Successful | Successful |

The patched application returned `Hello, world!` and its packaged dependency was verified as Log4j Core 2.17.2.

## 6. Conclusion
The lab demonstrated how to identify an outdated vulnerable dependency, upgrade it, rebuild an application, and verify the remediation.

Log4j 2.17.2 addresses CVE-2021-44228. Further security testing is still necessary to assess other vulnerabilities in the application and its runtime environment.

## 7. Tools Used
- Kali Linux
- Docker
- Gradle
- Java
- curl
- Linux terminal
- Apache Log4j

## 8. Skills Practised
- Vulnerability identification
- Dependency inspection
- Secure software remediation
- Docker image building
- Application testing
- Security documentation
