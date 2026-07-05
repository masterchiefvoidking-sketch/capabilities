# Initial Capability Catalog

**Generation 2 Foundation — Seeded Capability Index**

This document indexes all capabilities defined at repository inception. Every entry lives in `02_CAPABILITY_CATALOG/` and follows the [capability template](01_CAPABILITY_CONSTITUTION/CAPABILITY_TEMPLATE.md).

---

## Total Capability Count

| Metric | Value |
|--------|-------|
| **Total defined capabilities** | **58** |
| Maturity: `defined` | 58 |
| Maturity: `implemented` | 0 |
| Maturity: `qualified` | 0 |

All 58 capabilities are catalog definitions only. No implementations exist in this repository.

---

## Categories

### Infrastructure (6)

| Capability | Path | Owner |
|------------|------|-------|
| Filesystem | [infrastructure/filesystem.md](02_CAPABILITY_CATALOG/infrastructure/filesystem.md) | `platform-infrastructure` |
| Storage | [infrastructure/storage.md](02_CAPABILITY_CATALOG/infrastructure/storage.md) | `platform-infrastructure` |
| Logging | [infrastructure/logging.md](02_CAPABILITY_CATALOG/infrastructure/logging.md) | `platform-observability` |
| Configuration | [infrastructure/configuration.md](02_CAPABILITY_CATALOG/infrastructure/configuration.md) | `platform-infrastructure` |
| Secrets | [infrastructure/secrets.md](02_CAPABILITY_CATALOG/infrastructure/secrets.md) | `platform-security` |
| Caching | [infrastructure/caching.md](02_CAPABILITY_CATALOG/infrastructure/caching.md) | `platform-infrastructure` |

### Version Control & Data Integrity (6)

| Capability | Path | Owner |
|------------|------|-------|
| Git | [version-control/git.md](02_CAPABILITY_CATALOG/version-control/git.md) | `developer-tooling` |
| Diff | [version-control/diff.md](02_CAPABILITY_CATALOG/version-control/diff.md) | `developer-tooling` |
| Merge | [version-control/merge.md](02_CAPABILITY_CATALOG/version-control/merge.md) | `developer-tooling` |
| Backup | [version-control/backup.md](02_CAPABILITY_CATALOG/version-control/backup.md) | `platform-infrastructure` |
| Restore | [version-control/restore.md](02_CAPABILITY_CATALOG/version-control/restore.md) | `platform-infrastructure` |
| Sync | [version-control/sync.md](02_CAPABILITY_CATALOG/version-control/sync.md) | `platform-infrastructure` |

### Search & Discovery (2)

| Capability | Path | Owner |
|------------|------|-------|
| Search | [search/search.md](02_CAPABILITY_CATALOG/search/search.md) | `platform-data` |
| Indexing | [search/indexing.md](02_CAPABILITY_CATALOG/search/indexing.md) | `platform-data` |

### Security & Identity (4)

| Capability | Path | Owner |
|------------|------|-------|
| Identity | [security/identity.md](02_CAPABILITY_CATALOG/security/identity.md) | `platform-security` |
| Authentication | [security/authentication.md](02_CAPABILITY_CATALOG/security/authentication.md) | `platform-security` |
| Authorization | [security/authorization.md](02_CAPABILITY_CATALOG/security/authorization.md) | `platform-security` |
| Encryption | [security/encryption.md](02_CAPABILITY_CATALOG/security/encryption.md) | `platform-security` |

### Data Transformation (6)

| Capability | Path | Owner |
|------------|------|-------|
| Compression | [data/compression.md](02_CAPABILITY_CATALOG/data/compression.md) | `platform-data` |
| Import | [data/import.md](02_CAPABILITY_CATALOG/data/import.md) | `platform-data` |
| Export | [data/export.md](02_CAPABILITY_CATALOG/data/export.md) | `platform-data` |
| Validation | [data/validation.md](02_CAPABILITY_CATALOG/data/validation.md) | `platform-data` |
| Verification | [data/verification.md](02_CAPABILITY_CATALOG/data/verification.md) | `platform-data` |
| Parsing | [data/parsing.md](02_CAPABILITY_CATALOG/data/parsing.md) | `platform-data` |

