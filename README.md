# Windows 11 patch assessment and remediation

**VA-001 · Resolved on 23 December 2026**  
Abdi Tadese Alemu · `CLIENT01` · Windows 11 Pro 25H2 · Oracle VirtualBox

Windows Update flagged missing security updates on `CLIENT01`, and downloads stalled at 0%. I restored internet access, installed the Windows and .NET Framework updates, and verified the build change from **26200.8037** to **26200.10253**.

**I kept the case open after the first restart.** The new build appeared in `winver`, but Windows Update still showed **Restart required**. After a second restart, I ran a fresh check and closed the finding when Windows Update reported **You’re up to date**.

[Assessment report (PDF)](./004-Report/VA-001-Assessment-Report.pdf) · [Remediation tracker (Excel)](./003-Analysis/VA-001-Remediation-Tracker.xlsx) · [Case notes](./001-Evidence/)

## Restoring connectivity

Windows reported no internet access. In VirtualBox, I found that Adapter 1 connected the machine to `ADLAB`, an internal network without internet access.

I created the snapshot `VA-001-Before-Remediation` as a rollback point. I kept Adapter 1 on `ADLAB` and enabled network address translation (NAT) on Adapter 2 for internet access. Once I confirmed connectivity inside `CLIENT01`, I installed the available updates.

## Patch verification · 23 December 2026

|Check|Before or during installation|After installation|
|-|-|-|
|Windows build in `winver`|[01 · 26200.8037](./002-Screenshots/01-Windows-Build-Before.png)|[05 · 26200.10253](./002-Screenshots/05-Windows-Build-After.png)|
|Windows Update|[02 · Missing security updates](./002-Screenshots/02-Windows-Update-Before.png)|[06 · Up to date](./002-Screenshots/06-Windows-Update-After.png)|
|Installation|[03 · Updates in progress](./002-Screenshots/03-Windows-Update-In-Progress.png)|[04 · Update history](./002-Screenshots/04-Windows-Update-History.png)|

Update history listed both builds. The March entry (`KB5079473`) showed the original build. I matched the build in screenshot 05 to the December Windows update (`KB5143899`) in screenshot 04 and confirmed that the .NET Framework security update (`KB5137282`) also installed successfully.

**Scope.** I checked the updates Windows Update offered to this one lab machine on the review date. I did not run a vulnerability scan or verify individual CVEs.

**Network follow-up.** The report calls for disabling Adapter 2 to return the machine to `ADLAB` only. The available screenshots do not confirm the final adapter settings.

## Excel tracker tests · 29 December 2026

Could the tracker mark a case as resolved while a restart was still pending? I tested that condition and two other cases by changing one entry at a time on the **Case VA-001** worksheet. These tests changed only the spreadsheet. I restored the verified values between tests.

|Test|Change in Excel|Status in `F6`|
|-|-|-|
|[07 · Restart required](./002-Screenshots/07-Tracker-Restart-Required-Test.png)|Set `D13` to **Restart required** while the build matched.|Review needed|
|[08 · Incomplete installation](./002-Screenshots/08-Tracker-Incomplete-Installation-Test.png)|Set `D12` to **In progress** while Windows Update still read **Up to date**.|Review needed|
|[09 · Build mismatch](./002-Screenshots/09-Tracker-Build-Mismatch-Test.png)|Changed `D11` to `26200.8037` while the history entry in `E20` remained `26200.10253`.|Review needed|

[**10 · Final tracker status**](./002-Screenshots/10-Tracker-Final-Resolved.png)**.** With `26200.10253` in `D11`, **Installed** in `D12`, and **Up to date** in `D13`, the status in `F6` returned to **Resolved**.

<details>
<summary>How to reproduce the tracker tests</summary>

Open a copy of the workbook. Cell `F6` uses this formula.

```excel
=IF(AND(D12="Installed",D13="Up to date",D11<>"",D11=E20),"Resolved","Review needed")
```

1. Start with the values in screenshot 10. Confirm that `F6` reads **Resolved**.
2. Apply one change from the table. Confirm that `F6` reads **Review needed**.
3. Undo that change and confirm that **Resolved** returns. Repeat for the other two tests.

</details>

**Tracker limitation.** Two matching but incorrect build numbers could pass the formula check. To verify the numbers independently, compare the update history in screenshot 04 with the `winver` result in screenshot 05.



