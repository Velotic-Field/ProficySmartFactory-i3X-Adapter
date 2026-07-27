# ProficySmartFactory-i3X-Adapter

# Disclaimer

By downloading this software, the user acknowledges that it is unsupported, not reviewed for security purposes, and that the user assumes all risk for running it.

Users accept all risk whatsoever regarding the security of the code they download.

This software is not an official Velotic product and is not officially supported by Velotic.

Velotic will not accept technical support cases logged related to this software.

Velotic is not responsible for any maintenance for this software.

This software has not been released for general distribution or sale.

This software may not be compatible with any existing or future commercial release versions of Velotic products.

Velotic is under no obligation to and may never commercially release this software or other software containing functionality contained in this software.

The author shared the code that worked at a specific moment in time using specific versions of Proficy Smart Factory products at that time, without the intention to make the code compliant with past, current or future versions of those products.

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
- [TWX-I3X-Adapter](https://github.com/thingworx-field-work/TWX-I3X-Adapter) — ThingWorx adapter (PTC)
- [SMProfileImport](https://github.com/thingworx-field-work/SMProfileImport) — SM Profile import tooling (PTC)

# License

MIT License — see [LICENSE](LICENSE).

I acknowledge that I am not entitled to support assistance with respect to the software, and Velotic will have no obligation to maintain the software or provide bug fixes or security patches or new releases.

The software is provided "As Is" and with no warranty, indemnities or guarantees whatsoever, and Velotic will have no liability whatsoever with respect to the software, including with respect to any intellectual property infringement claims or security incidents or data loss.