### Content & Media (10)

| Capability | Path | Owner |
|------------|------|-------|
| Rendering | [content/rendering.md](02_CAPABILITY_CATALOG/content/rendering.md) | `content-platform` |
| Templating | [content/templating.md](02_CAPABILITY_CATALOG/content/templating.md) | `content-platform` |
| Markdown | [content/markdown.md](02_CAPABILITY_CATALOG/content/markdown.md) | `content-platform` |
| PDF | [content/pdf.md](02_CAPABILITY_CATALOG/content/pdf.md) | `content-platform` |
| Image Processing | [content/image-processing.md](02_CAPABILITY_CATALOG/content/image-processing.md) | `media-platform` |
| Image Generation | [content/image-generation.md](02_CAPABILITY_CATALOG/content/image-generation.md) | `media-platform` |
| Video Processing | [content/video-processing.md](02_CAPABILITY_CATALOG/content/video-processing.md) | `media-platform` |
| Video Generation | [content/video-generation.md](02_CAPABILITY_CATALOG/content/video-generation.md) | `media-platform` |
| Audio Processing | [content/audio-processing.md](02_CAPABILITY_CATALOG/content/audio-processing.md) | `media-platform` |
| OCR | [content/ocr.md](02_CAPABILITY_CATALOG/content/ocr.md) | `media-platform` |

### Language & Communication (3)

| Capability | Path | Owner |
|------------|------|-------|
| Speech Recognition | [language/speech-recognition.md](02_CAPABILITY_CATALOG/language/speech-recognition.md) | `language-platform` |
| Speech Synthesis | [language/speech-synthesis.md](02_CAPABILITY_CATALOG/language/speech-synthesis.md) | `language-platform` |
| Translation | [language/translation.md](02_CAPABILITY_CATALOG/language/translation.md) | `language-platform` |

### Messaging & Notifications (3)

| Capability | Path | Owner |
|------------|------|-------|
| Notifications | [messaging/notifications.md](02_CAPABILITY_CATALOG/messaging/notifications.md) | `platform-messaging` |
| Email | [messaging/email.md](02_CAPABILITY_CATALOG/messaging/email.md) | `platform-messaging` |
| Messaging | [messaging/messaging.md](02_CAPABILITY_CATALOG/messaging/messaging.md) | `platform-messaging` |

### Web (2)

| Capability | Path | Owner |
|------------|------|-------|
| Web Browser | [web/web-browser.md](02_CAPABILITY_CATALOG/web/web-browser.md) | `web-platform` |
| Web Crawling | [web/web-crawling.md](02_CAPABILITY_CATALOG/web/web-crawling.md) | `web-platform` |

### Location & Navigation (3)

| Capability | Path | Owner |
|------------|------|-------|
| Maps | [location/maps.md](02_CAPABILITY_CATALOG/location/maps.md) | `location-platform` |
| Navigation | [location/navigation.md](02_CAPABILITY_CATALOG/location/navigation.md) | `location-platform` |
| Geolocation | [location/geolocation.md](02_CAPABILITY_CATALOG/location/geolocation.md) | `location-platform` |

### Time & Scheduling (2)

| Capability | Path | Owner |
|------------|------|-------|
| Calendar | [time/calendar.md](02_CAPABILITY_CATALOG/time/calendar.md) | `productivity-platform` |
| Scheduling | [time/scheduling.md](02_CAPABILITY_CATALOG/time/scheduling.md) | `platform-infrastructure` |

### Package & Dependency Management (2)

| Capability | Path | Owner |
|------------|------|-------|
| Package Management | [packages/package-management.md](02_CAPABILITY_CATALOG/packages/package-management.md) | `developer-tooling` |
| Dependency Resolution | [packages/dependency-resolution.md](02_CAPABILITY_CATALOG/packages/dependency-resolution.md) | `developer-tooling` |

