# Spring Boot Observability Lab

Academic lab: Spring Boot metrics and logging with Actuator, Prometheus and Grafana.

## What this project demonstrates

MonitoringController exposes demonstration routes. Micrometer exports metrics at /actuator/prometheus; Prometheus scrapes the app and Grafana loads provisioned dashboards. Local demonstration Grafana credentials must be replaced before network deployment.

## Technology

- Java 17 and Maven
- `spring-boot-starter-web`
- `spring-boot-starter-actuator`
- `micrometer-registry-prometheus`
- `spring-boot-starter-test`

## Repository layout

| Path | Purpose |
| --- | --- |
| [tp16-spring-boot-monitoring-logging-main/pom.xml](tp16-spring-boot-monitoring-logging-main/pom.xml) | Build and dependency definitions |
| [tp16-spring-boot-monitoring-logging-main/src/main/java/](tp16-spring-boot-monitoring-logging-main/src/main/java/) | Application source |
| [tp16-spring-boot-monitoring-logging-main/src/main/resources/application-docker.properties](tp16-spring-boot-monitoring-logging-main/src/main/resources/application-docker.properties) | Runtime configuration |
| [tp16-spring-boot-monitoring-logging-main/src/main/resources/application.properties](tp16-spring-boot-monitoring-logging-main/src/main/resources/application.properties) | Runtime configuration |

## Local setup

Install a compatible JDK and Maven. Start any database or identity provider described above, then configure the connection locally. Spring Boot datasource values can be overridden with SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and SPRING_DATASOURCE_PASSWORD.

Commands below start at the repository root:

```bash
cd tp16-spring-boot-monitoring-logging-main
mvn clean package -DskipTests
mvn spring-boot:run
```

## Verification

Run `mvn test` from `tp16-spring-boot-monitoring-logging-main`. This invokes the existing Maven test lifecycle; it does not imply that an automated test suite exists. Database-backed integration tests require their configured services. For Spring Boot modules, open http://localhost:8080 after startup and exercise the routes described above.

## Configuration and security

This is an academic learning project. Demonstration accounts, permissive local settings and sample secrets are unsuitable for public deployment. Keep credentials in environment variables or untracked local configuration, and review the dependency versions before deployment. Existing generated files remain tracked until a separate cleanup is approved.

## Module documentation

The [original module guide](tp16-spring-boot-monitoring-logging-main/README.md) contains additional endpoints and configuration examples. Run its commands from the module directory shown above.

## Observability stack

From the module directory, run `mvn clean package` then `docker compose up --build`. Application: port 8080; Prometheus: 9090; Grafana: 3000. Do not expose Actuator loggers or Grafana demo accounts publicly.

```mermaid
flowchart LR
  App[Spring Boot + Actuator] --> Metrics[Prometheus]
  Metrics --> Grafana[Grafana dashboards]
```
