# Environment configuration

The plan is to let each organization supply its own naming rules, printers and device groups while using the same PowerShell tools. The [policy example](check-in.policy.example.json) shows how the project documents proposed settings with reporting disabled.

| Planned example | Intended contents |
| --- | --- |
| `environment.example.json` | Configuration version, output locations, baseline selection, approved update owners, and optional identity/management integrations. |
| `naming.example.json` | Naming format, allowed characters, validation rules, and role/site placeholders. |
| `printers.example.json` | Sanitized examples of printer definitions and required drivers. |
| `computer-groups.example.json` | Synthetic explicit lists and naming ranges such as `LAB-01` through `LAB-20`. |

Public examples use placeholders. Actual `environment.json`, `*.local.json`, and files under `Private/` belong in approved private storage. Git ignore rules do not remove information already committed.

Treat configuration as input, not arbitrary commands. Validate it before changes and show the resolved device/target selection to the technician. Keep passwords, access tokens, private keys, and sensitive employee/device records out of configuration examples.

App-specific installation templates belong in `Apps-Programs/Config/`. The shared environment configuration should reference them rather than duplicate their contents.
