# Consumers

Registry of systems and repositories expected to consume capabilities.

## Purpose

Track **who uses what** so that:

- Breaking boundary changes are communicated to affected consumers
- Duplicate implementations are visible
- Implementation priority can be informed by demand

## Consumer Registry Format

When a consumer repository implements a capability, record it here:

```markdown
### {Consumer Repository Name}

| Capability | Maturity | Implementation Path | Notes |
|------------|----------|---------------------|-------|
| Filesystem | implemented | `src/fs/` | Local dev only |
```

## Expected Consumer Types

| Consumer Type | Typical Capabilities Consumed |
|---------------|-------------------------------|
| Application repos | Rendering, Authentication, Storage, Notifications |
| Automation repos | Scheduling, Git, Backup, Sync |
| Data pipelines | Import, Parsing, Validation, Indexing, Export |
| Media tools | Image/Video/Audio Processing, Rendering, Export |
| Dev tooling | Testing, Benchmarking, Documentation, Configuration |
| Infrastructure | Logging, Telemetry, Secrets, Caching |

## Current Registry

> No consumer implementations registered yet. This is a Generation 2 foundation catalog.

As consumer repositories adopt capabilities, add entries below.

---

## Adoption Checklist for Consumer Repos

1. Identify required capabilities from `02_CAPABILITY_CATALOG/`
2. Link to catalog entries in consumer README
3. Register in this document
4. Report implementation maturity back to catalog entries
5. Do not expand capability scope in consumer repos — propose catalog changes instead

## Notification Protocol

When a capability definition changes:

1. Owner identifies affected consumers from this registry
2. Material changes require ADR in `08_DECISIONS/`
3. Deprecated capabilities must list migration path and timeline