### Simulation & Games (3)

| Capability | Path | Owner |
|------------|------|-------|
| Simulation | [simulation/simulation.md](02_CAPABILITY_CATALOG/simulation/simulation.md) | `simulation-platform` |
| Physics | [simulation/physics.md](02_CAPABILITY_CATALOG/simulation/physics.md) | `simulation-platform` |
| Game Logic | [simulation/game-logic.md](02_CAPABILITY_CATALOG/simulation/game-logic.md) | `simulation-platform` |

### Observability & Quality (4)

| Capability | Path | Owner |
|------------|------|-------|
| Analytics | [observability/analytics.md](02_CAPABILITY_CATALOG/observability/analytics.md) | `platform-observability` |
| Telemetry | [observability/telemetry.md](02_CAPABILITY_CATALOG/observability/telemetry.md) | `platform-observability` |
| Testing | [observability/testing.md](02_CAPABILITY_CATALOG/observability/testing.md) | `developer-tooling` |
| Benchmarking | [observability/benchmarking.md](02_CAPABILITY_CATALOG/observability/benchmarking.md) | `developer-tooling` |

### Documentation (1)

| Capability | Path | Owner |
|------------|------|-------|
| Documentation | [documentation/documentation.md](02_CAPABILITY_CATALOG/documentation/documentation.md) | `developer-tooling` |

### Financial (1)

| Capability | Path | Owner |
|------------|------|-------|
| Market Data | [financial/market-data.md](02_CAPABILITY_CATALOG/financial/market-data.md) | `financial-platform` |

---

## Undefined Capabilities

The following anticipated capabilities are **not yet defined** in the catalog. See [09_FUTURE/README.md](09_FUTURE/README.md) for details.

| Proposed Capability | Why Not Yet Defined | Priority |
|---------------------|---------------------|----------|
| Workflow Orchestration | Overlaps with Scheduling; needs ADR | High |
| Rate Limiting | Unclear if standalone or sub-scope of Caching | Medium |
| Streaming | Overlaps Messaging, Storage, and Web | Medium |
| Digital Signing | Overlaps Encryption; needs trust model ADR | Medium |
| Natural Language Understanding | Overlaps Parsing, Translation, Search | Medium |
| Content Moderation | Depends on Validation + Language capabilities | Low |
| Plugin System | Meta-capability; needs constitution amendment | Low |
| Multi-Tenancy | Cross-cutting; affects Identity, Authorization, Storage | Low |
| Time Series Storage | Overlaps Storage and Analytics | Low |
| Graph Storage | Overlaps Storage and Indexing | Low |
| Geofencing | Extension of Geolocation; boundary unclear | Low |

---

## Future Research

| Topic | Open Question | Blocking Decision |
|-------|---------------|-------------------|
| Capability composition | How do capabilities compose without becoming a framework? | Constitution amendment |
| Filesystem vs. Storage | When must consumers use Filesystem vs. Storage? | ADR on path vs. key semantics |
| Logging vs. Telemetry | Where is the boundary between event logs and metrics? | ADR on observability split |
| Validation vs. Verification | Schema check vs. semantic/trust check — sufficient separation? | Review after first implementations |
| Scheduling vs. Orchestration | Single trigger vs. multi-step workflow — separate capabilities? | ADR before Workflow Orchestration |
| Image Processing vs. Generation | Shared pipeline or strictly separate? | Review during media implementations |
| Offline-first requirements | Which capabilities must work without network? | Consumer repo survey |
| Test doubles | How should Testing mock other capabilities? | Implementation guide update |

---

## Known Overlaps

Overlaps are intentional adjacencies that require care during implementation. None are errors — they are documented boundaries to prevent scope creep.

