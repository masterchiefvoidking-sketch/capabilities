# Capability Catalog

The canonical registry of all defined capabilities.

## Organization

Capabilities are grouped by domain category. Each entry is a standalone markdown file following the [capability template](../01_CAPABILITY_CONSTITUTION/CAPABILITY_TEMPLATE.md).

## Categories

| Category | Directory | Capabilities |
|----------|-----------|--------------|
| Infrastructure | `infrastructure/` | Filesystem, Storage, Logging, Configuration, Secrets, Caching |
| Version Control & Data Integrity | `version-control/` | Git, Diff, Merge, Backup, Restore, Sync |
| Search & Discovery | `search/` | Search, Indexing |
| Security & Identity | `security/` | Identity, Authentication, Authorization, Encryption |
| Data Transformation | `data/` | Compression, Import, Export, Validation, Verification, Parsing |
| Content & Media | `content/` | Rendering, Templating, Markdown, PDF, Image/Video/Audio Processing & Generation, OCR (10) |
| Language & Communication | `language/` | Speech Recognition, Speech Synthesis, Translation |
| Messaging & Notifications | `messaging/` | Notifications, Email, Messaging |
| Web | `web/` | Web Browser, Web Crawling |
| Location & Navigation | `location/` | Maps, Navigation, Geolocation |
| Time & Scheduling | `time/` | Calendar, Scheduling |
| Package & Dependency Management | `packages/` | Package Management, Dependency Resolution |
| Simulation & Games | `simulation/` | Simulation, Physics, Game Logic |
| Observability & Quality | `observability/` | Analytics, Telemetry, Testing, Benchmarking |
| Documentation | `documentation/` | Documentation |
| Financial | `financial/` | Market Data |

## Adding a New Capability

1. Confirm no existing entry covers the need (check [INITIAL_CAPABILITY_CATALOG.md](../INITIAL_CAPABILITY_CATALOG.md))
2. Copy [CAPABILITY_TEMPLATE.md](../01_CAPABILITY_CONSTITUTION/CAPABILITY_TEMPLATE.md)
3. Place the file in the appropriate category directory
4. Update [INITIAL_CAPABILITY_CATALOG.md](../INITIAL_CAPABILITY_CATALOG.md)
5. Update [04_DEPENDENCIES/README.md](../04_DEPENDENCIES/README.md) if new relationships emerge

## Index

See [INITIAL_CAPABILITY_CATALOG.md](../INITIAL_CAPABILITY_CATALOG.md) for the complete indexed list.
