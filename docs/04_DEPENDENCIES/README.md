# Dependencies

Cross-capability dependency relationships at the conceptual level.

## Dependency Types

| Type | Description |
|------|-------------|
| **Hard** | Capability cannot function without the dependency |
| **Soft** | Capability degrades gracefully without the dependency |
| **External** | Outside this catalog (OS, hardware, third-party API) |

## Core Dependency Graph

```
                    ┌─────────────┐
                    │ Configuration│
                    └──────┬──────┘
                           │
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
   ┌───────────┐    ┌───────────┐    ┌───────────┐
   │ Filesystem │    │  Secrets  │    │  Logging  │
   └─────┬─────┘    └─────┬─────┘    └───────────┘
         │                │
    ┌────┴────┬───────────┼──────────┬──────────┐
    ▼         ▼           ▼          ▼          ▼
 Storage   Git      Encryption   Caching    Backup
    │         │           │          │          │
    └────┬────┴───────────┴──────────┴────┬─────┘
         ▼                                ▼
     Indexing ◄── Search              Restore/Sync
         │
         ▼
    Most content, web, and observability capabilities
```

## Security Chain

```
Identity ──► Authentication ──► Authorization
                  │
                  ▼
            Encryption ◄── Secrets
```

## Identity & Access

| Capability | Depends On |
|------------|------------|
| Authentication | Identity, Secrets |
| Authorization | Authentication, Identity |
| Encryption | Secrets (for key material) |

## Data Pipeline Chain

```
Import ──► Parsing ──► Validation ──► Verification
              │              │
              ▼              ▼
         Indexing        Storage ──► Export
```

## Media Pipeline

```
Import ──► Image/Video/Audio Processing ──► Rendering ──► Export
                              │
                              ▼
                    Image/Video/Audio Generation
```

## Observability Chain

```
Logging ──► Telemetry ──► Analytics
              │
              ▼
         Benchmarking ◄── Testing
```

## Notable Soft Dependencies

| Capability | Soft Dependency | Behavior Without It |
|------------|-----------------|---------------------|
| Search | Indexing | Falls back to scan-based search |
| Caching | Storage | Operates in-memory only |
| Notifications | Messaging | Uses alternate delivery channel |
| Navigation | Geolocation | Requires manual position input |
| Market Data | Caching | Higher latency, more API calls |

## Rules

1. Circular hard dependencies are forbidden — resolve via ADR
2. New dependencies must reference existing catalog entries
3. External dependencies must be listed explicitly in each capability's definition
4. Update this document when new cross-cutting relationships emerge

## Per-Capability Dependencies

See individual entries in `02_CAPABILITY_CATALOG/` for authoritative dependency lists per capability.
