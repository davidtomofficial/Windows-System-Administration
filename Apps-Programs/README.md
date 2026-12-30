# Applications and programs

The [Windows 11 workstation baseline](workstation-environment.md) describes a common software setup and how to adapt it for individual departments. The planned catalog connects each application to an approved installer, a way to verify installation and an owner for updates.

[Package storage](Packages/README.md) · [Configuration](../Config/README.md) · [Repository design](../Docs/Repository-Blueprint.md)

## Planned contents

| Item | Responsibility |
| --- | --- |
| `baseline-apps.json` | Application definitions with stable IDs, approved sources, supported architecture, installation/detection methods, and update policy. |
| `Config/` | Sanitized app-specific configuration, such as Office deployment templates. |
| `Acquisition/` | Reviewed helpers for obtaining packages from approved sources. |
| `Packages/README.md` | [Package storage policy](Packages/README.md); installer payloads are not committed by default. |

The plan calls for baseline profiles to select application IDs from the catalog. Scripts would use those IDs to choose the approved deployment method. Environment-specific values belong in root `Config/`, and credentials are supplied through the approved runtime mechanism.

Do not assume every application is installed or updated through WinGet. Record a single approved update owner for each application and coordinate that with Intune or other management policies where applicable.
