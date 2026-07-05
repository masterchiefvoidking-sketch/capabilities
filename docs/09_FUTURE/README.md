# Future

Research areas, undefined capabilities, and planned catalog expansion.

## Undefined Capabilities

Capabilities not yet in the catalog but anticipated:

| Proposed Capability | Rationale | Blocker |
|---------------------|-----------|---------|
| Workflow Orchestration | Multi-step job coordination across capabilities | Overlaps with Scheduling; needs ADR |
| Rate Limiting | Protect external API quotas | May be sub-scope of Caching or standalone |
| Content Moderation | Safety filtering for user-generated content | Depends on Validation + Language capabilities first |
| Digital Signing | Non-repudiation beyond Encryption | Needs legal/trust model ADR |
| Streaming | Real-time data transport | Overlaps Messaging, Storage, and Web |
| Plugin System | Dynamic capability loading | Meta-capability; needs constitution amendment |
| Multi-Tenancy | Isolated execution contexts | Cross-cutting; affects Identity, Authorization, Storage |
| Time Series | Specialized temporal data storage | Overlaps Storage and Analytics |
| Graph Database | Relationship-native storage | Overlaps Storage and Indexing |
| Natural Language Understanding | Intent and entity extraction beyond Parsing | Overlaps Parsing, Translation, Search |

## Future Research

| Topic | Question | Related Capabilities |
|-------|----------|---------------------|
| Capability composition | How do capabilities compose without becoming a framework? | All |
| Local vs. cloud | Which capabilities assume network availability? | Storage, Sync, Market Data |
| Offline-first | Which capabilities must work without connectivity? | Maps, Navigation, Calendar |
| Privacy boundaries | Where does Encryption end and Identity begin? | Encryption, Identity, Secrets |
| Media pipeline standards | Common format contracts between media capabilities | Image/Video/Audio Processing |
| Test doubles | How should Testing capability mock other capabilities? | Testing, all consumers |
| Cost attribution | How does Telemetry relate to Analytics for billing? | Telemetry, Analytics |

## Planned Catalog Additions

Priority order for new definitions (after initial seed):

1. Workflow Orchestration (with ADR resolving Scheduling overlap)
2. Rate Limiting
3. Streaming
4. Digital Signing
5. Natural Language Understanding

## Generation Roadmap

| Generation | Focus |
|------------|-------|
| **Gen 2 (current)** | Foundation catalog — definitions only |
| **Gen 3** | Consumer implementations for infrastructure capabilities |
| **Gen 4** | Cross-consumer qualification and interoperability |
| **Gen 5** | Automated dependency and overlap detection |

## How to Propose

1. Open an issue or PR with a proposed capability using the template
2. Reference relevant research from this document
3. Identify overlaps and how they will be resolved
4. Assign an owner
