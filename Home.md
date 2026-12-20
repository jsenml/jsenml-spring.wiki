# JSenML Spring

Spring Boot integration of JSenML: SenML support in Boot's Jackson mappers and `Gson`, SenML media types in HTTP
bodies of Spring MVC and WebFlux, and SenML schemas in springdoc-openapi documents.

> These pages live in the [`docs/`][docs-folder] folder of the repository and are published to the wiki on every push
> to `main`. Edit them there - changes made directly in the wiki are overwritten on the next publish.

## Contents

*   [Spring Boot](./Spring-Boot) - starter, autoconfiguration, HTTP bodies in Spring MVC and WebFlux, springdoc.
*   [Examples](./Examples) - Spring MVC and WebFlux applications, messaging with RabbitMQ and Kafka, and a producer
    sending random measurements.
*   [Development](./Development) - building, conventions, CI, releasing and these docs.

## At a glance

*   **Java:** 17+, Spring Boot, JSpecify nullness annotations
*   **Dependencies:** `jsenml-api`, optionally `jsenml-jackson` and `jsenml-gson`
*   **License:** Apache 2.0

[docs-folder]: https://github.com/jsenml/jsenml-spring/tree/main/docs
