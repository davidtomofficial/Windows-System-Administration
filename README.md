<a href="https://davidtomofficial.com/"><img align="right" src="Scripts/DeviceCare/brand/dto-header-monogram.svg" width="72" height="72" alt="David Tom Official" /></a>

# Windows System Administration

I build PowerShell tools for technicians who troubleshoot Windows PCs and prepare them for the next user. These two read-only previews turn local checks into offline reports that another technician can review.

[See both examples](Docs/REVIEWER-GUIDE.md) · [Portfolio](https://davidtomofficial.com/) · [Résumé](https://davidtomofficial.com/resume/) · [Windows test runs](https://github.com/davidtomofficial/Windows-System-Administration/actions/workflows/dto-integration-review.yml)

## [DeviceCare](Scripts/DeviceCare/README.md)

**Where should I start on a slow PC?** DeviceCare checks memory use and available disk space against configurable thresholds. The report explains what triggered each finding and flags missing readings for follow-up.

[Read a sample report](Docs/examples/devicecare-findings.png) · [Try the troubleshooting exercise](https://davidtomofficial.com/practice-exercises/devicecare-memory-and-disk-space/) · [Development plan](Scripts/DeviceCare/TODO.md)

## [Imaging & Provisioning](Scripts/Imaging-Provisioning/README.md)

**What changed after a workstation update?** Compare two snapshots to see what changed, what stayed the same and what still needs verification. Technicians can also review local services, user profile metadata and Windows image files.

[See the comparison](Scripts/Imaging-Provisioning/docs/PROOF-PACKAGE.md#user-and-problem) · [Try the handoff exercise](https://davidtomofficial.com/would-you-hand-off-this-pc/) · [Development plan](Scripts/Imaging-Provisioning/TODO.md)

## How the tools fit together

[Technician Launchpad](Launchpad/README.md) organizes 26 proposed support tasks. Its Python validator checks the catalog, and PowerShell and Python share a [format for recording results](Docs/TASK-RESULT-CONTRACT.md). The next step is to connect both previews so a technician can review findings in one place before authorizing any action.

## Feedback and collaboration

I welcome feedback from technicians, accessibility reviewers and PowerShell developers. Send a workflow question, a fictional test case or a proposal to [david.tom@davidtomofficial.com](mailto:david.tom@davidtomofficial.com?subject=Windows%20administration%20project). Please leave out device reports and workplace data.

[Contribution guide](CONTRIBUTING.md) · [Request permission](https://davidtomofficial.com/contact/#inquiry) · [Rights and license](LICENSE.md)

This is personal portfolio work. Covered material requires written permission to run, modify or distribute unless an existing grant or law allows it.

<details>
<summary><strong>Development, testing and project records</strong></summary>

Both public PowerShell previews are version 0.2.0. Local checks leave device settings unchanged. Explicit report exports write local files. The separate technician builds have their own access and testing requirements.

- [PowerShell entry points](Scripts/README.md) and [reproducible examples](Docs/PROOF-PACKAGES.md)
- [Active development tasks](Docs/DTO-WINDOWS-ADMIN-TODO.md), [review tasks](Docs/REPOSITORY-REVIEW-TODO.md) and [quality criteria](Docs/REPOSITORY-A-PLUS.md)
- [Architecture](Docs/Repository-Blueprint.md), [migration history](Docs/REPOSITORY-MIGRATION.md) and [maintainer handoff](Docs/WORK-AGENT-HANDOFF.md)
- [Workstation baseline](Apps-Programs/workstation-environment.md), [technician guides](Guides/README.md) and [checklists](Checklists/README.md)
- [License scope](Docs/LICENSING.md) and [proposed usage reporting](Docs/USAGE-CHECK-IN.md)

</details>
