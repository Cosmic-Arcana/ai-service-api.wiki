# ai-service-api

Cosmic Arcana AI service (NestJS): the fortune-teller's mind. Tarot readings, fictional predictions and every call to Claude through the Anthropic SDK. Built with Claude Code Remote Control from my smartphone, wherever I am, whenever I have tokens left worth spending

## Where it sits

Read from the compose files that start the application for validation.

```mermaid
flowchart LR
  ai_service_api[ai-service-api]
  nasa_service_api[nasa-service-api]
  tarot_service_api[tarot-service-api]
  ai_service_api -->|TCP| nasa_service_api
  tarot_service_api -->|TCP| ai_service_api
  classDef store fill:#eef2ff,stroke:#6366f1;
  classDef external stroke-dasharray: 4 3;
```

### Calls

- [nasa-service-api](https://github.com/Cosmic-Arcana/nasa-service-api/wiki) over TCP

### Called by

- [tarot-service-api](https://github.com/Cosmic-Arcana/tarot-service-api/wiki) over TCP

## Security and dependencies

Open Dependabot alerts: 3 critical, 8 high, 8 medium, 1 low.
Packages in GitHub's dependency graph: 668.

- [Security policy](https://github.com/Cosmic-Arcana/ai-service-api/security/policy)
- [Dependabot alerts](https://github.com/Cosmic-Arcana/ai-service-api/security/dependabot)
- [Dependency graph](https://github.com/Cosmic-Arcana/ai-service-api/network/dependencies)

Generated from the repositories by `npm run wiki` in [cosmic-arcana-infrastructure](https://github.com/Cosmic-Arcana/cosmic-arcana-infrastructure/wiki); edits made here are overwritten.
