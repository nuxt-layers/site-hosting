# Site Hosting

`@nuxt-layers/site-hosting` is the platform service that decides which hostname serves which site. Organisations and, where allowed, individuals connect a domain they control or take a name under a platform domain; the service verifies control, publishes the name and turns a trusted incoming hostname into one site and its owning scope. It holds no content, branding or legal identity, issues no certificates and edits no DNS records.

This repository contains the target contract and declarations only, without implementation or release.

## Integration

A host selects the layer and calls one composition operation, supplying its database, clock, access and identity providers and deployment declaration. A consumer that only needs addresses or resolution uses the framework-independent exports, and screens are optional. Use [CONTRACT.md](CONTRACT.md); there is no need to read implementation.

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json)
- [Infrastructure requirements](infrastructure-requirements.json)
- [Toolchain](toolchain.json)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Resources](RESOURCES.md)
- [Changelog](CHANGELOG.md)

## Licence

[MIT](LICENSE).