| Capabilities | Overlap Area | Resolution |
|--------------|--------------|------------|
| **Filesystem** ↔ **Storage** | Both persist data | Filesystem uses paths; Storage uses keys. ADR required for object-storage backends. |
| **Search** ↔ **Indexing** | Both relate to finding content | Indexing builds structures; Search queries them. Search may fall back to scan without Indexing. |
| **Logging** ↔ **Telemetry** | Both observe systems | Logging = discrete events; Telemetry = quantitative metrics/traces. |
| **Validation** ↔ **Verification** | Both check correctness | Validation = schema/rules; Verification = trust/semantic proof. |
| **Authentication** ↔ **Identity** | Both involve entities | Identity = who exists; Authentication = proving who you are. |
| **Authentication** ↔ **Authorization** | Both involve access | Authentication = verify identity; Authorization = grant/deny actions. |
| **Encryption** ↔ **Secrets** | Both handle sensitive data | Secrets stores values; Encryption transforms data. Secrets uses Encryption. |
| **Backup** ↔ **Sync** | Both copy data | Backup = point-in-time; Sync = continuous replication. |
| **Backup** ↔ **Restore** | Inverse operations | Restore depends on Backup; separate capabilities for clear lifecycle. |
| **Diff** ↔ **Merge** | Both handle versions | Diff computes differences; Merge applies combined changes. |
| **Import** ↔ **Export** | Inverse data flows | Import ingests; Export emits. Shared formats via Parsing. |
| **Rendering** ↔ **Templating** | Both produce content | Templating composes; Rendering produces final output. |
| **Rendering** ↔ **Markdown** | Both produce HTML | Markdown is a specific format; Rendering is general output. |
| **Image Processing** ↔ **Image Generation** | Both produce images | Processing transforms existing; Generation creates new. |
| **Video Processing** ↔ **Video Generation** | Both produce video | Same pattern as image capabilities. |
| **Speech Recognition** ↔ **Translation** | Both handle language | Recognition = audio→text; Translation = language→language. |
| **Notifications** ↔ **Messaging** ↔ **Email** | All deliver messages | Notifications = alerts; Messaging = real-time bidirectional; Email = async formal. |
| **Web Browser** ↔ **Web Crawling** | Both fetch web content | Browser = interactive; Crawling = systematic batch retrieval. |
| **Maps** ↔ **Navigation** ↔ **Geolocation** | All involve location | Geolocation = position; Maps = visualization; Navigation = routing. |
| **Calendar** ↔ **Scheduling** | Both involve time triggers | Calendar = events/availability; Scheduling = action execution triggers. |
| **Package Management** ↔ **Dependency Resolution** | Both manage packages | Resolution computes versions; Management installs them. |
| **Simulation** ↔ **Physics** ↔ **Game Logic** | All model state | Physics = physical rules; Game Logic = rules/scoring; Simulation = time advancement. |
| **Analytics** ↔ **Telemetry** | Both measure systems | Telemetry collects; Analytics aggregates/analyzes. |
| **Testing** ↔ **Benchmarking** | Both evaluate systems | Testing = correctness; Benchmarking = performance. |
| **Parsing** ↔ **Markdown** | Both parse text | Markdown is a specific format handled by Parsing grammars. |
| **Compression** ↔ **Image/Video/Audio Processing** | Both encode data | Compression is general; media processing includes domain-specific codecs. |
| **Caching** ↔ **Storage** | Both hold data | Caching is ephemeral/temporary; Storage is durable. |
| **Configuration** ↔ **Secrets** | Both provide settings | Configuration = non-sensitive settings; Secrets = sensitive values. |

---

## Next Recommended Capability to Implement

**Configuration** is the recommended first implementation.

### Rationale

Configuration is the highest-fanout dependency in the catalog. It is consumed — directly or transitively — by nearly every other capability. Implementing it first in a consumer repository establishes patterns for:

1. **Filesystem integration** — loading config files from disk
2. **Secrets integration** — resolving sensitive values without embedding them
3. **Validation integration** — rejecting invalid config at startup
4. **Logging integration** — observability from day one

