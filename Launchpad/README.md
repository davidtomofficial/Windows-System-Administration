# Technician Launchpad

Technician Launchpad organizes **26 proposed Windows support tasks** by purpose, required permissions and potential impact. Its [Python planner](plan.py) validates and lists the [catalog](catalog.plan.json) offline. A technician can distinguish a read-only profile review from a destructive profile removal before choosing a procedure. The planner itself runs no device operations.

## How technicians can tell whether a fix worked

A command can finish successfully while the original problem persists. The shared result format keeps three outcomes separate so a technician can see where to follow up.

| Stage | Example from a [fictional test case](../Contracts/fixtures/task-result-cases.json#L296-L337) |
| --- | --- |
| Observation | The tool collected the information it needed. |
| Action | The operation reported that it finished. |
| Verification | The follow-up check could not confirm the change. |

The [PowerShell module](../Shared/ResultContract.psm1) and [Python validator](result_contract.py) use the same [result format](../Docs/TASK-RESULT-CONTRACT.md). Their [shared tests](../Docs/TASK-RESULT-CONTRACT.md#validation-on-november-6-2026) cover incomplete evidence, restarts and cancelled work as well as contradictory results.

## Where it’s headed

The [development plan](TODO.md) starts with read-only connections to [DeviceCare](../Scripts/DeviceCare/README.md) and [Imaging & Provisioning](../Scripts/Imaging-Provisioning/README.md). Later steps add approved PowerShell operations and a technician interface. Each entry point will require the same checks for permissions, target selection and recovery.

To suggest a technician workflow or discuss testing, email David Tom at [david.tom@davidtomofficial.com](mailto:david.tom@davidtomofficial.com). Use fictional examples and keep device or customer records private. Check the [permission notice](../LICENSE.md) and [contribution rules](../CONTRIBUTING.md) before submitting work.

<details>
<summary>Developer checks and design references</summary>

Obtain written authorization where required and run these checks from the repository root.

```text
python Launchpad/plan.py
python Launchpad/test_plan.py
python Launchpad/test_result_contract.py
python Launchpad/result_contract.py --help
```

The catalog requires `executionEnabled: false`, a null launcher and a `Planned` state for each entry. The planner rejects executable mappings and malformed entries. The result validator reads only a selected local file. The PowerShell module validates in-memory objects. Neither dispatches tasks.

The [original design](DESIGN.md) proposes a Python interface or an approved BAT wrapper for each named PowerShell operation. A future interface must keep diagnostics, planning and changes separate and exclude free-form commands.

[Windows administration plan](../Docs/DTO-WINDOWS-ADMIN-TODO.md) · [Migration and cleanup requirements](../Docs/Technician-Migration-and-Cleanup.md) · [Future licensed-build requirements](../Docs/USAGE-CHECK-IN.md)

</details>
