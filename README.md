# Windows 11 patch assessment and remediation

**VA-001 resolved on 23 December 2026**  
Abdi Tadese Alemu

I resolved a Windows Update warning on `CLIENT01`, my Windows 11 Pro 25H2 virtual machine in Oracle VirtualBox. The challenge was getting the updates to download while keeping the VM connected to my Active Directory lab.

[Read the assessment report (PDF)](./004-Report/VA-001-Assessment-Report.pdf) or [review the remediation tracker (Excel)](./003-Analysis/VA-001-Remediation-Tracker.xlsx).

## Why the downloads stayed at 0%

Windows reported no internet access inside the VM. In VirtualBox, I found that Adapter 1 was connected to `ADLAB`, an internal network.

I had already taken a snapshot called `VA-001-Before-Remediation`. I left Adapter 1 on `ADLAB` and enabled network address translation (NAT) on Adapter 2. Once I confirmed internet access inside `CLIENT01`, I installed the available Windows and .NET Framework updates.

## How I verified the fix

| Check | Before or during installation | After installation | Screenshots |
| --- | --- | --- | --- |
| OS build from `winver` | `26200.8037` | `26200.10253` | 01 and 05 |
| Windows Update | Important security updates missing | “You’re up to date” | 02 and 06 |
| Installation | Updates in progress | Update history confirmed installation | 03 and 04 |

Update history listed three quality updates installed on 23 December. The March package `KB5079473` showed the original build. I matched the new build to the December Windows update `KB5143899` and confirmed that the .NET Framework security update `KB5137282` also installed successfully.

After the first restart, `winver` already showed the new build. **I kept the finding open** because Windows Update still said “Restart required.” I restarted the VM again and ran a fresh check before closing the finding.

The [evidence log](./001-Evidence/) and [six screenshots](./002-Screenshots/) document the checks above.

## Lab cleanup and scope

After verification, I shut down `CLIENT01` and disabled the temporary NAT adapter. Adapter 1 remained on `ADLAB`.

The result applies to the updates Windows Update offered this VM on the review date. I did not run a separate vulnerability scan or test individual CVEs.