### Suggested Implementation Order

After Configuration, implement in this dependency order:

```
1. Configuration
2. Filesystem
3. Logging
4. Secrets
5. Validation
6. Storage
7. Identity → Authentication → Authorization
8. Encryption
9. (domain-specific capabilities as consumer repos require)
```

### Why Not Lower-Level First?

Filesystem could be argued as more primitive, but Configuration defines how Filesystem paths, log levels, and secret vault endpoints are discovered. A minimal Configuration implementation (environment variables + single config file) unblocks everything else.

---

## Owner Summary

| Owner | Capability Count |
|-------|------------------|
| `platform-infrastructure` | 8 |
| `platform-security` | 5 |
| `platform-observability` | 3 |
| `platform-data` | 8 |
| `developer-tooling` | 8 |
| `content-platform` | 4 |
| `media-platform` | 6 |
| `language-platform` | 3 |
| `platform-messaging` | 3 |
| `web-platform` | 2 |
| `location-platform` | 3 |
| `productivity-platform` | 1 |
| `simulation-platform` | 3 |
| `financial-platform` | 1 |

---

## Alphabetical Index

| # | Capability | Category |
|---|------------|----------|
| 1 | Analytics | Observability & Quality |
| 2 | Audio Processing | Content & Media |
| 3 | Authentication | Security & Identity |
| 4 | Authorization | Security & Identity |
| 5 | Backup | Version Control & Data Integrity |
| 6 | Benchmarking | Observability & Quality |
| 7 | Caching | Infrastructure |
| 8 | Calendar | Time & Scheduling |
| 9 | Compression | Data Transformation |
| 10 | Configuration | Infrastructure |
| 11 | Dependency Resolution | Package & Dependency Management |
| 12 | Diff | Version Control & Data Integrity |
| 13 | Documentation | Documentation |
| 14 | Email | Messaging & Notifications |
| 15 | Encryption | Security & Identity |
| 16 | Export | Data Transformation |
| 17 | Filesystem | Infrastructure |
| 18 | Game Logic | Simulation & Games |
| 19 | Geolocation | Location & Navigation |
| 20 | Git | Version Control & Data Integrity |
| 21 | Identity | Security & Identity |
| 22 | Image Generation | Content & Media |
| 23 | Image Processing | Content & Media |
| 24 | Import | Data Transformation |
| 25 | Indexing | Search & Discovery |
| 26 | Logging | Infrastructure |
| 27 | Maps | Location & Navigation |
| 28 | Market Data | Financial |
| 29 | Markdown | Content & Media |
| 30 | Merge | Version Control & Data Integrity |
| 31 | Messaging | Messaging & Notifications |
| 32 | Navigation | Location & Navigation |
| 33 | Notifications | Messaging & Notifications |
| 34 | OCR | Content & Media |
| 35 | Package Management | Package & Dependency Management |
| 36 | Parsing | Data Transformation |
| 37 | PDF | Content & Media |
| 38 | Physics | Simulation & Games |
| 39 | Rendering | Content & Media |
| 40 | Restore | Version Control & Data Integrity |
| 41 | Scheduling | Time & Scheduling |
| 42 | Search | Search & Discovery |
| 43 | Secrets | Infrastructure |
| 44 | Simulation | Simulation & Games |
| 45 | Speech Recognition | Language & Communication |
| 46 | Speech Synthesis | Language & Communication |
| 47 | Storage | Infrastructure |
| 48 | Sync | Version Control & Data Integrity |
| 49 | Telemetry | Observability & Quality |
| 50 | Templating | Content & Media |
| 51 | Testing | Observability & Quality |
| 52 | Translation | Language & Communication |
| 53 | Validation | Data Transformation |
| 54 | Verification | Data Transformation |
| 55 | Video Generation | Content & Media |
| 56 | Video Processing | Content & Media |
| 57 | Web Browser | Web |
| 58 | Web Crawling | Web |

---

*Last updated: Generation 2 Foundation seed*
