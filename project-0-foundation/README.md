# Project 0: Lab Foundation

## Objective

Build a lab host that can run a full Microsoft infrastructure environment (domain controllers, file servers, clusters) on a Windows 11 Home PC, plus an Azure subscription with cost guardrails and a GitHub repo to document every project.

## Architecture

```
Windows 11 Home PC (32 GB RAM, ~1 TB SSD)
└── VMware Workstation Pro (free for personal use)
    └── HV-HOST: Windows Server 2025 Datacenter Evaluation
        ├── 4 vCPU, 20 GB RAM, 100 GB thin-provisioned NVMe disk, UEFI, NAT
        ├── Nested virtualization enabled (VT-x / AMD-V passed through)
        └── Hyper-V role installed
            └── Lab VMs for Projects 1 to 4 run here
```

## What I built

| Component | Configuration | Why |
| --- | --- | --- |
| Hypervisor on the PC | VMware Workstation Pro | Windows 11 Home cannot run Hyper-V |
| HV-HOST VM | Windows Server 2025 Datacenter Evaluation (Desktop Experience), 4 vCPU, 20 GB RAM, 100 GB thin disk | Acts as the Hyper-V host for every later lab |
| Nested virtualization | "Virtualize Intel VT-x/EPT or AMD-V/RVI" enabled on the VM | Lets Hyper-V run inside a VMware VM |
| Hyper-V | Installed with `Install-WindowsFeature`, verified with `Get-VMHost` | The virtualization platform the projects are built on |
| Azure guardrails | Monthly budget with email alerts at 50%, 80% and 100% | No surprise bills while learning |
| Tooling | PowerShell 7, Az module, Azure CLI, Bicep, Git, VS Code | Same toolset used in production Microsoft shops |

## Why nested virtualization

I first checked whether the PC could host Hyper-V directly:

1. `systeminfo` reported "A hypervisor has been detected", which confirmed CPU virtualization was already on (Virtualization-based security and Memory integrity were using it).
2. The PC runs **Windows 11 Home**, which does not include the Hyper-V feature.
3. Dual-booting Windows Server needed about 270 GB free; the drive had about 122 GB free.

Rather than buy an upgrade or new hardware, I ran Windows Server as a VM in VMware Workstation Pro and enabled nested virtualization so Hyper-V runs inside it. This keeps the daily-use PC untouched and costs nothing.

## How to reproduce

1. Install tools on the PC:
   ```powershell
   winget install --id Microsoft.PowerShell -e
   winget install --id Microsoft.AzureCLI -e
   winget install --id Git.Git -e
   winget install --id Microsoft.VisualStudioCode -e
   ```
2. Turn off Memory integrity (Windows Security > Device security > Core isolation) and the Windows hypervisor, then restart, so VMware can pass virtualization through:
   ```powershell
   bcdedit /set hypervisorlaunchtype off
   ```
3. Install VMware Workstation Pro (Personal Use) from the Broadcom support portal.
4. Create the VM: Windows Server 2025, UEFI, 4 cores, 20 GB RAM, NAT, 100 GB NVMe disk (not preallocated). In Processors, enable "Virtualize Intel VT-x/EPT or AMD-V/RVI". Attach the Windows Server 2025 evaluation ISO.
5. Install Windows Server 2025 Datacenter Evaluation (Desktop Experience), then VMware Tools (Typical).
6. Rename and install Hyper-V:
   ```powershell
   Rename-Computer -NewName HV-HOST -Restart
   Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart
   ```
7. Verify:
   ```powershell
   Get-VMHost | Select-Object ComputerName, VirtualMachinePath
   ```
8. Set lab folders:
   ```powershell
   New-Item -ItemType Directory C:\Lab\VMs, C:\Lab\VHDs, C:\Lab\ISO
   Set-VMHost -VirtualMachinePath C:\Lab\VMs -VirtualHardDiskPath C:\Lab\VHDs
   ```
9. Take a VMware snapshot (`P0-clean-hyperv`) as a rollback point.

## Problems I hit and how I fixed them

| Symptom | Root cause | Fix |
| --- | --- | --- |
| Hyper-V requirements not listed in `systeminfo` | A hypervisor was already running (Virtualization-based security / Memory integrity) | Not an error: it confirms virtualization is enabled |
| Hyper-V feature query returned nothing | Windows 11 Home has no Hyper-V | Ran Windows Server in VMware Workstation with nested virtualization |
| `az login` failed with AADSTS50076, "No subscriptions found" | The directory requires MFA, and the default login did not complete it | `az login --tenant <tenant-id>` to trigger the MFA prompt |
| `git commit` failed: "Author identity unknown" | Git user name and email were never set | `git config --global user.name` and `user.email` |
| `git push` rejected with GH007 | GitHub blocks pushes that would publish a private email | Switched to my GitHub no-reply address and ran `git commit --amend --reset-author --no-edit` |
| `Get-Volume` "not recognized" | Ran a PowerShell cmdlet in Command Prompt | Ran it in PowerShell instead |

## What I'd do differently in production

- Run Hyper-V on bare-metal servers, not nested, for performance and support.
- Use licensed Windows Server, not the 180-day evaluation.
- Manage Azure budgets and policies with infrastructure as code rather than the portal.

## Skills

Windows Server 2025, Hyper-V, nested virtualization, VMware Workstation, PowerShell, Azure CLI, Azure Cost Management, Entra ID MFA, Git, GitHub
