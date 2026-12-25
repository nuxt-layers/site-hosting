# Site Hosting public contract

| Item | Value |
|---|---|
| Package | `@nuxt-layers/site-hosting` |
| Capability | `SiteHosting`, platform service; owns hosted sites and their hostnames |
| Contract | `1.0.0-target` (compatibility 1) |
| Package version | `0.1.0-target` |
| Status | Target contract. Not implemented, released or verified; the package cannot yet be installed |

Site Hosting decides which hostname serves which site. People connect a domain, prove they control it and publish it; the application turns a trusted incoming hostname into one site and its owning scope. It holds no content, branding or legal identity, issues no certificates, and edits no DNS records. A resolved site is context, never a permission.

Not provided, and refused explicitly: wildcard custom domains, IP-literal hosts, path-based site mapping, DNS zone or registrar automation, certificate operations, traffic balancing, content delivery and cross-installation name uniqueness.

**Words.** *Must* and *refuses* are mandatory. *Optional* names something a host may leave out, with the behaviour that then applies. External specifications named here are entries in [RESOURCES.md](RESOURCES.md).

## Install

Add the dependency and select the layer once. Framework-independent consumers use `/server` and need no Nuxt.

```json
"@nuxt-layers/site-hosting": "github:nuxt-layers/site-hosting#master"
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['@nuxt-layers/ui', '@nuxt-layers/theme-manager', '@nuxt-layers/site-hosting'],
  // siteHosting: { presentation: false }   // headless: no pages, components or styles
})
```

| Import | Gives | Runs in |
|---|---|---|
| `@nuxt-layers/site-hosting` | Nuxt layer: request handling, HTTP routes, `useSiteHosting`, pages and components | Nuxt |
| `@nuxt-layers/site-hosting/contracts` | All public types, `SITE_HOSTING_ERRORS`, `SITE_HOSTING_PERMISSIONS`, `SITE_HOSTING_SETTINGS`, `LIMITS` and the evidence, diagnostic, measure and notice definitions | Server and browser |
| `@nuxt-layers/site-hosting/server` | `composeSiteHosting`, `useSiteHostingNitro`, provider adapters. No Nuxt import except in `useSiteHostingNitro` | Server |
| `@nuxt-layers/site-hosting/testing` | `createSiteHostingSubstitute` | Tests only |
| `@nuxt-layers/site-hosting/migrations` | `runSiteHostingMigrations(pool, options): Promise<string[]>` | Operator |
| `@nuxt-layers/site-hosting/tailwind.css` | Declares where the presentation classes are; defines no token | Build |

Static resources: `i18n/en-GB.json`, `help/`. Nothing else is importable. Never read the `site_hosting` database schema.

