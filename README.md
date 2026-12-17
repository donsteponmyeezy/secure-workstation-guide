# Two secure Windows 11 Pro workstations

Use this guide beside the keyboard. Label the PCs **A** (stays here) and **B** (handoff). Finish each numbered section on A, then repeat on B. Keep a separate private copy of the [checklist](#checklist) for each unit. Read this public page without signing in. Never put evidence, names, serials, keys, addresses or screenshots in this repository or its issues.

> **Before power-on** — Do steps 1 and 2 first. The baseline requires central logging from first boot. A normal USB install followed by installing an agent leaves a gap. If the logging package or deployment process is missing, stop at the sealed-device inventory. Security must resolve that gap before you proceed. A later green dashboard cannot prove earlier coverage.

[Target](#target) · [Inventory](#1-inventory) · [Prerequisites](#2-prerequisites) · [Firmware](#3-firmware) · [Windows](#4-windows) · [Encryption](#5-encryption) · [Hardening](#6-hardening) · [Handoff](#7-handoff) · [Identity](#8-identity) · [Remote access](#9-remote-access) · [Tools](#10-tools) · [Acceptance](#11-acceptance)

## Target

This is a public implementation guide for a two-person development environment. The private approved documents govern any difference. Secure Boot, firmware password, precise firewall rules and the additional tests below are implementation safeguards. They help enforce the required controls.

| Area | Required on each workstation |
| --- | --- |
| Computer | Dedicated physical Beelink SER5 MAX, Ryzen 7 7735U (8 cores, 16 threads), 24 GB LPDDR5, 500 GB NVMe. One per developer |
| OS and storage | Windows 11 Pro x64, TPM 2.0, full-volume BitLocker XTS-AES 256, organizational recovery escrow |
| Endpoint | Genuine Vanta Device Monitor under the assigned work email, Bitdefender real-time protection, automatic updates without security deferrals, enforced lock within 15 minutes and password on wake |
| Identity | One named developer per PC, no shared login. Team Keeper only, no browser password storage. Two registered Yubico Security Key C NFC devices per person |
| Access | Organization-owned and administered Tailscale network, hardware MFA, NLA, firewall on every profile, private RDP only, no session data transfer |
| Audit | From first boot, centrally readable sign-in/out, RDP sessions, every command and network request via the approved action logger |
| Source | Only these workstations, local SSH keys, organization GitHub IP allowlist, least privilege, continuous logging |
| Data | Synthetic development data only. No patient information, production data, production credentials or unapproved AI destinations |
| Mac | Display and input only, FileVault, lock within 15 minutes, automatic updates and remote wipe. No local project material, saved work passwords or vault exports |

## 1. Inventory

1. Keep each adapter, box and PC together. Photograph chassis and box labels privately. Match serials, CPU suffix **7735U**, RAM and storage against the order. Similar model names cover different components. Record any mismatch before erasing anything.
2. In each private equipment schedule record asset label, serial, configuration, recipient, date, accessories and two unique security-key labels. Use physical labels if keys lack printed serials. Keep primary and backup separate.
3. Gather monitor, HDMI cable, wired keyboard and mouse, power supply, isolated provisioning network and your trusted [Microsoft Windows 11 x64 USB](https://www.microsoft.com/software-download/windows11). Reuse it on both machines. If rebuilding, the Media Creation Tool erases the selected blank 8 GB or larger USB.
4. Confirm there is no data to preserve and that erasing the factory installation is authorized. Keep receipts and proof of license privately. Get the exact model's signed network drivers from [Beelink](https://www.bee-link.com/) on separate trusted media if needed. Disconnect unrelated disks.

## 2. Prerequisites

**Security administrator, before boot**

- Supply the approved provisioning image or unattended installation procedure, genuine signed action logger, collector destination, certificate enrollment, retention and access instructions. Verify the package signature or digest against a trusted independent reference. Do not embed credentials in installation media.
- Verify deployment on a reference system. Require logging at the first Windows boot, protected buffering during disconnects, replay without gaps and direct read access for Security. Confirm the scope of installer events with Security. If standard Microsoft media alone cannot meet this requirement, obtain the approved deployment method. Record any missed coverage as an exception for review.
- Issue separate work identities, Keeper team access and a restricted recovery folder, Vanta invitations, Bitdefender licenses and unique Windows licensing arrangements. Confirm background checks and confidentiality paperwork. Arrange a named provisioning operator if the second owner is absent.
- Prepare the organization-owned tailnet, device approval, key expiry and default-deny rules. Obtain a dedicated controlled public egress route for GitHub and a test resource with no project data. Do not grant project access yet.

**Operator** — Keep work repositories, project credentials and real data off both PCs throughout setup. Use the local console. Never reuse A's Windows image after account setup, recovery material, keys or device enrollment on B.

## 3. Firmware

1. Connect display, keyboard, mouse and the approved installer. Turn on and tap **Delete** for setup or **F7** for the boot menu if shown. Follow the actual splash screen if different. If Windows setup starts unexpectedly, document the first boot and resolve logging coverage before continuing.
2. Check reported CPU, RAM and SSD. Select **UEFI**, disable legacy/CSM if present, enable **AMD fTPM** (may be under Trusted Computing) and enable **Secure Boot** in standard Windows mode. Never clear TPM or delete Secure Boot keys as a shortcut.
3. Set a unique setup/supervisor password and escrow it in the restricted team vault. Use firmware updates only when approved for the exact board revision, with power stable and vendor instructions available. Do not guess by product name.
4. Save and exit. Use the one-time boot menu to select **UEFI USB**. Never disable Secure Boot to get around installer errors.

## 4. Windows

1. Follow the approved logging-enabled provisioning procedure. For interactive Microsoft Setup choose language, keyboard and **Install Windows 11**. If asked, enter the device's own Pro key or choose **I don't have a product key** when licensed digitally. Choose **Windows 11 Pro** if offered. An embedded key can silently select Home.
2. Choose the custom/clean installation path. **Irreversible** — confirm the asset label, target disk and approximate 466 GiB capacity of a nominal 500 GB drive. If more than one possible internal disk appears, stop. Delete partitions only on the confirmed target until it shows one unallocated space. Select it and choose **Next**. After restart boot Windows Boot Manager and put it first in firmware.
3. Use the approved work enrollment. For approved local setups on Pro, choose **Set up for work or school → Sign-in options → Domain join instead** if available. Create the assigned named account with a unique strong password. If unavailable, request the managed setup path. Never bind the PC to a personal cloud account or restore personal backups. Use only approved named elevation for administrative tasks.
4. Confirm first-boot events arrived centrally before proceeding. Open **Settings → System → Activation**. Require **Windows 11 Pro** and **Active**. If Home, activate Home first and use **Upgrade your edition of Windows → Change product key** with an authorized Pro upgrade or **Open Store** with an approved purchasing identity. Restart and recheck. Each PC needs its own entitlement. If setup requires a personal account or activation fails, stop for licensing support. [Microsoft upgrade instructions](https://support.microsoft.com/en-us/windows/upgrade-windows-home-to-windows-pro-ef34d520-e73f-3198-c525-d1a218cc2818).
5. Open **Start → Terminal (Admin) → Windows PowerShell**. Run these read-only checks locally. Keep outputs private.

```powershell
Get-CimInstance Win32_Processor | Select-Object Name,NumberOfCores,NumberOfLogicalProcessors
Get-CimInstance Win32_PhysicalMemory | Select-Object Capacity,SMBIOSMemoryType,PartNumber
Get-Disk | Select-Object Number,FriendlyName,BusType,Size
Get-CimInstance Win32_OperatingSystem | Select-Object Caption,OSArchitecture
Get-Tpm | Select-Object TpmPresent,TpmReady
Confirm-SecureBootUEFI
manage-bde -status C:
```

Expect 7735U, 8/16, installed memory totaling 24 GiB, NVMe around 500 billion bytes, Pro 64-bit and all three booleans true. Confirm LPDDR5 with the exact part specification if firmware reports unknown. Open **tpm.msc** and check **Ready** and **Specification Version 2.0**. In **msinfo32** confirm UEFI and Secure Boot On. Investigate any unknown storage bus or hardware mismatch before continuing.

## 5. Encryption

1. Read the status above before changing anything. If already fully encrypted with XTS-AES 256, confirm full-volume history, TPM, recovery escrow and protection. If encryption is partial, uses another cipher, has an unknown key destination or says used space only, **stop**. Policy changes do not convert existing encryption. Security must approve re-provisioning or controlled decrypt/re-encrypt on an isolated empty PC with verified recovery access. Never decrypt a working machine by default.
2. On a fully decrypted PC open **gpedit.msc → Computer Configuration → Administrative Templates → Windows Components → BitLocker Drive Encryption → Choose drive encryption method and cipher strength (Windows 10 [Version 1511] and later)**. Enable and set OS and fixed data drives to **XTS-AES 256-bit**. Apply, then run `gpupdate /force`. Resolve conflicting managed policy with the administrator.
3. Open **Control Panel → System and Security → BitLocker Drive Encryption → Turn on BitLocker**. Use TPM protection. Save the recovery password through the approved secure escrow process into a separate team Keeper record for that asset, with its protector ID. Use only approved protected removable storage if a file is required. Never save to personal cloud storage, ordinary USB, chat or a logged terminal.
4. Have a second authorized custodian verify retrieval and key ID privately. Choose **Encrypt entire drive**, **New encryption mode**, run the system check, reboot and wait on AC power. Securely retire any temporary escrow media under policy. Cover every fixed data volume if present.
5. Check again after reboot. Do not display the recovery password in logs.

```powershell
manage-bde -status C:
(Get-BitLockerVolume -MountPoint C:).KeyProtector | Select-Object KeyProtectorType,KeyProtectorId
```

Require **Fully Encrypted**, **100%**, **XTS-AES 256**, **Protection On**, TPM-backed protector and a **RecoveryPassword** protector matching escrow. A green encryption badge alone cannot establish this. [Policy details](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/configure) · [Recovery operations](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/operations-guide).

## 6. Hardening

Run elevated at the physical console. Use Windows PowerShell 5.1 for these examples. Run one block at a time and stop on any error. If policy is managed centrally, have the administrator deploy the equivalent and verify effective settings. Leave **Settings → System → Remote Desktop** off until step 9.

1. **Audit** — confirm the provisioning baseline is already active. In **secpol.msc → Advanced Audit Policy Configuration → System Audit Policies**, verify Logon success and failure, Logoff success, and Detailed Tracking → Process Creation success. Use these commands to apply any missing settings and report earlier gaps.

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Logoff" /success:enable
auditpol /set /subcategory:"Process Creation" /success:enable
wevtutil sl Security /ms:1073741824
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True -DefaultInboundAction Block
Get-NetFirewallProfile -PolicyStore ActiveStore | Select-Object Name,Enabled,DefaultInboundAction
```

2. Under **gpedit.msc → Computer Configuration → Administrative Templates**, enable **System → Audit Process Creation → Include command line in process creation events** and **Windows Components → Windows PowerShell → Turn on PowerShell Script Block Logging**. Configure equivalent logging for any additional shell. Restrict access to logs. Keep secrets out of command lines and scripts. Windows events alone cannot capture all commands and network requests. Confirm the approved action logger and forwarder are healthy.
3. **Lock** — in **secpol.msc → Local Policies → Security Options → Interactive logon: Machine inactivity limit**, enter **900** seconds. Under **Computer Configuration → Administrative Templates → System → Power Management → Sleep Settings**, enable requiring a password on wake for plugged-in and battery modes where present. Set a 15-minute screen saver with logon on resume. Run `gpupdate /force`, restart and physically test idle and wake.
4. **Patching** — open **Settings → Windows Update**, resume updates, install security and supported stable updates, reboot and repeat until current. Check Advanced options and effective organization policy for pauses or security deferrals. Keep automatic updates on. Check Device Manager for warnings. Use only verified matching drivers for unresolved hardware.
5. **Antivirus** — use the issued Bitdefender installer, update definitions, turn on real-time protection and run a scan. In **Windows Security → Virus & threat protection → Manage providers** confirm Bitdefender is active. Verify there are no unresolved alerts.
6. **Session limits** — under **Computer Configuration → Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Device and Resource Redirection**, enable the prohibitions for clipboard, drive, COM, LPT and supported Plug and Play redirection. Block WebAuthn redirection where available. Under **Printer Redirection**, enable **Do not allow client printer redirection**. Under **Security**, require Network Level Authentication. Apply `gpupdate /force` and restart. Check the resulting policies with `gpresult /scope computer /v`.

## 7. Handoff

**A** — continue as its owner. **B** — stop here before transport. If owner enrollment was required earlier, stop at that earlier screen and complete the remaining work together. Never substitute another person's account.

- Confirm encryption, escrow, logging and physical inventory before handing over a provisioned unit. Record unfinished checks. Shut down fully. Transport the computer under personal control. Document custody and sign the private equipment schedule with the recipient. Keep recovery material and backup keys separate.
- At the console the recipient creates or activates their own named login. Change any approved one-time password immediately. Verify the owner can log on, elevation and recovery still work, then have IT retire temporary provisioning access. Check **Settings → Accounts → Other users** and local Administrators membership. Leave no shared or previous operator login.
- Each owner completes steps 8–11 personally with Security. Keep the PC offline from project systems until accepted. If the machine was transported unconfigured, start again at the first unfinished step.

## 8. Identity

1. On the PC use only the assigned company email for work services. In each browser disable offering, saving, autofilling and syncing passwords. Install the official Keeper desktop app and extension from the team invitation. Verify team vault access and keep passwords and minimum-scope tokens there.
2. At the physical PC register both Security Key C NFC devices separately with Keeper, Zoho, GitHub, the mesh identity provider and Google where used. In each account's security settings add a hardware security key, touch it when prompted, label it, then repeat for the spare. Test separate fresh sign-ins with each key before storing the backup separately. Use organization SSO for dependent services. Resolve unsupported factors with Security. Never enroll a personal synced passkey as a substitute.
3. From the assigned onboarding invitation install the genuine unmodified Vanta Device Monitor. Check the correct work email, unique device and current check-in on the administrator dashboard. Resolve stale or duplicate assignments. Leave it running. Do not copy enrollment from A to B.

## 9. Remote access

### Administrator and Mac owner

1. In **System Settings** on the Mac enable **Privacy & Security → FileVault**, **Lock Screen → require password immediately** with display off within 15 minutes on power and battery, **General → Software Update → Automatic Updates**, and **Apple Account → iCloud → Find My Mac**. Verify remote-wipe capability without triggering it.
2. Install Tailscale on both endpoints. Join the company network as members with hardware MFA. The administrator approves each device, checks expiry and records each pair's stable Tailscale IPv4 addresses privately. Never share a personal tailnet. Disable file sharing over the mesh and remove any broad allow-all policy.
3. Have the administrator permit only the assigned Mac to its paired PC on **TCP 3389** for remote access. Deny cross-pair access. Review grants and ACLs together because allows are additive. Never forward a router port, enable public sharing or allow a whole address range as a temporary fix.
4. Configure a dedicated, restricted [egress gateway](https://tailscale.com/kb/1103/exit-nodes) for the two workstations. The GitHub administrator must allowlist only approved **public exit addresses** in [organization IP settings](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/managing-allowed-ip-addresses-for-your-organization). A mesh address alone does not change internet traffic. Prevent direct IPv4 and IPv6 bypass and exclude Macs from this egress. Verify fail-closed behavior. If the plan lacks allowlisting, pause until a formal change is approved.

### Windows operator at the console

1. Confirm every firewall profile is enabled and blocks unsolicited inbound traffic. In **wf.msc → Inbound Rules**, review enabled rules including any broad port, application or service exceptions. Resolve conflicting managed rules first. Keep a local operator present. Never do this over an existing remote session.
2. Under **secpol.msc → Local Policies → User Rights Assignment → Allow log on through Remote Desktop Services**, explicitly restrict access to the assigned named user. Confirm no deny policy overrides the intended user. Check administrators too. Membership in Remote Desktop Users alone does not exclude administrators.
3. Disconnect other networks during the change if feasible. With the two known mesh IPv4 addresses ready, run the following **once** in elevated Windows PowerShell on English Windows. The first prompt takes this PC's address and the second takes its paired Mac's address. Never use LAN addresses. If a command fails, keep RDP off and resolve the error locally.

```powershell
$ErrorActionPreference = 'Stop'
$pc = [ipaddress](Read-Host 'This PC Tailscale IPv4')
$mac = [ipaddress](Read-Host 'Assigned Mac Tailscale IPv4')
foreach ($ip in @($pc,$mac)) {
  $b = $ip.GetAddressBytes()
  if ($b.Length -ne 4 -or $b[0] -ne 100 -or $b[1] -lt 64 -or $b[1] -gt 127) { throw 'Check mesh addresses' }
}
if ($pc.Equals($mac)) { throw 'Addresses must differ' }
$nic = Get-NetIPAddress -IPAddress $pc.IPAddressToString -AddressFamily IPv4
if ($nic.InterfaceAlias -notlike '*Tailscale*') { throw 'Verify Tailscale interface' }
$ts = 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server'
Set-ItemProperty -Path $ts -Name fDenyTSConnections -Value 1
Set-ItemProperty -Path "$ts\WinStations\RDP-Tcp" -Name UserAuthentication -Value 1
Get-NetFirewallRule -DisplayGroup 'Remote Desktop' -Direction Inbound | Disable-NetFirewallRule
New-NetFirewallRule -Name 'PairedMacRdp' -DisplayName 'Paired Mac TCP RDP' -Direction Inbound -Action Allow -Protocol TCP -LocalPort 3389 -LocalAddress $pc.IPAddressToString -RemoteAddress $mac.IPAddressToString -InterfaceAlias $nic.InterfaceAlias -Profile Any
Get-NetFirewallRule -PolicyStore ActiveStore -Name 'PairedMacRdp' | Get-NetFirewallAddressFilter
```

4. Verify the exact local and remote addresses, interface and port in **wf.msc → Monitoring → Firewall**. Confirm no other rule allows inbound RDP, including UDP. Reconnect to the approved network if needed. Only after review enable the listener from the console. Avoid toggling the Settings switch afterward because it can reopen built-in rules.

```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
```

5. Restart, verify effective firewall scope and NLA again. On the Mac install Microsoft **Windows App → Add PC**, enter the PC's mesh IPv4, select **Ask when required**, disable clipboard, folders, printers and device sharing. Verify the host certificate with the administrator before trusting it. Use the assigned login, for example `PCNAME\username` for a local account. Never save credentials on the Mac. Use the physical PC for key enrollment or prompts that fail under RDP.
6. Test the assigned pair, then the other Mac, then LAN access to the PC's LAN address with Tailscale disconnected. Only the first connection should succeed. Test harmless text both ways, file copy, mapped drives and printers. All transfer attempts must fail. Do not take screenshots or recordings of work on the Mac. If any check fails, disable the listener immediately at the PC and retest after repair.

<details>
<summary>Failure recovery only — turn off RDP at the local console</summary>


```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 1
```

</details>

 [Remote Desktop requirements](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remotepc/remote-desktop-allow-access).

## 10. Tools

**Do not clone yet.** Use a clean work profile without personal settings sync.

1. Install Git for Windows, Windows OpenSSH Client from Optional Features and the approved Node.js LTS release. Select Windows OpenSSH for Git. Confirm `git --version`, `ssh -V` and `node --version`. Use a normal owner PowerShell window for the following. Stop if the key filename exists. Use a unique passphrase held in Keeper. Do not enable SSH agent forwarding or export the private key.

```powershell
$email = Read-Host 'Your assigned work email'
git config --global user.email "$email"
git config --global user.name "$(Read-Host 'Your work display name')"
if (Test-Path "$HOME\.ssh\id_ed25519") { throw 'Existing key needs review' }
ssh-keygen -t ed25519 -C "$email"
```

2. Accept the default path only if unused. In **GitHub → Settings → SSH and GPG keys → New SSH key** register only the contents of `id_ed25519.pub` from this workstation. Verify the fingerprint privately. Authorize organization SSO only when granted. Verify GitHub host fingerprints against official documentation before first trust.
3. In a fresh profile run `git config --global --get core.excludesFile`. If unset, use the commands below. Otherwise append the same two patterns to the existing file without overwriting it.

```powershell
git config --global core.excludesFile "$HOME\.gitignore_global"
Add-Content -Path "$HOME\.gitignore_global" -Value @('.env','.env.*')
```

4. Enable approved secret scanning before committing. Ignore rules do not protect tracked or force-added files. Keep secrets in Keeper. Use approved runtime injection only, deny agent access to secret files and environment dumps, and keep credentials out of prompts, terminal output and logs.
5. Install approved local Claude Code and Codex clients from the vendors on the PC. Use the individual authorized accounts. Disable Anthropic model improvement, ChatGPT **Settings → Data Controls → Improve the model for everyone**, and separate Codex environment sharing/training. Have Security verify any plan-specific or missing controls, provider retention and data terms before use. Recheck on terms changes.
6. Capture each opt-out and account identity privately on the PC and deliver to Security. Allow only minimum necessary source and diffs via those two configured tools after approval. No external consumer chat pastes, model training, fine-tuning, unapproved cloud agents, third-party MCP servers or other providers. Any additional destination needs written authorization.

## 11. Acceptance

Run together with Security. Use dummy data and a scoped test resource for revocation. No production or project repository is required to test this.

1. On each PC sign out and back in, reconnect over RDP, run `whoami` and request an approved harmless test URL. Match timestamps and device identity at the central collector. Check Security events 4624/4634 and 4688, TerminalServices-LocalSessionManager Operational connect/disconnect events, PowerShell 4104 where applicable, and the action logger's command and request records. Confirm first-boot coverage and reconnect replay. Missing events block release.
2. Confirm Vanta shows **all five green on both PCs**. Check encryption, screen lock, antivirus, password manager and operating system updates individually. Compare the actual cipher and escrow IDs separately.
3. Test repository perimeter with a harmless restricted test resource. Verify access via the authorized workstation egress, denial outside it and denial with egress unavailable. Never put a work key or token on a Mac for testing.
4. Arrange recovery access and a maintenance window. One developer at a time, Security disables Zoho, Keeper access, test GitHub membership and mesh device access. Revoke sessions, tokens and SSH authorization as applicable. Confirm the live RDP connection drops, reconnection fails, test access ends and no cached credentials, keys or tokens remain outside the secured PC. Record results privately. If a session persists, isolate the PC and investigate. Restore approved access and repeat checks after restoration.
5. Confirm evidence delivery, signed equipment schedules and documented drill. Obtain explicit Security sign-off. Only then may the administrator grant role-scoped project membership. Clone by SSH on the assigned PC only. Maintain monitoring. Stop project work if a control fails.

## Checklist

Copy this table into a **private** record. Initial and date each cell only after observing a pass. Blank or unknown means stop at that gate.

| Evidence | A | B |
| --- | :---: | :---: |
| Labels, serial, model, keys and custody recorded | □ | □ |
| First-boot logging plan accepted before power | □ | □ |
| CPU, memory type, NVMe, TPM 2.0 and Secure Boot verified | □ | □ |
| Clean Windows 11 Pro x64 activated, updated and drivers healthy | □ | □ |
| XTS-AES 256 full volume, TPM and verified recovery escrow | □ | □ |
| Named owner only, idle and wake tests passed, Bitdefender active | □ | □ |
| Handoff signed, primary and backup keys tested, Keeper only | □ | □ |
| Mac hardened, paired RDP passes, other paths and transfer blocked | □ | □ |
| Administrator sees complete first-boot, sign-in, RDP, command and request logs | □ | □ |
| Egress allowlist tested and workstation-only SSH confirmed | □ | □ |
| Vanta encryption / lock / antivirus / vault / updates all green | □ | □ |
| AI controls and evidence accepted | □ | □ |
| Revocation drill documented and controls rechecked | □ | □ |
| Security release recorded before first project access | □ | □ |

Keep equipment under personal control. Report loss, theft or suspected compromise immediately and within 24 hours. On request or engagement end, coordinate access removal and return all issued items within seven days under the equipment agreement. Do not wipe a returned device without authorization.
