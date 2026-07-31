# Repository Strategy

Related issue: [#35 Create new repos for ChaBo services](https://github.com/ChaBo-Project/chabo-microservices/issues/35)

ChaBo should avoid creating one GitHub repository per microservice at this
stage. The project deliverables emphasize a reusable chatbot framework,
modular Docker containers, API standards, documentation, and structured
repositories. Those goals are better served by a small number of repositories
with clear boundaries, plus independently published Docker images for reusable
services.

## Decision

Use `chabo-microservices` as the primary framework repository.

Reusable services should be separated by folder, API contract, Docker image,
tests, and documentation, not by GitHub repository, until there is a strong
operational reason to extract one.

## Why Not Many Repositories

A repository per service would make the project look modular, but it would add
coordination cost before the contracts are stable:

- More pull requests across repos for one feature.
- More duplicated GitHub Actions, Docker, security, and release setup.
- Harder local development for implementers.
- Harder documentation consistency.
- More work to keep API standards, examples, and deployment files aligned.

The better reuse boundary is the published artifact:

```text
source code in one framework repo
  -> tested service folder
  -> service-specific Docker image
  -> documented OpenAPI contract
  -> reusable deployment example
```

## Repository Model

| Repository | Status | Purpose |
| --- | --- | --- |
| `ChaBo-Project/chabo-microservices` | Current, primary | Reusable framework services, API contracts, Dockerfiles, tests, examples, and deployment patterns. |
| `ChaBo-Project/ChaBo-Project.github.io` | Current | Public documentation website and project website. |
| `ChaBo-Project/chabo-implementations` | Optional later | Chatbot-specific use cases, demos, datasets, and integration recipes when they should not live in the framework repo. |
| `ChaBo-Project/chabo-ops` | Optional later | Shared Helm charts, Kubernetes manifests, monitoring stacks, and environment templates if deployment assets outgrow the framework repo. |

Do not create individual service repositories such as
`chabo-channel-whatsapp`, `chabo-channel-speech`, or `chabo-ai-embedding` yet.
Those services should first mature inside `chabo-microservices`.

## Proposed Framework Layout

The current repository already contains reusable services. Future work should
gradually organize them into clearer categories without a large disruptive
refactor.

Recommended target layout:

```text
apps/
  orchestrator/
  management/
  multilingual-demonstrator/

services/
  ai/
    embedding/
    retrieval/
    reranking/
    nlu-rasa/
    speech/
    translation/
  channels/
    whatsapp/
    web-widget/
    ussd/
    ivr/
  infrastructure/
    logging/
    configuration/

contracts/
  openapi/
  events/

deploy/
  compose/
  kubernetes/
  nginx/

docs/
  architecture/
  channels/
  services/
  deployment/
  tutorials/
```

This target layout does not need to be completed immediately. Existing folders
can be moved gradually when a service is touched for implementation work.

## Deliverables Mapped To Repositories

| Deliverable area | Home |
| --- | --- |
| Requirements analysis report and service list | `chabo-microservices/docs/` and public docs site |
| Interoperability and API standards | `chabo-microservices/docs/guidelines/` and public docs site |
| Documentation website | `ChaBo-Project.github.io` |
| Repository structure and contribution rules | `chabo-microservices/docs/architecture/` and `CONTRIBUTING.md` |
| Generic RAG orchestrator | `chabo-microservices/apps/orchestrator/` |
| Embedding, retrieval, reranking, NLU, speech, and translation services | `chabo-microservices/services/ai/` |
| WhatsApp, web widget, USSD, IVR, and speech channels | `chabo-microservices/services/channels/` |
| TYPO3 administration backend, user management, document upload, RAG CMS, chat logs | `chabo-microservices/apps/management/` initially |
| Logging and configuration services | `chabo-microservices/services/infrastructure/` |
| Use case chatbot implementations and datasets | `chabo-implementations` later, or `examples/` while small |
| UAT and reusable deployment guides | `chabo-microservices/deploy/` and `docs/deployment/` |

## Service Categories

The known services from the deliverables can be grouped into five categories.

| Category | Services |
| --- | --- |
| Core framework | Orchestrator, RAG processing, API gateway or reverse proxy integration |
| AI services | Embeddings, vector retrieval, reranking, RASA NLU, ASR, TTS, translation |
| Channels | Website widget, WhatsApp, speech, USSD, IVR, multilingual demonstrator |
| Management | TYPO3 administration backend, user management, document upload, RAG CMS, chat logs |
| Infrastructure | Logging, configuration, monitoring, deployment templates |

These are repository folders and Docker image families, not necessarily
separate GitHub repositories.

## Reuse Rules

For a service to be considered reusable, it must provide:

- A documented HTTP API or event contract.
- OpenAPI documentation where applicable.
- A `Dockerfile`.
- Runtime configuration through environment variables.
- A local development command.
- Unit or smoke tests.
- A health endpoint.
- Example requests.
- Deployment notes.
- No committed secrets.

The reusable unit for implementers should be:

```text
Docker image + API contract + documentation + example configuration
```

not:

```text
GitHub repository clone
```

This allows implementers to compose services without needing to understand the
whole codebase.

## When To Extract A Separate Repository

A service may move out of `chabo-microservices` only when most of these are
true:

- It has a stable public API.
- It has an independent release cadence.
- It has independent maintainers or ownership.
- It has a different technology stack that creates heavy tooling conflicts.
- It is reused by several projects without requiring the rest of the framework.
- Its CI, security, or deployment process is materially different.
- The code size or release history makes the monorepo hard to maintain.

Examples:

- A TYPO3 management backend may become `chabo-management` if it grows into a
  full standalone application with its own release process.
- Shared Helm charts may become `chabo-ops` if Kubernetes assets become large
  and reusable across multiple deployments.
- Use case implementations may become `chabo-implementations` if they include
  chatbot-specific configuration, content, or datasets.

## Image Naming

Each reusable service should publish a Docker image even while the source stays
in the monorepo.

Recommended names:

```text
ghcr.io/chabo-project/chabo-orchestrator
ghcr.io/chabo-project/chabo-embedding-service
ghcr.io/chabo-project/chabo-retrieval-service
ghcr.io/chabo-project/chabo-reranking-service
ghcr.io/chabo-project/chabo-nlu-rasa-service
ghcr.io/chabo-project/chabo-speech-service
ghcr.io/chabo-project/chabo-translation-service
ghcr.io/chabo-project/chabo-whatsapp-channel
ghcr.io/chabo-project/chabo-web-widget-channel
ghcr.io/chabo-project/chabo-ussd-channel
ghcr.io/chabo-project/chabo-ivr-channel
ghcr.io/chabo-project/chabo-logging-service
ghcr.io/chabo-project/chabo-configuration-service
```

Images should be versioned by semantic version tags when stable and by commit
or branch tags during UAT.

## GitHub Setup Needed Now

Immediate actions:

1. Keep `chabo-microservices` as the main development repository.
2. Keep `ChaBo-Project.github.io` as the public documentation repository.
3. Add labels for service categories:
   - `area:core`
   - `area:ai`
   - `area:channels`
   - `area:management`
   - `area:infrastructure`
   - `area:docs`
4. Keep publishing service Docker images from `chabo-microservices`.
5. Add service-specific README files and OpenAPI documentation as each service
   matures.

Deferred actions:

1. Create `chabo-implementations` only when the first use case needs its own
   code, data, or deployment package.
2. Create `chabo-ops` only when shared deployment assets become too large for
   the framework repo.
3. Extract `chabo-management` only if the TYPO3 backend becomes a standalone
   product with independent lifecycle.

## Migration Path

1. Document service boundaries and API standards.
2. Keep current services in the monorepo.
3. Add consistent Docker image publishing per service.
4. Add OpenAPI contracts under `contracts/openapi/`.
5. Group service folders gradually by category.
6. Split a repo only after the extraction criteria are met.
7. Preserve history during extraction using `git filter-repo` or equivalent
   tooling.

## Current Position

For version 1.0, ChaBo should be presented as:

```text
one reusable framework repository
one public documentation repository
many reusable Dockerized services
clear API contracts
optional implementation and operations repositories later
```

This keeps the architecture reusable without making the GitHub organization
hard to operate.
