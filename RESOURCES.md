# Resources

## Governing architecture (normative)

| Resource | Authority |
|---|---|
| Architecture instructions | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Site Hosting conceptual design | [Services record](https://github.com/nuxt-layers/architecture/blob/master/docs/services/site-hosting/services-record.md) and [artefact descriptor](https://github.com/nuxt-layers/architecture/blob/master/docs/services/site-hosting/artefact.json) |
| Architectural standards | [Standards](https://github.com/nuxt-layers/architecture/tree/master/docs/standards), especially capability, composition, Nuxt layer, identity and access, security, privacy, engineering and presentation |
| Accepted decisions | [ADRs](https://github.com/nuxt-layers/architecture/tree/master/docs/decisions): 0009, 0010, 0012, 0013, 0014, 0017, 0018, 0019, 0020, 0021, 0022 |
| Declaration schemas | [Capability, infrastructure and toolchain](https://github.com/nuxt-layers/architecture/tree/master/schemas) |
| Infrastructure connection contract | [Infrastructure CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |
| Shared repository resources | [Development Tools shared resources](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
| Toolchain catalogue | [Canonical catalogue](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) and [synchronisation contract](https://github.com/nuxt-layers-test/development-tools/blob/master/CONTRACT.md) |

## Consumed public contracts (normative where published)

- Required: [Clock](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md), [Error Normalisation](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md), [UUID Generator](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md), [Cryptographic](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md).
- Required for management: [Authentication](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md), [Authorisation](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md), [Identity](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md).
- Optional, through ports: [Configuration](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md), [Scheduler](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md), [Audit](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md), [Logging](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md), [Observability](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md), [Message Queue](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md), [Notifications](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md), [Privacy](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md), [Legal Compliance](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md), [Policy](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md), [Workflow](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md), [Help](https://github.com/nuxt-layers/help/blob/master/CONTRACT.md).
- Presentation: [UI](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) and [Theme Manager](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) (semantic presentation theme).

## Consumer contracts (informative)

The provider adapters are checked against [Publisher](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md), [API Gateway](https://github.com/nuxt-layers/api-gateway/blob/master/CONTRACT.md), [Configuration](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md), [Federation](https://github.com/nuxt-layers/federation/blob/master/CONTRACT.md) and [SEO](https://github.com/nuxt-layers/seo/blob/master/CONTRACT.md). A link does not imply that any module is implemented.

## External standards and references

| Resource | Applicability |
|---|---|
| [RFC 1034](https://www.rfc-editor.org/info/rfc1034/), [RFC 1035](https://www.rfc-editor.org/info/rfc1035/), [RFC 2181](https://www.rfc-editor.org/info/rfc2181/) | Normative DNS names, records and lookup behaviour |
| [RFC 5890](https://www.rfc-editor.org/info/rfc5890/), [RFC 5891](https://www.rfc-editor.org/info/rfc5891/), [RFC 5892](https://www.rfc-editor.org/info/rfc5892/) | Normative IDNA2008 label validity |
| [Unicode Technical Standard 46](https://www.unicode.org/reports/tr46/) | Normative hostname input mapping |
| [RFC 6761](https://www.rfc-editor.org/info/rfc6761/) | Normative special-use domain names |
| [RFC 9110](https://www.rfc-editor.org/info/rfc9110/) | Normative HTTP semantics and status codes |
| [RFC 7239](https://www.rfc-editor.org/info/rfc7239/) | Normative forwarding header syntax |
| [RFC 9846](https://www.rfc-editor.org/info/rfc9846/), [RFC 9525](https://www.rfc-editor.org/info/rfc9525/) | Normative TLS and certificate name verification |
| [RFC 8659](https://www.rfc-editor.org/info/rfc8659/) | Normative CAA interpretation for advice |
| [RFC 9562](https://www.rfc-editor.org/info/rfc9562/) | Normative identifier format |
| [RFC 4180](https://www.rfc-editor.org/info/rfc4180/) | Normative CSV export quoting |
| [BCP 47](https://www.rfc-editor.org/info/bcp47) | Normative language tags |
| [OWASP ASVS 5.0.0](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/OWASP_Application_Security_Verification_Standard_5.0.0_en.pdf) | Normative security verification |
| [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Normative AA interface accessibility |
| [ETSI EN 301 549](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/04.01.01_60/en_301549v040101p.pdf) | Accessibility requirements where applicable |
| [Public Suffix List](https://publicsuffix.org/) | Normative data for registrable and public suffix boundaries |
| [tldts](https://github.com/remusao/tldts), [tr46](https://github.com/jsdom/tr46), [Nuxt](https://nuxt.com/docs), [TypeScript](https://www.typescriptlang.org/docs/) | Informative implementation and framework guidance; toolchain versions come from the canonical catalogue |
