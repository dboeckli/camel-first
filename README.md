# camel-first — Apache Camel with Spring Boot

[![Maven Build](https://github.com/dboeckli/camel-first/actions/workflows/maven-build.yml/badge.svg)](https://github.com/dboeckli/camel-first/actions/workflows/maven-build.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_camel-first&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=dboeckli_camel-first)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_camel-first&metric=coverage)](https://sonarcloud.io/summary/new_code?id=dboeckli_camel-first)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_camel-first&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_camel-first)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_camel-first&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_camel-first)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=dboeckli_camel-first&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=dboeckli_camel-first)

A hands-on learning project for Apache Camel on Spring Boot. It collects small, focused routes that
demonstrate message transformation, bean invocation, custom processors, JMS messaging, file
processing, structured logging and observability.

|  Component   | Version |
|--------------|---------|
| Spring Boot  | 4.1.x   |
| Java         | 25      |
| Apache Camel | 4.22.x  |

Based on the Udemy course
[Apache Camel Framework with Spring Boot](https://www.udemy.com/course/apache-camel-framework-with-spring-boot).
The course slides are in [doc/ApacheCamelPresentation.pdf](doc/ApacheCamelPresentation.pdf).

## Introduction

All routes are plain Camel `RouteBuilder`s registered as Spring components. They are meant to be read
and modified: each one shows a single concept, logs what it does, and can be enabled or disabled
individually. The application also demonstrates production-relevant topics — health checks,
request logging, metrics, distributed tracing with OpenTelemetry, and container/cluster deployment.

## Architecture

```mermaid
graph LR
    Client(["Client"])

    subgraph App ["Spring Boot + Camel :8080"]
        Camel["Application\n(timer, file, JMS routes)\nActuator: /actuator/**"]
    end

    subgraph Messaging ["Messaging"]
        Artemis[("ActiveMQ Artemis\n:61616\nconsole :8161")]
    end

    subgraph Files ["File system"]
        Input[/"files/input"/]
        Output[/"files/output"/]
        Logs[/"target/logs\nJSON + ECS"/]
    end

    subgraph Observability ["Observability (compose.yaml)"]
        OTel["OTel Collector\n:4317 / :4318"]
        Jaeger["Jaeger\n:16686"]
        Zipkin["Zipkin\n:9411"]
        Prometheus["Prometheus\n:9090"]
        APM["Elastic APM Server\n:8200"]
        ES[("Elasticsearch\n:9200")]
        Kibana["Kibana\n:5601"]
    end

    Client -->|"HTTP"| Camel
    Camel -->|"reads"| Input
    Camel -->|"writes"| Output
    Camel -->|"jms:queue"| Artemis
    Camel -->|"JSON / ECS"| Logs
    Camel -.->|"OTLP traces / metrics"| OTel
    OTel -->|"traces"| Jaeger
    OTel -->|"traces"| Zipkin
    OTel -->|"metrics (:8889)"| Prometheus
    OTel -->|"traces / metrics"| APM
    APM --> ES
    Kibana -->|"queries"| ES
```

The timer routes write to the log endpoint, `MyFileRouter` bridges `files/input` and
`files/output`, and `ActiveMqSenderRouter` publishes to the Artemis queue. Traces and metrics are
exported via OTLP to the collector, which fans them out to Jaeger, Zipkin, Prometheus and the
Elastic stack (see `monitoring/`).

## Prerequisites

- JDK 25
- Docker (for the Artemis broker and the optional monitoring stack)
- IntelliJ IDEA (recommended) or any IDE; the project ships with ready-to-use run configurations in `.run/`

The Maven wrapper (`./mvnw`) is included, so no separate Maven installation is required.

## Run locally

The `local` profile is required; it contains the broker connection and all route toggles:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

The `local` profile enables Spring Boot Docker Compose support, so the services in `compose.yaml`
(Artemis plus the monitoring stack) are started automatically. To start only the broker and run the
application without the rest of the stack:

```bash
docker compose up -d jms
./mvnw spring-boot:run -Dspring-boot.run.profiles=local \
  -Dspring-boot.run.arguments=--spring.docker.compose.enabled=false
```

Useful endpoints:

|            What             |                                   URL                                    |
|-----------------------------|--------------------------------------------------------------------------|
| Application                 | http://localhost:8080                                                    |
| Actuator                    | http://localhost:8080/actuator                                           |
| Health (readiness/liveness) | http://localhost:8080/actuator/health                                    |
| Prometheus metrics          | http://localhost:8080/actuator/prometheus                                |
| Artemis console             | http://localhost:8161/console (user `artemis`, password `simetraehcapa`) |
| Artemis broker              | `tcp://localhost:61616`                                                  |
| Jaeger UI                   | http://localhost:16686                                                   |
| Zipkin UI                   | http://localhost:9411                                                    |
| Prometheus UI               | http://localhost:9090                                                    |
| Kibana                      | http://localhost:5601                                                    |

Sample requests for all actuator endpoints are in [restRequest/actuator.http](restRequest/actuator.http).

## Routes

|         Route          |                   ID                   |                                    Shows                                    |
|------------------------|----------------------------------------|-----------------------------------------------------------------------------|
| `MyFirstTimerRouter`   | `my-first-timer-route`                 | Calling a bean for transformation and processing, plus a custom `Processor` |
| `MySecondTimerRouter`  | `my-second-timer-route`                | `transform().method(...)` with a Spring bean                                |
| `MyThirdTimerRouter`   | `my-third-timer-route`                 | `transform().constant(...)`                                                 |
| `MyForthTimerRouter`   | `my-forth-timer-route`                 | Inline processor lambda in the DSL                                          |
| `ActiveMqSenderRouter` | `active-mq-timer-route`                | Sending to a JMS queue, with OpenTelemetry baggage handling                 |
| `MyFileRouter`         | `list-files-route`, `copy-files-route` | Listing `files/input` on startup and copying files to `files/output`        |

The timer routes fire every five seconds (the ActiveMQ route every ten). The file route logs each
picked-up file with name, path and size, then writes it to `files/output`; test files live in
`files/` and are described in [files/README.md](files/README.md).

## Configuration

Active profile and route switches live in
[src/main/resources/application-local.yaml](src/main/resources/application-local.yaml):

```yaml
application:
  camel:
    my-first-camel-route:
      enabled: true
    active-mq-route:
      enabled: true
    file-route:
      enabled: true
```

The same keys can be overridden as JVM properties, e.g.
`-Dapplication.camel.active-mq-route.enabled=false`. The `.run/` run configurations show working
examples, including one that disables all timer routes.

## Observability

- Spring Boot Actuator exposes health, metrics, info, environment and HTTP exchange endpoints; the
  `local` profile exposes all of them.
- `RequestLoggingFilter` logs incoming requests (payload and headers) and excludes
  `/actuator/health` by default.
- OpenTelemetry tracing is configured in `application-local.yaml` (W3C trace context and baggage,
  Logback MDC integration). The `compose.yaml` stack provides Jaeger, Zipkin, Prometheus,
  Elasticsearch/Kibana and the OTel Collector (UI URLs in the endpoints table above).
- Logback writes JSON logs to `target/logs/spring.log` and ECS-formatted logs to
  `target/logs/spring-ecs.log`.

## Tests

```bash
./mvnw test        # unit and integration tests
./mvnw validate    # formatting checks (spring-javaformat, spotless, shfmt)
```

### Testing the file route

The file route is covered on two levels:

- `MyFileRouterTest` copies the test files from [`files/`](files/README.md) into `files/input`, starts
  `copy-files-route` and verifies via a Camel mock and the `files/output` folder that every file was
  processed. It starts Artemis through `compose-with-mq.yaml`, so Docker must be running:
  `./mvnw test -Dtest=MyFileRouterTest`.
- `MyFileRouterListingTest` tests the listing logic (`listFilesInDir`, `buildListing`, `safeSize`)
  directly, without Camel or Docker.

For a manual check, copy files from [`files/`](files/README.md) into `files/input` (or add your own),
start the application with the `local` profile and inspect `files/output` and the logs. The test-data
layout and lifecycle are documented in [`files/README.md`](files/README.md).

## Deployment

Kubernetes manifests are generated by Maven filtering into `target/k8s`, the Helm chart lives in
`helm-charts/`:

```bash
./mvnw clean install -DskipTests -Dskip.docker.build=true
kubectl apply -f target/k8s/
```

For the Helm-based deployment (namespace `camel-first`) the actuator is exposed on port 30080 and the
Artemis console on http://localhost:30161/console (see `helm-charts/values.yaml`). See `helm-charts/`
and the release rules in [pom.xml](pom.xml). CI/CD runs through the workflows in
[.github/workflows](.github/workflows): `maven-build.yml` (build, test, analysis, image publishing),
`release.yml` and `deploy-and-test-cluster.yml`.

## Sandbox

Development in an isolated Docker sandbox via
[opencode-sandbox-kit](https://github.com/dboeckli/opencode-sandbox-kit).
Prerequisites: `sbx` CLI, secrets (`sbx secret set github` + `sbx secret set github-maven`),
IntelliJ-MCP registration (`sbx mcp add idea --url http://localhost:64342/stream --skip-ssrf-check`).

Allow the kit sources (GitHub / Codeberg, without cloning):

```powershell
sbx settings set kit.allowedSources --% "["docker.io/","github.com/dboeckli/","codeberg.org/dboeckli/"]"
```

Start (PowerShell) with a read-only host Maven cache (no re-download of cached dependencies):

```powershell
sbx run docker.io/domboeckli/sbx-opencode:latest `
    --skills=off `
    --static-mcp idea,k8s,docker `
    . `
    "C:\development\maven-repo:ro"
```

## Credits

Many thanks to **John Thompson** ([@springframeworkguru](https://github.com/springframeworkguru), [springframework.guru](https://springframework.guru))
for his excellent Spring Framework / Spring Boot courses on Udemy.
