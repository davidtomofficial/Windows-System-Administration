# DeviceCare

When a Windows PC feels slow, what should a technician check first? DeviceCare measures memory use and free space on the system drive, flags readings that need attention and explains each finding in an offline HTML report.

**PowerShell · Windows · Read-only preview 0.2.0**

[Try the three-minute exercise](https://davidtomofficial.com/practice-exercises/devicecare-memory-and-disk-space/) · [View the project](https://davidtomofficial.com/devicecare/) · [Inspect the PowerShell module](src/DeviceCare.psm1)

## A PC with two findings

In this fictional example, memory use reaches **90%** and the system drive has **6 GiB free**. Both readings cross the default thresholds. A technician can check which applications are using memory and what occupies the drive before deciding on a fix.

![DeviceCare report showing two findings for review, memory use at 90% and system-drive space at 6 GiB free.](https://raw.githubusercontent.com/davidtomofficial/Windows-System-Administration/main/Docs/examples/devicecare-findings.png)

By default, DeviceCare flags memory use at **85% or higher** and free space **below 15 GiB**. It compares the original measurements before rounding for display. A missing or invalid reading stays **Unknown** so a technician knows to check again. The assessment leaves Windows settings and files unchanged.

[Compare all six example cases](docs/PROOF-PACKAGE.md#exact-expected-result) · [See how the report is built](src/Presentation.ps1)

## Where it’s going

The [development plan](TODO.md) calls for a Windows dashboard with keyboard navigation, screen reader support and a way to cancel a check. I plan to share results with [Technician Launchpad](https://github.com/davidtomofficial/Windows-System-Administration/tree/main/Launchpad) while keeping the decision to act with the technician.

**Want to help?** I welcome feedback on the report, accessibility and test cases for unusual readings. Email [david.tom@davidtomofficial.com](mailto:david.tom@davidtomofficial.com?subject=DeviceCare%20feedback) with a fictional example. Please keep real device reports private.

## Developer reference

Read the [permission and license notice](LICENSE.md) and [contribution guide](https://github.com/davidtomofficial/Windows-System-Administration/blob/main/CONTRIBUTING.md). Obtain written permission before using covered material unless an existing grant or law allows your use.

<details>
<summary><strong>Reproduce the example or inspect a local Windows PC</strong></summary>

Run these commands from the DeviceCare directory under your normal script policy. The [example script](examples/Invoke-SyntheticProof.ps1) uses fictional inputs and checks the expected results without inspecting your PC. The first command prints JSON. The optional second command writes a report and summary to a new directory.

```powershell
.\examples\Invoke-SyntheticProof.ps1
.\examples\Invoke-SyntheticProof.ps1 -OutputDirectory .\devicecare-example
```

For an authorized local assessment in Windows PowerShell 5.1, collect the Windows version, memory and system-drive readings, then build the report in memory.

```powershell
Import-Module .\src\DeviceCare.psm1 -Force
$snapshot = Get-DTODeviceCareSnapshot
$assessment = Get-DTODeviceCareFindings -Snapshot $snapshot
$assessment | ConvertTo-Json -Depth 8
$html = ConvertTo-DTODeviceCareHtml -Assessment $assessment
```

The collector omits names, serial numbers, domains, file paths and credentials. Review system details before sharing. The HTML stays in memory unless you save it. Each query has its own timeout. A finding applies only to the measured resource and does not authorize maintenance.

</details>

<details>
<summary><strong>Verify results and build the source package</strong></summary>

The [test record](docs/VALIDATION.md) and [example results](docs/PROOF-PACKAGE.md#verification-status) cover Windows Server 2022, Windows PowerShell 5.1 and PowerShell 7. Hands-on Windows 11 and accessibility testing are separate milestones.

```powershell
.\tests\Run-Checks.ps1
# Native collection requires a disposable or expressly authorized Windows host.
.\tests\Run-Checks.ps1 -Native
python .\tests\test_package.py
python .\tools\package.py --output DTO-DeviceCare-0.2.0.zip
python .\tools\package.py --verify DTO-DeviceCare-0.2.0.zip
```

Python builds and checks the source ZIP. The archive contains 20 selected files and an integrity manifest. Distribution as a signed installer is a separate step. The [asset record](brand/ASSET-PROVENANCE.md) documents the embedded artwork. The [future licensing proposal](https://github.com/davidtomofficial/Windows-System-Administration/blob/main/Docs/USAGE-CHECK-IN.md) is tracked under DTO-DC-021. This preview works offline with no usage reporting.

</details>
