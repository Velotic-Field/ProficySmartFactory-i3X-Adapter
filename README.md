# ProficySmartFactory-i3X-Adapter

# Overview

This adapter exposes **Proficy Smart Factory (Plant Apps)** equipment hierarchy, current variable values, and OEE metrics through the [CESMII i3X](https://github.com/CESMII/i3X) REST API standard — enabling any i3X-compliant client to query Plant Apps data without platform-specific integration code.

It is implemented as a data source plugin for the [CESMII i3X reference server](https://github.com/CESMII/i3X) and ships as a Docker image.

**v1.0 scope:**
- ISA-95 equipment hierarchy: Departments → Lines → Work Units
- Current unit / material variable values per Work Unit
- OEE metrics per Work Unit (Overall, Availability, Performance, Quality)

**Compatibility:** Requires Proficy Smart Factory (Plant Apps) with the modern REST API stack (`mes-service`, `mesdata-service`, `downtime-service`, UAA OAuth2). Compatible with cloud-hosted and on-premise deployments of the modern Plant Apps.

All content is provided as **Releases** and is not directly in the Git repo. Cloning this repo will not provide any runnable content.

# Authors

Evgeniy Kim — Velotic

# Related

- [CESMII i3X specification and reference server](https://github.com/CESMII/i3X)
- [TWX-I3X-Adapter](https://github.com/thingworx-field-work/TWX-I3X-Adapter) — ThingWorx adapter (Velotic)
- [SMProfileImport](https://github.com/thingworx-field-work/SMProfileImport) — SM Profile import tooling (Velotic)

# License

MIT License — see [LICENSE](LICENSE).

I acknowledge that I am not entitled to support assistance with respect to the software, and Velotic will have no obligation to maintain the software or provide bug fixes or security patches or new releases.

The software is provided "As Is" and with no warranty, indemnities or guarantees whatsoever, and Velotic will have no liability whatsoever with respect to the software, including with respect to any intellectual property infringement claims or security incidents or data loss.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
Licensed under the MIT License (see [LICENSE](LICENSE)). Copyright © 2026 InnovatePro Management USA LLC d/b/a Velotic.
<!-- VELOTIC-LEGAL-END -->
