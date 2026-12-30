# DTO Imaging & Provisioning

DTO Imaging & Provisioning helps technicians check what changed on a Windows PC during setup. This **read-only PowerShell preview (0.2.0)** compares two workstation snapshots and produces an offline HTML report. It also lists services, inventories [local profiles](docs/PROFILE-INVENTORY.md) and reads names and indexes from Windows image (WIM) files.

[Project overview](https://davidtomofficial.com/windows-imaging-provisioning/#personal-development) · [PowerShell source](src/) · [Tests](tests/) · [Windows validation](docs/VALIDATION.md) · [Roadmap](TODO.md)

## Compare selected workstation observations

In the [fictional before-and-after example](docs/PROOF-PACKAGE.md), the Windows version changes, two processors appear in a different order and the second snapshot lacks a BIOS version. The [comparison module](src/DTOSnapshotComparison.psm1) checks seven fields.

| Result | What the technician sees |
| --- | --- |
| **1 changed** | The report shows the previous and current Windows versions. |
| **5 unchanged** | The operating system name, architecture, manufacturer, model and processor names match despite the different processor order. |
| **1 unknown** | The missing BIOS version calls for follow-up. |

[Try the handoff exercise](https://davidtomofficial.com/would-you-hand-off-this-pc/) · [First snapshot](examples/fixtures/workstation-before.json) · [Second snapshot](examples/fixtures/workstation-after.json) · [Expected result](examples/expected/workstation-summary.json)

**Next steps** include verifying that both snapshots belong to the same PC, checking required applications and peripherals, and recording technician signoff after a Windows 11 trial. Technicians decide when a device is ready for handoff.

**Want to help?** Email David Tom at [david.tom@davidtomofficial.com](mailto:david.tom@davidtomofficial.com) to suggest a handoff check, discuss testing or request permission to contribute. Describe the scenario with fictional data and keep device reports private. Read the [contribution rules](https://github.com/davidtomofficial/Windows-System-Administration/blob/main/CONTRIBUTING.md) and [permission notice](LICENSE.md) first.

## Technician download and setup

The [technician downloads](https://davidtomofficial.com/windows-imaging-provisioning/#technician-download) are separate Windows builds for authorized owner testing. The public source ZIP contains the review tools and examples.

<details>
<summary>Windows 11 setup, application choices and recovery instructions for authorized testers</summary>

Start at the Windows 11 Pro x64 desktop after reset and initial Windows setup. The private page lists the Azure-signed installer, portable ZIP and Standard offline trial disc (ISO). Staff rollout requires the live DTO access service, managed publisher trust and a full post-reset trial.

1. **Sign in and download.** Sign in on the DTO website and open the private technician page. Use the authorized Microsoft account for the SharePoint library. For standalone owner testing, download the three **Standard offline kit** parts and `VERIFY-AND-JOIN.txt` individually into one local folder. For authorized testing of the managed launcher, choose the signed **Windows installer (MSI)** or **portable ZIP**.
2. **Verify the download.** For the Standard kit, keep the original part names and run the verification block in `VERIFY-AND-JOIN.txt` from 64-bit Windows PowerShell in that folder. It verifies each part and joins the ISO. For the MSI or ZIP, run `Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\Downloads\your-download.msi'` with the actual path and compare the result with the private page.
3. **Open the signed build.** For Standard kits from 0.9.263 onward, mount the verified ISO and open 64-bit Windows PowerShell at the mounted drive root. Run the complete block from `START-HERE.txt`. It checks the Chrome and VLC installers on the disc, extracts the dashboard to a local folder, and prints the path to its launcher. Keep the disc mounted for preparation. For earlier kits, follow their bundled start guide. For the managed MSI, search Start for **DTO Imaging & Provisioning** after installation. For the managed ZIP, choose **Extract All** and open `Start-StaffImaging.cmd`. The launcher requires managed DTO access settings, Windows publisher trust and the Microsoft account approved by the DTO owner.
4. **Check the PC and prepare files.** Select the released **Standard standalone** profile and choose **Check this PC**. Use **Check and prepare files** for online downloads. For Standard kits from 0.9.263 onward, choose **Prepare local files** and select the mounted drive. For earlier discs, select the copied installer folder from the bundled start guide. For other approved local installers, select the folder containing those files.
5. **Set up apps and check handoff.** Use **Set up prepared apps** to review each attended Chrome or VLC installation. When available, use **Check handoff from this preparation** to connect the review to the files you prepared. Resolve the required findings and verify the approved apps as the intended Windows user before recording signoff.
6. **Keep the report and verify delivery.** Open the readable report in **Activity** and keep it on the PC. Use **Save status summary** for the limited JSON. If it says **Saved for sync**, check the approved private SharePoint folder. If sync stalls, use the copy-path action in Activity and upload the saved JSON to that folder. Download a separate copy and choose **Verify received summary**.

To resume interrupted file preparation, use the package and profile that started it. If Chrome preparation stops for disk space, free the required space, keep the approved installer in the same folder, and choose **Resume file preparation** in Activity. The private page retains earlier signed downloads and the earlier unsigned owner preview for those runs. The unsigned preview uses **DTO Imaging & Provisioning (Owner Preview)** from Start or `technician\Start-Imaging.cmd` from its ZIP. Before replacing an MSI, let active tasks finish, close the dashboard, and remove the earlier version in **Settings → Apps → Installed apps**.

In 0.9.194 and later, use **Activity → Open report by run ID** to reopen a supported interruption report after it drops out of recent tasks. You can also select **Open report from summary** and choose a verified local JSON copy. The full report stays on the PC.

For installers in a synced SharePoint or OneDrive folder, choose **Always keep on this device** in File Explorer. Once the files are available, choose **Prepare local files** in DTO and select the folder. If Activity says a staged installer lost its Windows security zone, keep the original report and start a new preparation with an approved copy. The private download page and `technician\USER-GUIDE.txt` cover publisher downloads, retries and handoff review.

### Which software can I set up?

**Standard standalone** selects Google Chrome Enterprise and VLC. Use **Set up prepared apps** to check whether an attended installation is available for this PC. The Enterprise plan lists 16 applications and nine capability, dependency and hardware checks. Select a client profile in **Software plan** to see what applies.

| Enterprise selection | How to finish setup |
|---|---|
| Google Chrome Enterprise | Keep an existing installation for review. If Chrome is missing, a new client profile uses Google’s verified Windows x64 publisher download. To adopt this source in an earlier profile, save a new revision. |
| VLC | Prepare verifies the pinned installer. Use the saved readiness check before starting attended setup. |
| Firefox ESR, 7-Zip, Teams, OneDrive, LibreOffice, Zoom Workplace, Notepad++, Audacity, OBS Studio, Visual Studio Code, Bitwarden and TeamViewer | Online preparation can retrieve publisher files. Open the preparation report for their locations and follow the publisher’s deployment instructions. For a portable per-user 7-Zip command line, use **Tools**. |
| Microsoft 365 Apps and Adobe Creative Cloud | Open the publisher page and use the client’s authorized account and deployment package. |
| Edge PDF reader, five runtime dependencies and three manufacturer tools | Check the existing PDF capability, application dependencies and device manufacturer before deciding what the PC needs. |

</details>

## Authorized development use

Obtain explicit written permission for covered software unless an existing license, agreement or law permits use. Work from this component directory under normal script execution policy. The [fictional example](examples/Invoke-SyntheticProof.ps1) runs in Windows PowerShell 5.1 or PowerShell 7 and checks its output against the expected JSON. By default it writes no files and collects no device data.

```powershell
.\examples\Invoke-SyntheticProof.ps1
```

<details>
<summary>Read local workstation, service and Windows image data</summary>

On a Windows computer you are authorized to inspect, select a local image and index. Windows image inspection uses DISM, which may require elevation and write diagnostic logs. The module leaves elevation to the operator.

```powershell
Import-Module .\src\DTOImaging.psm1 -Force
$device = Get-DTOWorkstationSnapshot
$services = Get-DTOServiceSnapshot
$image = Get-DTOImageReview -ImagePath 'C:\Images\install.wim' -Index 1
$html = ConvertTo-DTOReviewHtml -Review ([pscustomobject]@{
    Device = $device
    Services = $services
    Image = $image
})
```

- Workstation snapshots use schema 2 with per-section coverage. Computer names require `-IncludeComputerName`. A partial inventory cannot establish absence. A stopped service alone does not establish a fault.
- Supply a nonempty local `.wim` file on a fixed or removable drive with no reparse points in its path. The command reads index metadata without mounting the image, applying it or changing partitions. Add `-ComputeSha256` to calculate a full-file hash. Verify authenticity, licensing and compatibility separately. Size and timestamp checks do not lock a file against concurrent changes.
- The report stays in memory as an HTML string. Review device, service and image names before saving or sharing it. The preview sends no reports or periodic check-ins.

</details>

<details>
<summary>Compare two trusted snapshots with PowerShell</summary>

Keep the originals and select the intended pair of schema 2 snapshots yourself. Use trusted local objects for the comparison.

```powershell
Import-Module .\src\DTOImaging.psm1 -Force
Import-Module .\src\DTOSnapshotComparison.psm1 -Force
# $before and $after are separate Get-DTOWorkstationSnapshot results.
$comparison = Compare-DTOWorkstationSnapshot -Before $before -After $after
$comparison.Rows | Select-Object Source, Field, State, BeforeValues, AfterValues
$html = ConvertTo-DTOReviewHtml -Review $comparison
```

Missing, partial, duplicate or contradictory source records leave the affected field unknown. Text comparisons are exact. Processor order is ignored but repeated names count. The module preserves both UTC timestamps, flags equal times and rejects reversed order. It omits computer names, serials, paths and unrecognized fields.

`ComparisonComplete` covers only the seven fields above. `SameDeviceVerified`, `DeploymentAccepted` and `ChangesAllowed` stay false. See the [comparison rules and worked example](https://github.com/davidtomofficial/Windows-System-Administration/blob/main/Docs/WORKSTATION-COMPARISON.md) for DTO-WSA-010, DTO-IMG-004 and DTO-IMG-007.

</details>

<details>
<summary>Checks and packaging</summary>

Run native checks only on an authorized, disposable Windows lab machine.

```powershell
.\tests\Run-Checks.ps1
# Creates and removes a synthetic text-file WIM.
.\tests\Run-Checks.ps1 -Native
.\tests\Run-ProfileChecks.ps1
# Reads profile metadata on the authorized Windows test host.
.\tests\Run-ProfileChecks.ps1 -Native
python .\tests\test_package.py
python .\tools\package.py --output DTO-Imaging-0.2.0.zip
python .\tools\package.py --verify DTO-Imaging-0.2.0.zip
```

The allowlist in `tools/package.py` selects source, tests, documentation and `LICENSE.md` for the archive and its `MANIFEST.json`. Python 3.9+ handles packaging. The Windows observation scripts run without Python. Verify publisher trust and deployment readiness separately from package integrity.

[Migration scope](docs/MIGRATION.md) · [Windows administration plan](https://github.com/davidtomofficial/Windows-System-Administration/blob/main/Docs/DTO-WINDOWS-ADMIN-TODO.md) · [Future licensed-build requirements (DTO-IMG-014)](https://github.com/davidtomofficial/Windows-System-Administration/blob/main/Docs/USAGE-CHECK-IN.md)

</details>
