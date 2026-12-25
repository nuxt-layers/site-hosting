# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Site Hosting is a platform service owning hosted sites, hostname claims and verification, name policy, transfers, contests, holds and trusted hostname resolution. It owns no content, branding, legal identity, certificates, DNS records, payment or permissions. The root contract and the approved conceptual design are the canonical target; `capability.json` and `infrastructure-requirements.json` must agree with the contract.

A resolved site is context, never authority. Never derive authority from an untrusted forwarding header, fall back to a default site, grant a name without current proof, disclose another scope's claim, or place IAM, DNS or a per-request database call on the resolution path. Keep composition to one operation within the 50-line budget, keep headless operation complete, and keep business mappings out of hosts by exporting the provider adapters. Do not access another owner's schema or work around an unavailable or incompatible public contract. Substitute evidence cannot replace real database, DNS and route-provider acceptance.
