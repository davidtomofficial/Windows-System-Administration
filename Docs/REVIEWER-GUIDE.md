# Windows tools in five minutes

David Tom builds these PowerShell previews to help technicians decide what to check before they hand a PC to its next user. Both examples use fictional data. You can follow them here without downloading software or sharing information about your computer.

## 1. Investigate a slow PC

[DeviceCare](../Scripts/DeviceCare/README.md) reports 90% memory use and 6 GiB of free disk space. Memory use has crossed the 85% review threshold, and free space has dropped below 15 GiB. A technician can now check which processes are using memory and what is filling the drive.

![DeviceCare sample report. Two readings need review, memory use at 90% and system-drive free space at 6 GiB.](examples/devicecare-findings.png)

**Why the detail matters.** A drive just one byte below the minimum can still display 15 GiB after rounding. DeviceCare checks the raw value, so the warning survives. An unavailable reading gets its own **Unknown** result.

[Try the support exercise](https://davidtomofficial.com/practice-exercises/devicecare-memory-and-disk-space/) · [Compare six examples](../Scripts/DeviceCare/docs/PROOF-PACKAGE.md#exact-expected-result) · [Inspect the rules](../Scripts/DeviceCare/src/DeviceCare.psm1)

## 2. Review a Windows update

[Imaging & Provisioning](../Scripts/Imaging-Provisioning/README.md) compares two snapshots. The update script has finished. Is the workstation ready to return?

| What the technician sees | How the tool handles it |
| --- | --- |
| The Windows version changed. | **1 changed**. The report retains both versions. |
| The processor names appear in reverse order. | **5 unchanged**. Processor order does not affect the comparison. The OS name, architecture, manufacturer and model also match. |
| The second snapshot has no BIOS version. | **1 unknown**. The technician can investigate the gap before signoff. |

The technician still needs to confirm that both snapshots came from the same PC and check the applications the user relies on. These handoff checks guide [future development](../Scripts/Imaging-Provisioning/TODO.md).

[Try the handoff exercise](https://davidtomofficial.com/would-you-hand-off-this-pc/) · [Check the expected output](../Scripts/Imaging-Provisioning/examples/expected/workstation-summary.json) · [Inspect the comparison](../Scripts/Imaging-Provisioning/src/DTOSnapshotComparison.psm1)

## 3. Follow the work

[Technician Launchpad](../Launchpad/README.md) uses Python to check a catalog of 26 proposed support tasks. Its shared PowerShell and Python result format separates what a tool observed, what action ran and whether a follow-up check confirmed the outcome. The plan is to bring the two read-only tools into that workflow.

[Reproduce both examples](PROOF-PACKAGES.md) · [Browse current Windows test runs](https://github.com/davidtomofficial/Windows-System-Administration/actions/workflows/dto-integration-review.yml) · [Review the development plan](DTO-WINDOWS-ADMIN-TODO.md)

<details>
<summary><strong>Test evidence and scope</strong></summary>

The screenshot shows the findings section of the offline DeviceCare report from [Windows run 52467690578](https://github.com/davidtomofficial/Windows-System-Administration/actions/runs/52467690578), [source 9310045](https://github.com/davidtomofficial/Windows-System-Administration/commit/931004523bb23b780a229fcbf925959ce9134cc0). Both examples produced matching JSON summaries in Windows PowerShell 5.1 and PowerShell 7 on Windows Server 2022. Windows 11 hardware and hands-on accessibility testing require separate review.

- [How the examples were built and verified](PROOF-PACKAGES.md#verification-checkpoint)
- [DeviceCare validation](../Scripts/DeviceCare/docs/VALIDATION.md) and [Imaging validation](../Scripts/Imaging-Provisioning/docs/VALIDATION.md)
- [Integration history](REPOSITORY-REVIEW-STATUS.md) and [maintainer tasks](REPOSITORY-REVIEW-TODO.md)

</details>

## Discuss the work

For technical questions or collaboration, email [david.tom@davidtomofficial.com](mailto:david.tom@davidtomofficial.com). Use only fictional examples and check the [contribution process](../CONTRIBUTING.md) and [permission requirements](../LICENSE.md) before running or modifying covered software.