Required packages: Clock, Error Normalisation, UUID Generator and Cryptographic. Management also needs Authentication, Authorisation and Identity providers (see [Host passes](#host-passes)). UI and a semantic theme are needed only for the presentation. Infrastructure needs are in [infrastructure-requirements.json](infrastructure-requirements.json).

```ts
// server/plugins/site-hosting.ts — the one composition call
import { composeSiteHosting, useSiteHostingNitro } from '@nuxt-layers/site-hosting/server'

export default defineNitroPlugin(async (nitro) => {
  const sites = await composeSiteHosting({
    installationId: host.installationId,
    mode: 'managed',
    environment: 'production',
    database: { pool: host.pool, runtimeRole: 'site_hosting_runtime' },
    clock: host.clock,
    resolveCaller: host.authorisationSubjects.resolveCaller,
    decide: host.authorisation.decide,
    scopes: identityScopeSource(host.identity),            // exported adapter
    workloads: host.workloads,
    deployment: host.deployment,                            // hostnames, proxies, resolvers, targets
    maintenance: { trigger: 'host' },
    procedure: 'none',
    constraints: 'none',
  })
  useSiteHostingNitro(nitro, sites)
  host.scheduler.every(sites.tasks)
})
```

`host.*` stands for objects the host already owns. An operator runs the migrations first with a migration credential; composition never migrates.

A consumer that only resolves hostnames uses:

```ts
const found = event.context.siteHosting            // set by the layer's request handling
if (found?.outcome === 'resolved') render(found.siteId, found.scope, found.bindingRevision)
```

## Settings

There are no secrets and no environment variables of Site Hosting's own. Values come, in order, from Configuration (when bound), then the composition's `values`, then the default. `SITE_HOSTING_SETTINGS` is the declaration list to give Configuration's `catalogue`; every key has owner `site-hosting`, visibility `server` and version 1. *T* means a tenant may only make the value stricter: `false` rather than `true`, or a smaller number.

| Key (`site-hosting.`) | Type | Default; range | Scope |
|---|---|---|---|
| `domains-custom-enabled` | boolean | `true` | platform, T |
| `domains-personal-enabled` | boolean | `false` | platform |
| `proof-http-enabled` | boolean | `false` | platform |
| `proof-claim-expiry-days` | integer | 7; 1–30 | platform, T |
| `proof-recheck-hours` | integer | 24; 1–168 | platform, T |
| `proof-grace-hours` | integer | 72; 1–168 | platform, T |
| `proof-maximum-age-days` | integer | 30; 8–30, longer than the recheck interval | platform, T |
| `contest-window-hours` | integer | 72; 24–336 | platform |
| `platform-quarantine-days` | integer | 90; 30–365 | platform |
| `limits-sites-per-scope` | integer | 10; 1–1,000 | platform, T |
| `limits-domains-per-scope` | integer | 50; 1–1,000 | platform, T |
| `limits-pending-per-scope` | integer | 10; 1–500 | platform, T |
| `limits-claims-per-day` | integer | 20; 1–500 | platform, T |
| `history-retention-days` | integer | 400; 30–2,555; holds override | platform |

Values are captured when an operation starts. A shorter period or lower limit applies to later work and never deletes a binding. An invalid selected value refuses the affected changes with `not-configured`; it never falls back to a weaker value.

Deployment values are set only in `deployment` ([Host passes](#deployment-declaration)), never by a tenant: `refreshSeconds` (5; 1–15), `outageGraceSeconds` (300; 0–900), `specialUseSuffixes` (empty; refused when `environment` is `production`) and `sharedRegistrableDomain` (`false`).

Nuxt options under `siteHosting`: `presentation` (`true`), `paths.base` (`/site-hosting`), `requestHandling.enabled` (`true`), `requestHandling.exemptPaths` (empty; exact paths served without resolution, such as a private health probe) and `signIn` (`/sign-in`).

## Host passes

```ts
import type { SiteHostingOptions } from '@nuxt-layers/site-hosting/contracts'

export interface SiteHostingOptions {
  installationId: string
  mode: 'managed' | 'resolution-only'
  environment: 'production' | 'development'
  database: { pool: PgPoolLike; runtimeRole: string }   // PostgreSQL 18; owner schema `site_hosting`
  clock: { now(): Instant }                             // Clock
  deployment: DeploymentDeclaration

  // required when mode is 'managed'
  resolveCaller?: (event: unknown) => Promise<SiteHostingCaller | null>            // Authentication assertion
  decide?: (caller: SiteHostingCaller, action: SiteHostingPermission, resource: SiteHostingResource)
    => Promise<{ allowed: boolean; reason: string; requirement?: AssuranceRequirement }>   // Authorisation
  scopes?: ScopeSource                                                             // Identity
  workloads?: { verify(context: unknown, operation: WorkloadOperation): Promise<{ workloadId: string; validUntil: Instant } | null> }
  maintenance?: { trigger: 'scheduler' | 'host' | 'none' }   // 'none' refuses new activations
  procedure?: ProcedurePort | 'none'                    // Policy and Workflow; 'none' asserts no binding rule
  constraints?: ConstraintPort | 'none'                 // Privacy and Legal Compliance; same meaning

  // optional
  values?: Partial<SiteHostingValues>
  settings?: (input: { tenantId?: string }) => Promise<{ values: Partial<SiteHostingValues>; revision: string }>
  evidence?: { capture(assertion: EvidenceAssertion): Promise<'confirmed' | 'pending' | 'rejected' | 'unknown' | 'unavailable'> }
  events?: { handoff(event: SiteHostingEvent): Promise<'accepted' | 'refused' | 'unknown'> }
  notices?: { request(notice: NoticeRequest): Promise<'accepted' | 'refused' | 'unknown'> }
  diagnostics?: { record(entry: DiagnosticEntry): void }     // must not block or throw
  signals?: { record(signal: { name: string; value: number; attributes: Record<string, string> }): void }
}

export interface PgPoolLike { query(text: string, values?: readonly unknown[]): Promise<unknown>; connect(): Promise<unknown> }
export interface AssuranceRequirement { minimumLevel?: 'aal1' | 'aal2'; phishingResistant?: boolean; maxAuthenticationAgeSeconds?: number }
```

The remaining port and value types are:

```ts
export type SiteHostingPermission = `site-hosting.${'sites:view' | 'sites:manage' | 'domains:view' | 'domains:manage'
  | 'domains:publish' | 'domains:transfer' | 'data:export' | 'reports:view' | 'platform-domains:manage'
  | 'name-rules:manage' | 'holds:manage' | 'operations:view' | 'operations:manage'}`
export type WorkloadOperation = 'declareInstallationHosting' | 'getDesiredRoutes' | 'reportRouteObservation'
  | 'checkCertificateEligibility' | 'readSiteOrigins' | 'checkHostnameEligibility' | 'applyScopeLifecycle'
  | 'runDueWork' | 'relay' | 'applyDisposition'
export interface ProcedurePort {
  check(input: { action: SiteHostingPermission; operation: string; scope: SiteScope; recordId: string
    revision: Revision; commandId: Uuid; inputDigest: string; approvalReference?: string }): Promise<'not-required' | 'complete' | 'pending' | 'unknown'>
}
export interface ConstraintPort {
  check(input: { operation: string; scope: SiteScope; recordId: string; commandId?: Uuid }): Promise<'permitted' | 'refused' | 'unknown'>
}
export type SiteHostingValues = {
  'domains-custom-enabled': boolean; 'domains-personal-enabled': boolean; 'proof-http-enabled': boolean
  'proof-claim-expiry-days': number; 'proof-recheck-hours': number; 'proof-grace-hours': number
  'proof-maximum-age-days': number; 'contest-window-hours': number; 'platform-quarantine-days': number
  'limits-sites-per-scope': number; 'limits-domains-per-scope': number; 'limits-pending-per-scope': number
  'limits-claims-per-day': number; 'history-retention-days': number
}
export type Ready = 'ready' | 'degraded' | 'unavailable'
export type Category = 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict' | 'throttled'
  | 'unavailable' | 'internal' | 'unclassified'
```

`ProcedurePort` answers only for the exact command: `complete` proceeds, `pending` and `unknown` refuse with `procedure-required`; it is consulted for `domains:publish`, `domains:transfer`, platform domain, name rule and hold changes. `ConstraintPort` is consulted before activation, release, transfer, export and disposition; `refused` gives `held`, `unknown` gives `dependency-unavailable`. `SiteHostingService` is the interface formed by the methods in [Operations](#operations); `Catalogue` is Error Normalisation's type.

`composeSiteHosting` rejects with `SiteHostingCompositionError { code: 'not-configured' | 'dependency-unavailable'; problems: readonly string[] }` and leaves nothing composed when a required port is missing, the schema is incompatible, the database role can bypass row security, a declaration is invalid, or installation hostnames are duplicated or invalid. It never falls back to memory.

| Port | Provider | If it throws, times out (5 s) or answers badly |
|---|---|---|
| `database` | Infrastructure | Changes refused; resolution follows the outage grace |
| `clock` | Clock | Changes refused; resolution continues within snapshot bounds on monotonic elapsed time |
| `resolveCaller`, `decide` | Authentication, Authorisation | Management refused; existing bindings keep resolving |
| `scopes` | Identity | Changes refused; existing bindings keep resolving |
| `procedure`, `constraints` | Policy, Workflow; Privacy, Legal Compliance | The affected action is refused |
| `settings` | Configuration | Affected changes refused with `not-configured` |
| `evidence` | Audit | Source evidence kept for later delivery; transfers and adjudication refused |
| `events`, `notices` | Message Queue, Notifications | The outbox is kept and queries remain authoritative |
| `diagnostics`, `signals` | Logging, Observability | No change to any outcome |

In `resolution-only` mode the service resolves and reads origins from the shared store, makes no IAM call and refuses every management operation with `not-configured`.

### Caller, resource and scope

`SiteHostingCaller` is the caller assertion the access owner issued. Site Hosting passes it back to `decide` unchanged and reads only these fields. A caller never comes from request input.

```ts
export interface SiteHostingCaller {
  kind: 'person' | 'service' | 'break-glass' | 'guest' | 'public'
  principalId?: string                     // opaque; recorded as the actor
  assurance?: { level: 'aal1' | 'aal2' | null; phishingResistant: boolean }
  authenticatedAt?: Instant
}
export type AccessScope =
  | { installationId: string; domain: 2; kind: 'installation' }
  | { installationId: string; domain: 3; kind: 'tenant'; tenantId: string; groupId: string }
export interface SiteHostingResource {     // an Authorisation ResourceDescriptor
  owner: 'site-hosting'
  type: string                             // the permission before ':', e.g. 'site-hosting.domains'
  id: string                               // record ID, or the owning groupId or installationId for a collection
  scope: AccessScope                       // from the stored record, never from the request
  revision: string; asOf: Instant; validUntil: Instant
  facts: Readonly<Record<string, string | number | boolean | null>>
  publicEligible: false; guestEligible: false; prohibited: boolean
}
```

`break-glass`, `guest` and `public` callers receive no management permission.

### Identity scope source

```ts
export type ScopeStanding = 'active' | 'suspended' | 'closed' | 'moved' | 'unknown'
export interface ScopeSource {
  describe(groupId: string): Promise<{ groupId: string; tenantId?: string; kind: 'organisational' | 'personal';
    personalPrincipalId: string | null } | null>
  standing(scope: SiteScope): Promise<{ standing: ScopeStanding; revision: string; observedAt: Instant }>
}
```

`identityScopeSource({ directory, standing })`, exported by `/server`, builds this from the query objects Identity's `getIdentityDirectoryQuery` and `getIdentityStandingQuery` return. `identityLifecycleInput(event)`, also exported, turns an Identity event into `applyScopeLifecycle` input, or `null` for an event that changes nothing here. A `null` or failed Identity answer is `unknown`, which changes nothing.

| Identity fact | Standing | Effect |
|---|---|---|
| Group or tenant active or restored; identity reinstated; group orphaned | `active` | Lifts `scope-suspended` |
| Tenant restricted; group restricted or archived; personal identity suspended | `suspended` | Places `scope-suspended` |
| Tenant closed; group deleted; personal identity closed or retired | `closed` | Stops resolution at once, releases the names, archives the sites |
| Group or personal identity moved to another tenant | `moved` | Places `scope-suspended` until the sites are transferred |

A paused identity and a pending closure change nothing. Events can be lost, so due work also reconciles the standing of every scope with a resolving name at least every 15 minutes.

### Deployment declaration

```ts
export interface DeploymentDeclaration {
  routeProfiles: readonly string[]                 // 1–20 tokens, ^[a-z][a-z0-9-]{0,39}$
  installationSites: readonly { siteId: Uuid; label: string; routeProfile: string }[]
  installationHostnames: readonly { hostname: string; siteId: Uuid; primary?: boolean; aliasBehaviour?: 'redirect' | 'serve' }[]
  ingressTargets: { ipv4?: readonly string[]; ipv6?: readonly string[]; cname?: string }
  trustedProxies: readonly string[]                // CIDR ranges; empty trusts no forwarding header
  resolvers: readonly { address: string; port?: number }[]   // validating resolvers
  certificateIssuers: readonly string[]            // CAA issuer domain names
  routeProviderId: string                          // the only accepted observation source
  allCookiesHostOnly?: boolean                     // required with sharedRegistrableDomain
  sharedRegistrableDomain?: boolean
  specialUseSuffixes?: readonly string[]
  refreshSeconds?: number
  outageGraceSeconds?: number
}
```

The declaration is the only source of installation hostnames. A hostname removed from it is released at the next start; installation names cannot be changed through any interface.

### Obligations of the host

- Run the request pipeline through `deriveAuthority` and `resolveHost` (the layer does this); never interpret forwarding headers itself.
- Carry the resolved scope with the request, treat it as a restriction on any signed-in context and refuse a mismatch. Management requests on a tenant's hostname act only in that tenant; installation hostnames allow any authorised scope.
- Include `siteId` and `bindingRevision` in every cache key built from a resolution.
- Build absolute addresses only from a resolved `canonicalOrigin` or `SiteOrigins`, never from a request header.
- Present public error pages; Site Hosting supplies only the outcome and a neutral message key.
- Keep any certificate-eligibility HTTP adapter on a private listener.
- Start a trigger that runs `tasks` at least once a minute, unless `trigger` is `none`.
- Render an `actorRef` as a person's name only through an authorised Profile projection.

## Client and server functions

### Composition result

```ts
export declare function composeSiteHosting(options: SiteHostingOptions): Promise<SiteHostingBinding>
export interface SiteHostingBinding {
  service: SiteHostingService
  deriveAuthority(facts: RequestFacts): AuthorityResult          // synchronous, pure
  resolveHost(authority: string): Resolution                     // synchronous, snapshot only
  readSiteOrigins(context: unknown, input: { siteId: Uuid }): Promise<QueryResult<SiteOrigins>>
  checkHostnameEligibility(context: unknown, input: { name: string; scope: ScopeSelector }): Promise<QueryResult<Eligibility>>
  declareInstallationHosting(declaration: DeploymentDeclaration): Promise<void>   // called by composition; rejects to refuse start
  routes: RouteProviderPort
  applyScopeLifecycle(context: unknown, input: ScopeLifecycleInput): Promise<QueryResult<{ status: 'applied' | 'duplicate' | 'stale' }>>
  applyDisposition(context: unknown, input: DispositionInput): Promise<QueryResult<DispositionOutcome>>
  tasks: readonly { name: 'site-hosting.due-work'; every: 60; run(context: unknown, input?: DueWorkInput): Promise<DueWorkResult> }[]
  relay(context: unknown, limit?: number): Promise<{ delivered: number; pending: number }>
  readiness(): { resolution: Ready; management: Ready }
  close(): Promise<void>                                         // stops due work and releases leases
}
export declare function useSiteHostingNitro(nitro: unknown, binding: SiteHostingBinding): void
```

`useSiteHostingNitro` registers request handling and the HTTP routes. Every `context` argument is verified by `workloads.verify` for that exact operation; an unverified or expired context is `access-denied`. None of these operations has a browser route.

### Common types

```ts
export type Uuid = string          // canonical lower-case UUID; new ones are version 7
export type Instant = string       // UTC, e.g. 2026-11-05T14:30:00.000Z
export type Hostname = string      // canonical: lower-case A-labels, no port or trailing dot
export type Revision = number      // positive integer
export type SiteScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'organisational' | 'personal'; tenantId?: string; groupId: string }
export type ScopeSelector = { kind: 'installation' } | { kind: 'organisational' | 'personal'; groupId: string }
export type SiteState = 'active' | 'paused' | 'archived'
export type ClaimState = 'pending-proof' | 'verified' | 'activating' | 'active' | 'contested' | 'withdrawing' | 'released' | 'expired'
export type HoldReason = 'owner-paused' | 'proof-lost' | 'proof-stale' | 'scope-suspended' | 'installation-hold' | 'recovery'
export type DomainStatus = 'blocked' | 'stopped' | 'paused' | 'contested' | 'live-attention' | 'live'
  | 'publishing' | 'ready' | 'waiting' | 'removing' | 'released' | 'expired'
export type DomainAction = 'check' | 'renew-challenge' | 'cancel' | 'configure' | 'activate' | 'pause' | 'resume'
  | 'move' | 'make-primary' | 'release' | 'offer-transfer' | 'cancel-transfer'
export type Readiness = Record<'proof' | 'pointing' | 'route' | 'certificate', ReadinessFacet>
export interface ReadinessFacet {
  state: 'ready' | 'pending' | 'failed' | 'unknown'
  observedAt: Instant | null
  source: 'dns' | 'http' | 'platform' | 'declaration' | 'route-provider' | null
  desiredRevision?: Revision; appliedRevision?: Revision | null     // route only
  expiresAt?: Instant                                               // certificate only
}

export interface Site {
  siteId: Uuid; scope: SiteScope; label: string; routeProfile: string; state: SiteState
  primaryClaimId: Uuid | null; createdBy: string; createdAt: Instant; updatedAt: Instant; revision: Revision
}
export type SiteSummary = Site & { primaryHostname: Hostname | null; nameCount: number; mostUrgent: DomainStatus | null }
export type SiteDetail = SiteSummary & { domains: readonly Domain[] }

export interface Domain {
  claimId: Uuid; siteId: Uuid; scope: SiteScope
  hostname: Hostname; unicodeName: string; mixedScript: boolean
  kind: 'custom' | 'platform' | 'installation'
  state: ClaimState; holds: readonly HoldReason[]; status: DomainStatus; degraded: boolean
  method: 'dns' | 'http' | null
  isPrimary: boolean; aliasBehaviour: 'redirect' | 'serve'; autoActivate: boolean
  expiresAt: Instant | null; verifiedAt: Instant | null; nextCheckAt: Instant | null
  graceEndsAt: Instant | null; contestDeadline: Instant | null
  lastCheck: Check | null; readiness: Readiness; actions: readonly DomainAction[]
  createdAt: Instant; updatedAt: Instant; revision: Revision
}
export interface Check {
  claimId: Uuid; claimRevision: Revision; method: 'dns' | 'http'
  result: 'matched' | 'not-found' | 'mismatch' | 'indeterminate'
  reason: 'value-present' | 'name-missing' | 'value-differs' | 'timeout' | 'server-failure' | 'dnssec-failed'
    | 'resolver-unreachable' | 'contradictory' | 'blocked-target' | 'bad-status' | 'tls-failed' | 'response-too-large'
  observedAt: Instant; resolverRef: string | null; ttlSeconds?: number
  advice: { pointing: 'matches' | 'differs' | 'unknown'; caa: 'permits' | 'blocks' | 'unknown' }
}
export interface SetupInstructions {
  claimId: Uuid; method: 'dns' | 'http'; expiresAt: Instant | null
  records: readonly { purpose: 'proof' | 'pointing' | 'certificate'; type: 'TXT' | 'A' | 'AAAA' | 'CNAME' | 'CAA' | 'HTTPS-FILE'
    name: string; relativeName: string; value: string; required: boolean }[]
}
export interface SiteOrigins {
  siteId: Uuid; scope: SiteScope; revision: Revision; asOf: Instant
  primary: string | null                                             // 'https://host'
  aliases: readonly { origin: string; behaviour: 'redirect' | 'serve' }[]
  withdrawn: readonly { origin: string; withdrawnAt: Instant }[]     // newest first, at most 200
  withdrawnTruncated: boolean
}
export interface Eligibility { hostname: Hostname; unicodeName: string; valid: boolean; rule?: HostnameRule; heldByScope: boolean }
export type HostnameRule = 'not-a-hostname' | 'invalid-idna' | 'length' | 'label-length' | 'ip-literal' | 'single-label'
  | 'wildcard' | 'underscore' | 'public-suffix' | 'special-use' | 'reserved' | 'blocked' | 'installation-host' | 'under-platform-domain'
export interface PlatformDomain {
  baseName: Hostname; audience: readonly ('organisational' | 'personal')[]; enabled: boolean
  labelRules: { minLength: number; maxLength: number }              // within 3–63, letters, digits and hyphens
  revision: Revision
}
export interface NameRule { name: Hostname; match: 'exact' | 'subtree'; effect: 'reserved' | 'blocked'; reasonCode: string; revision: Revision }
export interface TransferOffer {
  offerId: Uuid; claimId: Uuid; direction: 'handing-over' | 'receiving'; hostname: Hostname
  state: 'open' | 'redeemed' | 'completed' | 'cancelled' | 'expired'; expiresAt: Instant; revision: Revision
}
export interface Contest {
  contestId: Uuid; hostname: Hostname; claims: readonly { claimId: Uuid; scope: SiteScope; state: ClaimState }[]
  state: 'open' | 'resolved' | 'expired'; deadline: Instant | null; decision: { decidedAt: Instant; evidenceRef: string } | null
  revision: Revision
}
export interface Hold {
  holdId: Uuid; target: { hostname: Hostname } | { claimId: Uuid } | { siteId: Uuid }
  reasonCode: string; evidenceRef: string; reviewDue: Instant; revision: Revision
}
export interface HistoryEntry {
  claimId: Uuid; hostname: Hostname; siteId: Uuid; actorRef: string | null
  action: string; reasonCode: string | null; revision: Revision; occurredAt: Instant
}
```

`reasonCode` matches `^[a-z][a-z0-9]*(-[a-z0-9]+)*$` (at most 64); `evidenceRef` and `actorRef` are opaque, at most 128 characters. A site `label` is 1–80 characters after trimming, without control characters, unique among a scope's non-archived sites.

### Commands, queries and results

```ts
export interface CommandBase { commandId: Uuid; approvalReference?: string }   // commandId is caller-generated
export type Versioned = CommandBase & { expectedRevision: Revision }  // revision of the record being changed
export type CommandResult<T> =
  | { commandId: Uuid; outcome: 'committed' | 'unchanged'; record: T }
  | { commandId: Uuid; outcome: 'refused' | 'conflict'; error: SiteHostingError }
  | { commandId: Uuid; outcome: 'uncertain'; error: SiteHostingError }
export type QueryResult<T> = { ok: true; value: T } | { ok: false; error: SiteHostingError }
export interface PageRequest { cursor?: string; limit?: number }      // default 50, at most 200
export interface Page<T> { items: readonly T[]; cursor: string | null; asOf: Instant; completeness: 'complete' | 'partial' }
export interface DomainFilter {
  scope: ScopeSelector; siteId?: Uuid; state?: ClaimState; status?: DomainStatus; hold?: HoldReason
  kind?: Domain['kind']; readiness?: { facet: keyof Readiness; state: ReadinessFacet['state'] }
  hostname?: string; match?: 'exact' | 'prefix'; sort?: 'urgency' | 'hostname' | 'state' | 'changed'
}
```

`urgency` is the default order: the `DomainStatus` union order above. Every order breaks ties by identifier. Cursors are opaque, bound to the caller, scope and filter, and expire after five minutes.

- Operations never throw for an expected failure; they return `error`.
- The same `commandId` with identical input returns the original result and has one effect; with different input it is `command-conflict`. Results are kept for at least 30 days.
- A replayed result never repeats a one-time transfer code.
- A stale `expectedRevision` is `conflict` with `revision-conflict`; nothing changes.
- After `uncertain`, call `getCommandResult`. Never resend under a new `commandId` first.
- A committed change updates the record, history, routing generation and outbox in one transaction. External calls are never made inside it.
- `signal` and `deadline` cancel waiting only. They do not undo a commitment.

### Operations

HTTP base `/api/site-hosting`. Permissions have the prefix `site-hosting.`. Every method is `(caller, input, options?: { signal?: AbortSignal; deadline?: Instant }) => Promise<…>` and authorises against the stored record. In the table `Q<T>` is `QueryResult<T>`, `C<T>` is `CommandResult<T>`, `V` is `Versioned` and `B` is `CommandBase`.

| `SiteHostingService` method | HTTP | Permission | Input → result |
|---|---|---|---|
| `createSite` | `POST /sites` | `sites:manage` | `B & {scope, label, routeProfile}` → `C<Site>` |
| `listSites` | `GET /sites` | `sites:view` | `PageRequest & {scope, state?}` → `Q<Page<SiteSummary>>` |
| `getSite` | `GET /sites/:siteId` | `sites:view` | `{siteId}` → `Q<SiteDetail>` |
| `updateSite` | `PATCH /sites/:siteId` | `sites:manage`; a profile change also `domains:publish` | `V & {siteId, label?, routeProfile?}` → `C<Site>` |
| `pauseSite`, `resumeSite` | `POST /sites/:siteId/pause`, `/resume` | `domains:publish` | `V & {siteId}` → `C<Site>` |
| `archiveSite` | `POST /sites/:siteId/archive` | `domains:publish` | `V & {siteId}` → `C<Site>` |
| `getSiteOrigins` | `GET /sites/:siteId/origins` | `sites:view` | `{siteId}` → `Q<SiteOrigins>` |
| `setPrimaryDomain` | `PUT /sites/:siteId/primary` | `domains:publish` | `V & {siteId, claimId}` → `C<Site>` |
| `validateHostname` | `POST /hostnames/validate` | `domains:manage` | `{scope, name}` → `Q<{hostname, unicodeName, mixedScript}>` or the rule refusal |
| `claimDomain` | `POST /domains` | `domains:manage`; `autoActivate` also `domains:publish` | `B & {siteId, name, method?, autoActivate?}` → `C<{domain, instructions}>` |
| `listPlatformDomains` | `GET /platform-domains` | `domains:manage` | `{scope}` → `Q<readonly PlatformDomain[]>` |
| `allocatePlatformName` | `POST /platform-names` | `domains:manage`; `autoActivate` also `domains:publish` | `B & {siteId, baseName, label, autoActivate?}` → `C<Domain>` |
| `listDomains` | `GET /domains` | `domains:view` | `PageRequest & DomainFilter` → `Q<Page<Domain> & {counts: Partial<Record<DomainStatus, number>>}>` |
| `getDomain` | `GET /domains/:claimId` | `domains:view` | `{claimId}` → `Q<Domain>` |
| `getSetupInstructions` | `GET /domains/:claimId/setup` | `domains:manage` | `{claimId}` → `Q<SetupInstructions>` |
| `renewChallenge` | `POST /domains/:claimId/challenge` | `domains:manage` | `V & {claimId}` → `C<{domain, instructions}>` |
| `checkDomain` | `POST /domains/:claimId/check` | `domains:manage` | `B & {claimId}` → `C<{check, domain}>` |
| `cancelClaim` | `POST /domains/:claimId/cancel` | `domains:manage` | `V & {claimId}` → `C<Domain>` |
| `updateDomain` | `PATCH /domains/:claimId` | `domains:manage`; `autoActivate` also `domains:publish` | `V & {claimId, aliasBehaviour?, autoActivate?}` → `C<Domain>` |
| `activateDomain` | `POST /domains/:claimId/activate` | `domains:publish` | `V & {claimId}` → `C<Domain>` |
| `pauseDomain`, `resumeDomain` | `POST /domains/:claimId/pause`, `/resume` | `domains:publish` | `V & {claimId}` → `C<Domain>` |
| `moveDomain` | `POST /domains/:claimId/move` | `domains:publish` | `V & {claimId, targetSiteId, newPrimary?}` → `C<Domain>` |
| `releaseDomain` | `POST /domains/:claimId/release` | `domains:publish` | `V & {claimId, confirmHostname, newPrimary?}` → `C<Domain>` |
| `listDomainHistory` | `GET /domains/:claimId/history` | `domains:view` | `PageRequest & {claimId}` → `Q<Page<HistoryEntry>>` |
| `offerTransfer` | `POST /domains/:claimId/transfer` | `domains:transfer` | `V & {claimId}` → `C<{offer, code?}>` |
| `cancelTransfer` | `DELETE /domains/:claimId/transfer` | `domains:transfer` | `V & {claimId}` → `C<TransferOffer>`; either party |
| `redeemTransfer` | `POST /transfers/redeem` | `domains:transfer` | `B & {code, targetSiteId, autoActivate?}` → `C<{domain, instructions}>` |
| `listTransfers` | `GET /transfers` | `domains:transfer` | `PageRequest & {scope}` → `Q<Page<TransferOffer>>` |
| `getCommandResult` | `GET /commands/:commandId` | Original caller, or the view permission for the record | `{commandId}` → `Q<CommandResult<unknown>>` |
| `importDomains` | `POST /imports` | `domains:manage` | `B & {siteId, names, preview}` → `C<{results: {name, claimId?, error?}[]}>` |
| `exportDomains` | `POST /exports` | `data:export` | `{scope, format: 'json' \| 'csv', siteId?, includeHistory?}` → `Q<HostingExport>` |
| `getHostingSummary` | `GET /reports/summary` | `reports:view` | `{scope, from, until, siteId?, kind?}` → `Q<HostingSummary>` |
| `listPlatformDomainPolicy` | `GET /installation/platform-domains` | `platform-domains:manage` | `PageRequest` → `Q<Page<PlatformDomain & {allocated: number}>>` |
| `savePlatformDomain` | `PUT /installation/platform-domains/:baseName` | `platform-domains:manage` | `B & {baseName, audience, enabled, labelRules, expectedRevision?}` → `C<PlatformDomain>` |
| `listNameRules` | `GET /installation/name-rules` | `name-rules:manage` | `PageRequest` → `Q<Page<NameRule>>` |
| `saveNameRule`, `removeNameRule` | `PUT`, `DELETE /installation/name-rules/:name` | `name-rules:manage` | `B & NameRule fields, expectedRevision?` → `C<{rule, affected: number}>` |
| `findHostname` | `GET /installation/hostnames` | `holds:manage` | `{name, reasonCode}` → `Q<{claims: {claimId, state, holds, scope}[]}>` |
| `listHolds` | `GET /installation/holds` | `holds:manage` | `PageRequest & {hostname?}` → `Q<Page<Hold>>` |
| `placeHold`, `liftHold` | `POST /installation/holds`, `DELETE /installation/holds/:holdId` | `holds:manage` | `B & {target, reasonCode, evidenceRef, reviewDue}`; `V & {holdId}` → `C<Hold>` |
| `listContests` | `GET /installation/contests` | `holds:manage` | `PageRequest & {state?}` → `Q<Page<Contest>>` |
| `adjudicateContest` | `POST /installation/contests/:contestId/decision` | `holds:manage` | `V & {contestId, decisions: {claimId, action: 'hold' \| 'release'}[], evidenceRef}` → `C<Contest>` |
| `getHealth` | `GET /health` | `operations:view` | → `Q<Health>` |
| `listOperationalIssues` | `GET /operations/issues` | `operations:view` | `PageRequest & {kind?}` → `Q<Page<OperationalIssue>>` |
| `requestReconciliation` | `POST /operations/reconcile` | `operations:manage` | `B & {target: {hostname} \| {claimId} \| {plan: true}}` → `C<{workRef: string}>` |

`method` defaults to `dns`; `http` needs `proof-http-enabled`. `newPrimary` is a `claimId` or `null` (none), and is required when the name is the site's primary. `claimDomain` for a name the scope already claims returns that claim as `unchanged`. `importDomains` creates at most 500 pending claims, never imports proof, and each name stands alone; with `preview: true` nothing changes.

```ts
export interface HostingExport {
  format: 'json' | 'csv'; schemaVersion: 1; scope: SiteScope; asOf: Instant; completeness: 'complete' | 'partial'
  limitations: readonly string[]; content: string     // tokens and codes are never included
}
export interface HostingSummary {
  scope: SiteScope | { installationId: string; kind: 'aggregate' }; from: Instant; until: Instant; asOf: Instant
  completeness: 'complete' | 'partial' | 'unknown'
  sites: Partial<Record<SiteState, number>>; names: Partial<Record<ClaimState, number>>; holds: Partial<Record<HoldReason, number>>
  claimToVerifiedSeconds: { median: number | null; p95: number | null }
  claimToActiveSeconds: { median: number | null; p95: number | null }
  namesByKind: Partial<Record<Domain['kind'], number>>
  checks: Partial<Record<Check['result'], number>>; checkReasons: Partial<Record<Check['reason'], number>>
  degraded: number; overdue: number
}
export interface Health {
  asOf: Instant; resolution: Ready; management: Ready
  dependencies: readonly { name: string; state: Ready | 'not-selected'; observedAt: Instant | null }[]
  backlog: { dueWork: number; outbox: number; oldestAt: Instant | null }
  snapshot: { generation: number; refreshedAt: Instant | null; stale: boolean }
  routeProvider: { lastObservationAt: Instant | null }
}
export interface OperationalIssue {
  kind: 'route-degraded' | 'route-overdue' | 'certificate-attention' | 'work-overdue' | 'uncertain'
  claimId: Uuid | null; hostname: Hostname | null; since: Instant    // no labels or people
}
```

CSV cells that could be read as formulae are prefixed with an apostrophe.

### HTTP encoding

Bodies are the method input without path parameters, as strict JSON; unknown fields are refused. `GET` inputs are query parameters. State-changing requests need `Content-Type: application/json` and an `Origin` equal to the request's verified origin. Management responses carry `Cache-Control: no-store`. Bodies are at most 64 KiB, imports 1 MiB.

| Answer | Status and body |
|---|---|
| Query | 200, the value |
| `committed`, `unchanged` | 200, or 201 when `createSite`, `claimDomain`, `allocatePlatformName`, `offerTransfer` or `redeemTransfer` creates; the `CommandResult` |
| `uncertain` | 202, the `CommandResult` |
| Failure | `{ commandId?, outcome?, error }`; status by category: `invalid` 400, `unauthenticated` 401, `forbidden` 403, `not_found` 404, `conflict` 409, `throttled` 429 with `Retry-After`, `unavailable` 503, `internal` and `unclassified` 500 |

In the browser `useSiteHosting()` returns a typed client with the same method names, without the `caller` argument, returning the same result types.

### Trusted resolution

```ts
export interface RequestFacts {
  peerAddress: string; scheme: 'http' | 'https'
  host: readonly string[]                         // every Host or :authority value received
  forwarded?: readonly string[]; xForwardedHost?: readonly string[]; xForwardedProto?: readonly string[]; xForwardedFor?: readonly string[]
}
export type AuthorityResult = { status: 'trusted'; authority: Hostname; scheme: 'http' | 'https' } | { status: 'untrusted' | 'invalid' }
export type Resolution =
  | { outcome: 'resolved'; scope: SiteScope; siteId: Uuid; claimId: Uuid; hostname: Hostname; kind: Domain['kind']
      routeProfile: string; canonicalOrigin: string; bindingRevision: Revision
      freshness: { state: 'current' | 'stale'; asOf: Instant }
      redirect?: { origin: string; status: 308 } }          // append the request's path and query
  | { outcome: 'unknown' | 'suspended' | 'untrusted' | 'invalid' | 'unavailable' }
```

Forwarding values are honoured only when the peer is in `trustedProxies`, walking the chain from the nearest hop. Conflicting, repeated or malformed values are `untrusted`. A port is accepted and removed. From an untrusted peer they are ignored.

| Outcome | When | Default handling |
|---|---|---|
| `resolved` | An `active` claim with no hold on an active site; or a declared installation hostname | Continue, or redirect |
| `unknown` | No resolving binding: pending, released and never-claimed names are indistinguishable | 421 |
| `suspended` | Held or paused; no reason given | 404 |
| `untrusted`, `invalid` | The authority cannot be trusted or parsed | 400 |
| `unavailable` | No usable snapshot | 503 |

There is never a default site. Resolution makes no session, IAM, DNS or per-request database call. Instances check for a new routing generation at least every `refreshSeconds`; a hold or withdrawal is effective on every healthy instance within 30 seconds. If the store is unreachable the last snapshot is served as `stale` for at most `outageGraceSeconds`, then `unavailable`. `canonicalOrigin` is the `https` origin to build addresses from: the primary's while it can serve, otherwise the requested name's. `redirect` is present only for a redirecting alias while the primary can serve.

### Route provider port

```ts
export interface RouteEntry { hostname: Hostname; siteId: Uuid; scopeRef: string; routeProfile: string
  claimRevision: Revision; desired: 'present' | 'absent'; generation: number }
export interface RouteObservation { hostname: Hostname; revisionApplied: Revision
  certificate: { state: 'valid' | 'pending' | 'expired' | 'failed'; identity: string | null; names: readonly string[]; expiresAt: Instant | null }
  observedAt: Instant; providerId: string }
export interface RouteProviderPort {
  getDesiredRoutes(context: unknown, input: { afterGeneration?: number; cursor?: string; limit?: number }):
    Promise<QueryResult<{ schemaVersion: 1; generation: number; full: boolean; entries: readonly RouteEntry[]; cursor: string | null }>>
  reportRouteObservation(context: unknown, observation: RouteObservation):
    Promise<QueryResult<{ status: 'applied' | 'duplicate' | 'stale' | 'refused' }>>
  checkCertificateEligibility(context: unknown, input: { hostname: string }): Promise<'eligible' | 'ineligible' | 'unknown'>
}
```

The provider may be automated or an operator-run workload. `scopeRef` is opaque. Only the declared `routeProviderId` is accepted. A claim becomes `active` only when an observation confirms that claim revision and a currently valid certificate naming the exact hostname. Omitting `afterGeneration` returns the full plan. Certificate eligibility is `eligible` only for a desired `present` route.

### Lifecycle and disposition inputs

```ts
export interface ScopeLifecycleInput { eventId: Uuid; sourceRevision: string; scope: SiteScope; standing: Exclude<ScopeStanding, 'unknown'>; occurredAt: Instant }
export interface DueWorkInput { runId: Uuid; limit?: number; deadline?: Instant }
export interface DueWorkResult { processed: number; remaining: number; failures: number }
export interface DispositionInput { instructionRef: string; subject: { principalId: string } | { tenantId: string }; action: 'erase' | 'minimise' | 'export' }
export interface DispositionOutcome {
  categories: readonly { category: 'sites' | 'claims' | 'history' | 'commands'; removed: number; retained: number; held: number; reasonCode?: string }[]
}
```

### Provider adapters

`/server` exports these so that a host writes no business adapter. Each passes on failure and decides nothing.

| Adapter | Satisfies | Mapping |
|---|---|---|
| `publisherSitePorts(binding, context)` | Publisher `resolveSite`, `resolveScope` | `siteId` of a resolved request, else `null`. Scope `{installationId, tenantId, ownerGroupId: groupId, siteId}`; `null` for installation sites or without a tenant |
| `apiGatewaySite(binding)` | API Gateway `site` | `resolved` → `bound` with `tenantId` or `null` and `bindingRevision` as `revision`; `suspended` → `withdrawn`; `unavailable` → `unavailable`; others → `unknown` |
| `configurationSiteBinding(binding)` | Configuration `siteBinding.tenantForHost` | Resolved tenant scope → `{tenantId, installationPublic: false}`; installation scope → `{tenantId: null, installationPublic: true}`; anything else → `'refused'` |
| `configurationHostNameValidator(binding, context)` | Configuration `references.validate` for `site.host-names` | Every name `valid` and `heldByScope` |
| `federationOrigins(binding)` | Federation `origins.verify` | `'verified'` for the exact `https` origin of a resolved, non-redirecting name; `'unknown'` when unavailable; else `'refused'` |

SEO, Publisher and other consumers that need addresses use `readSiteOrigins` and withdraw what they published when a name appears in `withdrawn`.

### Errors

```ts
export interface SiteHostingError {
  code: `site-hosting.${SiteHostingErrorCode}`; category: Category; messageKey: `siteHosting.error.${SiteHostingErrorCode}`
  retry: 'yes' | 'no' | 'conditional' | 'unknown'
  field?: string; rule?: HostnameRule; limit?: number; retryAfterSeconds?: number; correlationId: Uuid
}
export declare const SITE_HOSTING_ERRORS: Catalogue   // Error Normalisation: schemaVersion 1, source 'site-hosting', revision '1'
export type SiteHostingErrorCode = 'invalid-input' | 'hostname-invalid' | 'hostname-not-allowed' | 'unauthenticated'
  | 'access-denied' | 'step-up-required' | 'not-found' | 'already-exists' | 'name-unavailable' | 'revision-conflict'
  | 'command-conflict' | 'invalid-state' | 'proof-required' | 'primary-choice-required' | 'procedure-required' | 'held'
  | 'transfer-code-invalid' | 'limit-reached' | 'rate-limited' | 'dns-unavailable' | 'dependency-unavailable'
  | 'evidence-unavailable' | 'not-configured' | 'outcome-unknown' | 'internal'
```

Each definition's `inputCode` is the suffix. `not-found` covers both absent and inaccessible records. Parameters are limited to the caller's own field, rule, limit and retry time. An unrecognised provider or dependency failure uses Error Normalisation's generic result. A failed proof is a successful check with a negative result, not an error.

| Suffix | Category | Retry | Meaning |
|---|---|---|---|
| `invalid-input` | `invalid` | `no` | Malformed or unknown fields, or an unsupported request |
| `hostname-invalid` | `invalid` | `no` | Not a valid canonical hostname |
| `hostname-not-allowed` | `invalid` | `no` | A hostname rule refuses the name; see `rule` |
| `unauthenticated` | `unauthenticated` | `no` | No valid caller |
| `access-denied` | `forbidden` | `no` | Permission or scope refused |
| `step-up-required` | `forbidden` | `conditional` | Stronger or fresher sign-in needed |
| `not-found` | `not_found` | `no` | Absent or not disclosed |
| `already-exists` | `conflict` | `no` | Duplicate site label or rule |
| `name-unavailable` | `conflict` | `no` | Platform label taken or quarantined |
| `revision-conflict` | `conflict` | `conditional` | The record changed; reload |
| `command-conflict` | `conflict` | `no` | `commandId` reused with other input |
| `invalid-state` | `conflict` | `conditional` | A state or hold prevents the action |
| `proof-required` | `conflict` | `conditional` | No current successful proof |
| `primary-choice-required` | `conflict` | `conditional` | Name a replacement or none |
| `procedure-required` | `conflict` | `conditional` | A policy procedure is incomplete |
| `held` | `forbidden` | `no` | An installation hold applies |
| `transfer-code-invalid` | `invalid` | `no` | Wrong, used or expired code |
| `limit-reached` | `throttled` | `no` | A quota is reached |
| `rate-limited` | `throttled` | `yes` | Too soon; wait `retryAfterSeconds` |
| `dns-unavailable` | `unavailable` | `conditional` | No resolver can be used |
| `dependency-unavailable` | `unavailable` | `conditional` | A required owner, store or trusted time is unavailable |
| `evidence-unavailable` | `unavailable` | `conditional` | Mandatory accountable capture cannot be established |
| `not-configured` | `unavailable` | `no` | A required binding or setting is absent or invalid |
| `outcome-unknown` | `unclassified` | `unknown` | Commitment uncertain; query the command |
| `internal` | `internal` | `unknown` | Unexpected fault |

### Events

Written to the outbox with the change, delivered at least once and possibly out of order. Deduplicate by `eventId`, order by `revision`, reconcile by query and ignore unknown types. An event grants nothing and is delivered only to consumers authorised for its scope.

```ts
export interface SiteHostingEvent {
  eventId: Uuid; type: `site-hosting.${SiteHostingEventType}`; schemaVersion: 1
  occurredAt: Instant; recordedAt: Instant; scope: SiteScope
  siteId: Uuid; claimId?: Uuid; hostname?: Hostname; revision: Revision; reasonCode?: string; correlationId: Uuid
}
export type SiteHostingEventType = 'site.changed' | 'domain.verified' | 'domain.activated' | 'domain.degraded'
  | 'domain.revalidation-required' | 'domain.held' | 'domain.resumed' | 'domain.contested' | 'domain.released'
  | 'domain.transferred' | 'primary.changed'
```

No token, code, label or person is ever included.

### Evidence, notices and diagnostics

```ts
export interface EvidenceAssertion {
  eventId: Uuid                                   // stable; reused on every retry
  action: `site-hosting.${string}`                // from the tier table below
  outcome: 'attempted' | 'denied' | 'committed' | 'uncertain'
  actorRef: string | null; assurance: 'aal1' | 'aal2' | null; scope: SiteScope
  recordType: 'site' | 'domain' | 'platform-domain' | 'name-rule' | 'hold' | 'contest'
  recordId: string; revision: Revision | null; hostname?: Hostname; reasonCode?: string
  correlationId: Uuid; occurredAt: Instant; observedAt: Instant
}
export interface NoticeRequest {
  kind: 'verified' | 'activated' | 'proof-failing' | 'certificate-attention' | 'hold-placed' | 'hold-lifted'
    | 'contested' | 'transfer-completed' | 'released'
  scope: SiteScope; claimId: Uuid; hostname: Hostname; revision: Revision
  recipientsWith: 'site-hosting.domains:manage'; path: string      // never a token or code
  dedupeKey: string; correlationId: Uuid; occurredAt: Instant; expiresAt: Instant   // 7 days later
}
export interface DiagnosticEntry {
  eventId: Uuid; code: `site-hosting.${DiagnosticCode}`; severity: 'info' | 'warning' | 'error' | 'critical'
  operation: string; occurredAt: Instant; scopeRef?: string; claimId?: Uuid; correlationId?: Uuid
  attempt?: number; durationMs?: number                            // never a token, code, header, credential or body
}
export type DiagnosticCode = 'check.indeterminate' | 'check.blocked-target' | 'authority.untrusted' | 'resolution.stale'
  | 'resolution.unavailable' | 'route.apply-failed' | 'route.observation-rejected' | 'certificate.attention'
  | 'work.overdue' | 'lifecycle.reconcile-failed' | 'rate.limited' | 'integrity.violation' | 'start.refused'
```

Evidence actions, with the prefix `site-hosting.`:

| Tier | Actions | Audit family |
|---|---|---|
| `standard` | `claim.created`, `claim.cancelled`, `claim.expired`, `proof.changed`, `site.created`, `site.changed` | 4 |
| `standard` | `data.imported`, `data.exported` | 8 |
| `controlled` | `domain.activated`, `domain.released`, `domain.moved`, `domain.paused`, `domain.resumed`, `primary.changed`, `name-rule.changed`, `platform-domain.changed`, `contest.changed`, `recovery.applied` | 4 |
| `controlled` | `hold.placed`, `hold.lifted`, `hostname.looked-up`, `action.denied` | 11 |
| `critical` | `domain.transferred`, `contest.adjudicated`; refused unless `capture` of the attempt answers `confirmed` | 4 |

`authority.untrusted` diagnostics are sampled. `/contracts` exports `SITE_HOSTING_EVIDENCE`, `SITE_HOSTING_DIAGNOSTICS`, `SITE_HOSTING_MEASURES` and `SITE_HOSTING_NOTICES`: the definitions of these actions, codes, measure names and notice kinds, for registration with the owners below.

### Binding the optional ports

The ports are Site Hosting's own, so no provider is a package dependency. `/server` exports the adapters below; a host supplies each with the composed provider and only the values that are that provider's own registration facts. An adapter maps every refusal, unknown and failure as such and never turns one into success.

| Port | Adapter | Provider operation and mapping |
|---|---|---|
| `evidence` | `auditEvidence(audit, event)` | Audit `submit` with an `AuditAssertion`: `sourceEventId` = `eventId`; `type` = `action`, `version` 1; `target` = `{owner: 'site-hosting', type: 'site-hosting.' + recordType, id: recordId}`; `uncertain` → `unconfirmed`; facts `hostname`, `reasonCode`, `revision`. Actor, scope and assurance come from Audit's `resolveProducer`, never the assertion. `accepted` → `confirmed`; `pending`, `rejected`, `uncertain` → `unknown`, `unavailable` keep their meaning |
| `diagnostics` | `loggingDiagnostics(logging, policies)` | Logging `submit`; `warning` → `warn`, `critical` → `fatal`; the host passes the retention, disclosure and preservation policy references |
| `signals` | `observabilitySignals(recorder)` | Observability `Recorder.record(name, value, attributes)`; `SITE_HOSTING_MEASURES` gives the instruments to register |
| `events` | `queueEvents(transport, source)` | Message Queue `handoff`. Claim: `producer` `site-hosting`; `eventId`, `eventType`, `schemaVersion` 1, `occurredAt`; `committedAt` = `recordedAt`; `purpose` `site-hosting.lifecycle`; payload the event; `scope` is `installation`, or `tenant` with the owning group, with resource `site-hosting.site`. `accepted`, `duplicate` → `accepted` |
| `notices` | `notificationsNotices(notifications)` | Notifications intake. `purpose` `site-hosting.<kind>`; source resource the domain and its revision; recipients the audience `site-hosting.domain-managers` of the owning group or installation; parameters `hostname`, `path`; `idempotencyKey` = `dedupeKey`. The host's `AudiencePort` answers that audience from Authorisation |
| `procedure` | `governedProcedure(policy, workflow)` | Policy evaluation of the exact operation: confirmed absence of a binding rule → `not-required`; a current approved Workflow or Policy outcome matching operation, subject revision, `commandId` and digest → `complete`; a current unfinished one → `pending`; anything else → `unknown`. `approvalReference` identifies the case |
| `constraints` | `legalConstraints(legal, privacy?)` | Legal Compliance qualified constraints: `permitted`, `not-applicable` → `permitted`; `restricted` → `refused`; otherwise `unknown`. A scope the provider cannot represent is `unknown` |
| `maintenance` | none needed | `tasks` already has Scheduler's `{ name, every, run }` shape, `every` in seconds |
| `settings` | `configurationSettings(configuration)` | Configuration effective read of the `SITE_HOSTING_SETTINGS` keys, atomically; an incomplete or unqualified snapshot is invalid |
| Privacy custodian | `privacySourceOwner(binding)` | Satisfies Privacy `SourceOwnerPort`: `coverage` declares sites, claims, history and command results; `request` calls `applyDisposition` with the task reference, mapping `anonymise` → `minimise`, `erase` and export unchanged; `retain`, `restrict` and `review` are refused as unsupported; `outcome` and `reconcile` return the recorded result |

A provider's published target may be narrower than a Site Hosting need, for example without installation scope. The adapter then answers unavailable or unknown for that case, with the effect given in [Host passes](#host-passes). Each binding is proved against the accepted provider release before it is relied on.

## Permissions

`SITE_HOSTING_PERMISSIONS` is the Authorisation `PermissionDefinition` list, to register at composition. Names have the prefix `site-hosting.`, owner `site-hosting`, revision 1, `publicEligible` and `guestEligible` false. Effect is `view` for reading, `change` otherwise.

| Permission | Allows | Scopes | Risk | Delegable |
|---|---|---|---|---|
| `sites:view` | Read sites and origins | tenant, installation | low | Yes |
| `sites:manage` | Create and edit sites | tenant, installation | medium | Yes |
| `domains:view` | Read names, readiness and history | tenant, installation | low | Yes |
| `domains:manage` | Claim, allocate, check, configure, cancel, import; see tokens | tenant, installation | medium | Yes |
| `domains:publish` | Activate, pause, move, choose primary, release, archive | tenant, installation | high | Yes |
| `domains:transfer` | Offer, cancel and redeem transfers | tenant, installation | critical | Yes |
| `data:export` | Export hosting data | tenant, installation | high | Yes |
| `reports:view` | Read hosting measures | tenant, installation | medium | Yes |
| `platform-domains:manage` | Manage platform domains | installation | critical | No |
| `name-rules:manage` | Reserve and block names | installation | high | No |
| `holds:manage` | Look up exact names, hold, adjudicate | installation | critical | No |
| `operations:view` | Read health and technical issues | installation | high | No |
| `operations:manage` | Request reconciliation | installation | high | No |

Organisation permissions apply to the exact owning group; parentage, payment, DNS control and administrator titles confer nothing. Personal sites are for that person only, apart from audited recovery. Installation sites need Domain 2 assignment. A platform administrator may hold or see a hostname by exact name, but gains no tenant content and can never give a custom name to anyone without their current proof. Authorisation sets assurance and freshness; a step-up repeats the whole decision. Deferred work rechecks authority: automatic activation whose authoriser has lost it leaves the name `verified`.

## Screens

Optional. Switch off with `siteHosting.presentation: false`. It uses only the operations above, shared UI components and semantic theme roles, and adds no palette. Paths are under `paths.base`.

| Path | Shows |
|---|---|
| `/` | Sites, names needing attention first; create a site |
| `/sites/:siteId` | Main address, names with their role, settings, pause or archive |
| `/domains` | All names with status, search and filters; import, export, density |
| `/domains/new` | Choose site, kind and name; publish when ready |
| `/domains/:claimId` | Status, next step, four-step tracker, DNS records, manage, help, history |
| `/transfers` | Handing over and receiving; receive a name with a code |
| `/installation` | Platform domains, name rules, find a name, holds, contests (with permission) |
| `/operations` | Health, degraded and overdue work, reconcile (with permission) |

| Component | Props | Events | Slots |
|---|---|---|---|
| `SiteHostingDomainPanel` | `siteId: Uuid`; `disabled?: boolean` | `changed(Domain)`, `open(claimId)`, `problem(SiteHostingError)` | `empty`, `unavailable` |
| `SiteHostingNameSetup` | `claimId: Uuid`; `disabled?: boolean` | `changed(Domain)`, `released(Domain)`, `problem(SiteHostingError)` | `help`, `unavailable` |
| `SiteHostingStatusBadge` | `status: DomainStatus` | none | none |

The workspace pages compose the same components. A component for which the viewer lacks permission shows the situation and asks them to contact someone who manages domain names; actions they may not perform are not shown.

**Status wording.** Each `DomainStatus` has one badge role and message key `siteHosting.states.<status>`, taken from the first that applies: `blocked` (installation hold; error), `stopped` (suspended scope, recovery or lost or stale proof; error), `paused` (owner or site paused; neutral), `contested` (warning), `live-attention` (active with degraded readiness or grace; warning), `live` (success), `publishing` (info), `ready` (verified; notification), `waiting` (pending proof; notification), `removing`, `released`, `expired` (neutral). The tracker's steps are *Prove it's yours*, *Point it here*, *Connect*, *Secure*; platform names omit the first two. An unchecked value reads as not yet checked, never as success or failure.

**Messages.** A complete en-GB catalogue under `siteHosting` with families `common`, `sites`, `domains`, `setup`, `states`, `holds`, `readiness`, `transfer`, `installation`, `operations`, `confirm`, `errors`, `error`, `notices` and `public` (`public.unknown`, `public.suspended`, `public.invalid`, `public.unavailable`). Other BCP 47 locales fall back to en-GB. Parameters are typed: hostname, count, instant, duration, limit. Hostnames, record values and codes are never translated and are isolated for bidirectional display. Site labels are user content.

**Help.** Contributed through Help's resource declaration with source `site-hosting`, whether or not Help is mounted: topics `site-hosting.sites`, `.dns-records`, `.name-status`, `.names`, `.administration` and `.operations`, with a context per screen and action. Essential instructions stay on screen without Help.

## Headless surface

Headless operation is complete. A screen that replaces these, and these screens themselves, must:

- take scope and subject from the server, never from input alone;
- generate a `commandId` per intended action, send `expectedRevision`, and reload on a conflict;
- show pending, uncertain, partial and unknown results as such, never as success;
- show proof, pointing, route and certificate readiness separately, never as one "healthy" value;
- show tokens only to people who may manage the claim, and a transfer code once; keep neither in URLs or browser storage, and clear them when the scope changes;
- before release, transfer, move, pause or a change of main address, say what visitors will experience and whether it can be undone; require the hostname to be typed for release and transfer;
- never show state identifiers or error codes as the message;
- encode all names and reasons on output;
- meet WCAG 2.2 AA in light, dark and forced-colour modes, from 320 CSS pixels and at 400% zoom.

## You will hit this

**Hostnames.** Input is trimmed, mapped with non-transitional UTS #46, and every label must be valid IDNA2008. At most 253 characters, 63 per label. Matching is exact: a name and its `www` form are separate, and holding one gives no right to the other.

| Input (production) | Result |
|---|---|
| `Riverside-Rowing.ORG.` | `riverside-rowing.org` |
| `bücher-club.org` | `xn--bcher-club-9db.org`, shown in both forms |
| `https://riverside-rowing.org/path` | `not-a-hostname` (the screens extract the name first) |
| `192.0.2.1`, `localhost`, `*.riverside-rowing.org`, `_x.riverside-rowing.org` | `ip-literal`, `single-label`, `wildcard`, `underscore` |
| `co.uk`, `github.io` | `public-suffix` (private suffix entries count) |
| `club.example`, `club.test`, `club.local` | `special-use`; a development installation may list suffixes |

**Claims.**

| State | Meaning | Leaves by |
|---|---|---|
| `pending-proof` | Claim recorded; nothing reserved | Proof → `verified` or `contested`; cancel → `released`; expiry → `expired` |
| `verified` | Control shown; name reserved; not live | Activate → `activating`; release |
| `activating` | Route requested | Matching confirmation → `active`; release |
| `active` | Resolving | Release → `withdrawing` |
| `contested` | Control shown, another claim holds the name | Promotion → `verified`; cancel or expiry |
| `withdrawing` | Not resolving; awaiting route removal | Confirmation, or 72 hours → `released` |
| `released`, `expired` | History only | A new claim |

- `verified`, `activating`, `active` and `withdrawing` hold the one reservation a name can have in an installation. Unproven claims reserve nothing, and no scope learns of another's.
- Holds are independent of state. A name resolves only when `active`, its site `active`, and it has no hold. Owners lift only `owner-paused`.
- A site can be archived only when it holds no reserved name; archiving cancels its pending claims. Identifiers are never reused.

**Proof.**

- The record is a TXT record named `_nl-challenge.<hostname>` with value `nl-site-verification=<token>`, and must stay published while the name is held. The token has at least 256 random bits, is bound to one claim and is not a secret.
- CNAMEs from the challenge name are not followed. `indeterminate` proves nothing and never counts against a name before the maximum proof age.
- The optional HTTP method fetches `https://<hostname>/.well-known/nl-site-verification/<claimId>` from the claimant's own server: validated TLS, no redirects, at most 1 KiB, five seconds, vetted public addresses only. It is refused for a name that resolves to an ingress target, and the DNS record is needed before activation.
- Pending claims are checked after 1, 2, 5 and 15 minutes, then hourly; on request at most once every 30 seconds.
- Activation needs a `verified` claim, an active site and no hold; a custom name also needs a successful DNS proof within the last hour, checked then if older.
- A pending claim's token and expiry can be renewed; after expiry a new claim is needed.
- Setup instructions give each record name in full and relative to its registrable domain. An apex cannot use a CNAME. Pointing and CAA results are advice only, because a proxy or content delivery network can make them differ legitimately.

**While held.**

- Custom names are rechecked daily, and at once after a contest, a transfer request, a lifted hold or an operator request. A definite negative starts the grace period; after it, with at least three negative checks, `proof-lost` is placed. No successful check for the maximum proof age places `proof-stale`. A success clears either. Thirty further days under `proof-lost` releases the claim.
- A failed or missing route or certificate observation marks a live name `degraded`; it keeps resolving. A pending activation is flagged after 24 hours and never rolled back.
- The first name activated becomes primary. Aliases redirect to it by default, and serve directly while it cannot serve.
- A move between sites of one scope needs no new proof and takes effect at once.

**Transfers and contests.**

- A transfer code works once, for seven days, and is passed on outside the system; nothing searches for recipients. Either side may abandon before commitment. The recipient's name rules and limits apply; a platform name needs no DNS proof. The holder keeps serving until the recipient proves control; then the old claim is released and the new one verified in one transaction. The name stops resolving until the recipient's route is confirmed. Only the name passes: no site, history, settings or permissions.
- A second proof of a held name makes it `contested` and rechecks the holder at once. If the holder's proof is still present the holder keeps it. If it is definitely absent (three checks over one hour) `proof-lost` is placed at once, and unless restored within the contest window the earliest contested claim that still proves is promoted. Neither side learns who the other is. If the holder's proof is still present, the contested claim waits until it expires, one claim-expiry period after the contest began. Whenever a reservation ends, the earliest contested claim that still proves is promoted. A promotion always needs current proof.

**Platform names.**

- The base domain's registrable domain must differ from that of every installation hostname, unless `sharedRegistrableDomain` and `allCookiesHostOnly` are both set.
- A released label is quarantined before another scope may take it; the previous scope may reclaim it at once. Disabling a platform domain stops new allocations only.

**Limits.** Per scope 10 sites, 50 held names, 10 pending claims and 20 new claims a day by default; per actor 10 transfer-code attempts an hour. At a limit new work is refused and existing names keep serving. Lookups time out after 5 seconds, a check after 15; 8 run concurrently by default, at most 32, shared fairly between scopes.

**Due work and start-up.** Due work covers checks, expiries, grace and contest deadlines, route and certificate follow-up, scope reconciliation, outbox delivery and retention. Items are leased, so overlapping runs are safe; missed work is caught up oldest first; each run is bounded by its deadline; failures retry with increasing delay up to one hour. An operator can bring work forward but cannot skip a check or mark it successful. Cancelling a claim or offer cancels its work. At start the composition validates bindings, checks migration compatibility, records installation hosting and builds the snapshot; until then only installation hostnames resolve. At shutdown it stops taking work and releases leases.

**Retention and recovery.** Ended records become minimal history, kept 400 days by default. Tokens and code digests are erased when their claim or offer ends. No visitor data, DNS values or raw responses are kept. After a restore, `recovery` is placed on every custom and platform name: custom names lift it after proof and standing checks, platform names after operator reconciliation; installation names resume first.

**Performance.** For 1,000 tenants, 10,000 sites, 50,000 held names and two instances: warm resolution p95 ≤2 ms and p99 ≤10 ms at 5,000 a second per instance; management p95 ≤500 ms and p99 ≤2 s excluding external checks, at 20 requests a second; unknown-name floods read nothing from the store; due revalidation finishes within its interval plus one hour; restore recovery within 30 minutes; a snapshot within 256 MiB rebuilt within 10 seconds.

**Security.** OWASP ASVS 5.0.0 Level 2, with Level 3 for transfer, release, platform domains, holds and resolution. Cross-site request forgery protection on all commands. Transfer codes are stored only as SHA-256 digests (Cryptographic `sha256-v1`); tokens and codes come from the platform's cryptographic random source.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`. Required in all modes. Use the synchronous `generateUuid(version)` with a supported version (4 or 7; 7 where nothing limits it). Accept only `ok: true` with that version, RFC variant 2, canonical lower-case text and matching 16-octet bytes. Refuse the affected allocation with `dependency-unavailable` otherwise; never fabricate an identifier or fall back. Uniqueness is enforced in the store; retry a confirmed collision within a bound, never overwrite, and preserve an allocated identifier on replay or import. A valid UUID grants no access and proves neither existence nor time.

## Consumed contracts

| Provider | Used | Compatibility |
|---|---|---|
| Clock | `ClockPort.now`, temporal arithmetic | 1 |
| Error Normalisation | `Catalogue`, `normaliseError` | 1 |
| UUID Generator | `generateUuid`, `validateUuid` | 1 |
| Cryptographic | `generateDigest`, `verifyDigest` | 1 |
| Authentication; Authorisation; Identity | Caller assertion; access decision; standing and directory queries | 2; 5; 2 |
| Configuration | Setting declarations and effective settings | 2 |
| Audit, Logging, Observability, Message Queue, Notifications, Scheduler, Privacy, Legal Compliance, Policy, Workflow | Through the ports above, which Site Hosting defines and the host binds | 1 |
| UI; semantic presentation theme | Components; theme roles | 1; 1 |

No provider depends on Site Hosting to start, so there is no cycle.

## Test substitutes

`createSiteHostingSubstitute` gives consumers a `SiteHostingBinding` with in-memory state before an implementation exists. It refuses to construct when `environment` is `production` or `NODE_ENV` is `production`.

```ts
export declare function createSiteHostingSubstitute(options: {
  environment: 'development'; installationId: string; deployment: DeploymentDeclaration; now: Instant
}): SiteHostingBinding & { control: {
  grant(principalId: string, permissions: readonly SiteHostingPermission[], scope: ScopeSelector): void
  setStanding(groupId: string, standing: ScopeStanding, tenantId?: string): void
  setProof(hostname: Hostname, result: Check['result']): void
  observeRoute(hostname: Hostname, certificate: RouteObservation['certificate']['state']): void
  setUnavailable(dependency: 'database' | 'clock' | 'access' | 'identity' | 'dns' | 'evidence' | 'route-provider', unavailable: boolean): void
  setUncertain(commandId: Uuid): void
  advance(seconds: number): Promise<void>          // moves time and runs due work
} }
```

`control` is test-only and is not part of the service. A substitute, this one or a consumer's own, must reproduce the types, result and error codes, permission and scope refusals, `not-found` concealment, state transitions, holds, reservation and contest rules, idempotency and revision conflicts, the resolution outcomes, the 30-second withdrawal and outage-grace bounds in its own time, and every absent-dependency behaviour in [Host passes](#host-passes). It need not reproduce cryptography, real DNS or performance. It is not evidence of acceptance.

## Compatibility and conformance

Additive changes keep compatibility 1: new optional fields, operations, event types and error codes. Consumers must tolerate unknown event types and unknown error codes (treat as their category). Removing or renaming a member, changing its meaning or narrowing accepted input needs a new compatibility version and a migration period. Snapshot, route plan, events and exports carry schema versions; migrations stay compatible with the previous release during a rolling upgrade. The published identifiers `hostname-claim`, `domain-verification`, `site-binding` and `hostname-resolution` are retained.

A conforming implementation satisfies every section of this contract, keeps `capability.json` and `infrastructure-requirements.json` consistent with it, proves composition from this document alone within 50 lines of host wiring, both headless and with the screens, and passes independent acceptance with real database, DNS and route providers. Substitute evidence never establishes operational acceptance.
