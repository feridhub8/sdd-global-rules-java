# Java

## Decided per project

Decide these with me for each project and record the decision in the project's `openspec/config.yaml`:

- Java version.
- Framework and its version (for example Spring Boot).
- Build tool and DSL. Whatever is chosen, always use its committed wrapper (`./gradlew`, `./mvnw`), never a globally installed one.
- Mapping library.
- Whether to use Lombok.
- Package layout inside a service.
- Detailed architecture: any extra layers.

## Packages

- Base package of a microservice is `com.<project>.ms.<service>`.

## Layers

- The default flow is Controller → Service → Repository. No mediator, no CQRS libraries.

## API docs

- Every HTTP service exposes OpenAPI docs with springdoc (`/v3/api-docs`, `/swagger-ui.html`) in non-production environments only; production turns both off. Each endpoint documents its purpose and its possible responses, including error responses.

## Code style

- DTOs are regular classes, not Java records.
- Constructor injection into `private final` fields. No field injection (`@Autowired` on fields).
- File name equals the class name; one top-level class per file.
