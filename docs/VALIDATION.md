# Validated facts and maintenance reference

This is the current evidence baseline, not a deployment log. Keep resource IDs,
account/customer names, local workstation paths, credentials and raw run output
out of the repository. New results should state what was tested and what remains
unproven, without retaining environment-specific identifiers.

## Evidence scope

Validated on plain Windows Server 2022 Datacenter Azure Edition, image
`20348.5773.261025`, using Standard_D2ds_v6 with one 110-GiB temporary NVMe disk.
No SQL Server or SQL IaaS extension was installed.

Both Microsoft executables were Authenticode Valid, version
`10.0.29553.1000 (WinBuild.160101.0800)`.

| Binary | Bytes | SHA-256 |
|---|---:|---|
| autoconfig.exe | 603528 | `81B32F4E45B0F85EF9A330ABDAEE2CFB83136F2E89C0100D5AC5580470C5FBC5` |
| autoconfigw.exe | 607624 | `85BD5B5E55DEF442B1826978818180FA5D815B32E9C2AEB20CCD88257A2AB8A4` |

These results apply to the tested builds and configurations. They do not
establish a support commitment, API stability or behavior on other platforms.
Microsoft binaries, disassembly and raw cloud evidence are not redistributed.

### Extension configuration

Use `typeHandlerVersion: '0.1'` with `autoUpgradeMinorVersion: true`.
The validated installed handler was `0.1.1.1`, with the signed binaries and hashes
listed above. Azure rejects that four-part package version as a deployment
`typeHandlerVersion`; retain the two-part request.

The current nested deployment passed initial and identical repeat configuration
with a fresh runTag. The repeat preserved the marker hash and partition layout.
Two further deallocation/start cycles followed guarded RAW resets: one recovered
the volume and parent/data/log folders; the other recovered a volume with an
empty REG_MULTI_SZ VolumePaths value and no tempdb folder. Both cycles confirmed
PowerState/deallocated before start and unchanged managed-command start/end
timestamps afterward. Volume-only on-demand provisioning also passed after a
separate guarded RAW reset. These lifecycle checks used D:/SQLTemp/64-KiB.
The General-purpose portal preset passed initial provisioning as described below.

## Native configuration contract

Registry key: `HKLM\SYSTEM\CurrentControlSet\Control\AutoConfig`.

| Name | Registry type | Example |
|---|---|---|
| PhysicalDiskModel | REG_MULTI_SZ | Microsoft NVMe Direct Disk v2 |
| VolumeDriveLetter | REG_SZ | D |
| VolumeLabel | REG_SZ | SQLTemp |
| VolumePaths | REG_MULTI_SZ | `\tempdb`, `\tempdb\data`, `\tempdb\log` |
| VolumeClusterSize | REG_DWORD | 65536 |
| VirtualDiskStripeSize | REG_DWORD | 65536 |

VolumePaths may be omitted. VirtualDiskStripeSize may be omitted for a single
disk, but is required for multiple disks. The health checker accepts those
omissions, validates types of present values and counts matching physical disks
as well as exposed disks. Storage Spaces can hide the original disks from
Get-Disk and expose a virtual disk named after the volume instead. The deployment
script still writes all six values explicitly.

### Optional-setting validation

Checks used the same Windows Server 2022 image with Standard_D2ds_v6 (one 110-GiB
disk) and Standard_D16ds_v6 (two 440-GiB disks):

| Scenario | Result |
|---|---|
| Single disk, VolumePaths absent | RAW disk formatted; no tempdb folders; health passed |
| Single disk, VirtualDiskStripeSize absent | RAW disk formatted; parent/data/log folders created; health passed |
| Single disk, both absent | RAW disk formatted without tempdb folders; health passed |
| Single disk, both absent, guarded RAW reset then deallocation/start | Native boot recovery succeeded; both registry values remained absent; health passed |
| Present optional values changed to REG_SZ | Health rejected each wrong type |
| Required VolumeLabel removed | Health rejected the missing required value |
| Two RAW disks, VirtualDiskStripeSize absent | Native returned zero but created no SQLTemp volume; log reported `The VirtualDiskStripeSize was not specified.` |
| Two disks, stripe restored to 65536 | Native created a Simple Storage Spaces virtual disk with two columns and 65536-byte interleave; NTFS/64-KiB volume and health passed |
| Initialized two-disk volume, stripe removed | Health reported missing VirtualDiskStripeSize |
| Initialized two-disk volume, stripe restored and VolumePaths removed | Native invocation and health passed; omitted setting remained absent |

Boot recovery inspection did not run native AutoConfig on demand or repair
folders. Multi-disk lifecycle recovery and fresh multi-disk provisioning with
VolumePaths omitted were not tested.

### Folder paths

- Native code constructs `\??\<letter>:<entry>` without inserting a separator.
  `tempdb\data` therefore produces the incorrect `\??\D:tempdb\data`.
- Every native entry must start with `\`. Missing ancestors must be listed
  before children: creation is not recursive.
- The public script accepts safe relative paths or full paths on the configured
  drive, then derives case-insensitive, deduplicated parent-first native entries.
  UNC/device paths, drive-relative/root paths and mismatched drives are rejected.
- Paths with a missing parent fail with `0xC000003A`
  (STATUS_OBJECT_PATH_NOT_FOUND). Initial relative-path failures were configuration
  errors, not evidence that native AutoConfig ignores VolumePaths.
- A wrong REG_SZ/REG_DWORD VolumePaths type prevented RAW provisioning in tests.
  Removing VolumePaths allowed provisioning. An empty REG_MULTI_SZ also passed
  on-demand provisioning and native boot recovery.

### Execution and diagnostics

- `autoconfig.exe` is a native boot image, invoked through BootExecute.
  Never launch it as a normal Windows process.
- `autoconfigw.exe` is the on-demand Win32 executable. It handles directories
  even when no uninitialized disk is selected.
- Native directory creation uses one NtCreateFile per entry, with FILE_OPEN_IF
  and FILE_DIRECTORY_FILE. Existing directories can be reopened idempotently.
- Errors and successes are written to
  `C:\Windows\Logs\Autoconfig\autoconfig.log`, not stdout/stderr.
  FILE_OVERWRITE_IF replaces the log on every invocation.
- Exit code 0 can accompany registry/provisioning/directory failure. Always verify
  storage and folder postconditions; never restore a folder-creation fallback
  that could mask native failure.

Static trace points for the tested x64 build (image-relative addresses):
Win32 directory routine `0x3c7c..0x3e0d`, boot-native directory routine
`0x3738..0x38c9`, Win32 log initialization `0x477c..0x4940`.
Revalidate these addresses and behavior if the binaries change.

## Verified behavior

| Scenario | Result |
|---|---|
| Initial Bicep provisioning | Native NTFS/SQLTemp/64-KiB volume and parent/data/log folders; DVD moved off D: |
| Identical redeployment with fresh runTag | Managed command reran; initialized disk skipped; marker hash and partition layout preserved |
| Same drive, changed folder parameters | New folders created natively; old folders/data retained |
| Change initialized D: to T: | Safely rejected before guest registry/BootExecute, marker or layout changes |
| T: provisioning after approved disposable-disk RAW reset | Successful with changed folder names |
| D: and T: deallocation/start | Markers disappeared; native boot code reconstructed volume and folders |
| Explicit RAW reset followed by T: deallocation/start | Volume and folders reconstructed from verified RAW storage |

Three explicit deallocation/start cycles confirmed PowerState/deallocated before
start. No guest restarts, Bicep redeployment, on-demand AutoConfig call or folder
repair occurred between reset/start and inspection. Managed-command start/end
timestamps and typed guest configuration remained unchanged across each cycle.
The OS disk's identity, size and partition style were unchanged.

Native code was the sole folder creator. Inspection and health checks did not
repair storage. RAW resets were limited to the verified temporary disk with no
active pagefile on it. Approved disposable resources were deleted and absence
confirmed after testing.

Changing a drive parameter is not migration. A failed managed command can retain
attempted Azure parameters while guest configuration remains unchanged. Do not
interpret a failed deployment as a successful drive change, or use a destructive
lab reset as a production migration procedure.

## Invariants for future changes

- Read the existing VM's region in the entry template and pass it into the
  configuration module. The VM's region can differ from its resource group's.
  Do not restore a user-supplied location parameter or redeploy the VM itself.
- Use collection functions such as `first(skip(...))` in portal expressions.
  The CreateUiDefinition converter rejects ARM-style `split(...)[n]` indexing.
- Keep a single set of optional drive/label overrides; blank fields follow the preset.
  Do not rely on reactive TextBox defaults: the portal retains initialized values.
  Preserve entered overrides when switching presets; clearing them uses the preset.
  Folder controls use independent literal defaults per workload: SQL starts with
  Custom folders (`tempdb\data;tempdb\log`), General purpose with No folders.
  Keep only custom/no-folder choices and remember each workload's edits.
  No folders must produce `[]`, not an array containing an empty string.
  No-folder provisioning and boot recovery passed on the single-disk evidence
  baseline. Guard numeric dropdown initialization before parsing advanced values.
  Advanced overrides affect outputs only while enabled; the effective-settings
  summary must reflect the same values. Both presets default to 64 KiB NTFS
  allocation and 64 KiB stripe size; Advanced retains smaller allocation units. Portal retry tags are
  generated automatically; neither preset configures applications or permissions.
- Preserve unrelated BootExecute entries and ordering; add autoconfig only once.
- Keep folder normalization in the guest script so CLI, portal and manual
  invocation share validation. Rebuild ARM whenever the embedded script changes.
- On a free/DVD letter, require matching non-system NVMe disks to be RAW, online
  and writable. During an existing-volume refresh, refuse matching RAW, offline
  or read-only disks to avoid additional provisioning.
- Reject foreign volumes and incompatible filesystems/allocation sizes. A matching
  label alone is not proof that storage belongs to this project.
- Check existing path components for files/reparse points before native execution
  on an existing volume; verify every configured component afterward.
- Never infer reconstruction from a successful start alone. Use a marker and,
  for deterministic lab evidence, an explicitly approved guarded RAW reset.

## Portal form validation

The published two-choice folder UI passed Azure's expression parser and converter
(24 expressions) and 10 interactive folder checks. SQL starts with editable
`tempdb\data;tempdb\log` folders; General purpose starts with no folders. Only
Custom folders and No folders are offered. Choices and edits remain independent
and are preserved when switching workloads or folder modes.

Shared storage settings were previously covered by 13 interactive checks of both
presets, Advanced controls, allocation/stripe overrides and the effective summary.
Volume-only mode also reached Review + create with an empty hidden custom-folder
field. No Create action was taken and no Azure resources were changed by these
form checks.

A subsequent deployment submitted through the published custom UI passed on a
fresh single-disk VM. Interactive checks confirmed both presets' defaults,
the Advanced 4-KiB allocation override and restoration of 64 KiB when Advanced
was disabled. The General-purpose preset reached the guest as T:/TempNVMe,
NTFS with 65536-byte allocation, 65536-byte stripe setting and an empty
VolumePaths array. Deployment parameters, successful managed-command execution,
deployed script equality, guest registry and health checks all passed; no tempdb
folder was present. The installed extension handler was `0.1.1.1`.
This was initial provisioning, not a General-purpose lifecycle recovery test.

## Remaining gaps

- The current nested deployment passed in Azure with the VM and resource group
  in the same region. Different VM/resource-group regions remain untested.
- SQL permissions, tempdb placement, availability before service startup and
  supported self-installed SQL operation.
- Other OS images/architectures and VM sizes beyond the two listed above;
  multi-disk lifecycle recovery, omitted folders on fresh multi-disk storage and
  stripe values other than 65536.
- Reexecution with unchanged managed-command properties/reused runTag.
- Non-RAW disk recovery rules, boot failure/delay handling and extension upgrades.
- Negative portal VM-selection cases and SQL-preset deployment execution from the
  custom UI. General-purpose initial deployment is validated above; SQL readiness
  remains unverified.

## Local test coverage

The local baseline is **110 passing Pester tests** on Windows PowerShell 5.1:
**343/359 executable commands covered (95.54%)** across the three guest scripts
and the lab-only disk-reset helper.

| Script | Commands covered | Coverage |
|---|---:|---:|
| Set-NvmeAutoConfig.ps1 | 195/196 | 99.49% |
| Test-NvmeAutoConfig.ps1 | 111/126 | 88.10% |
| Remove-NvmeAutoConfig.ps1 | 18/18 | 100% |
| Reset-NvmeTempDisk.ps1 | 19/19 | 100% |

Remaining uncovered commands are SQL service discovery/query execution and one
defensive JSON-array shape guard. Coverage is measured without excluding those
commands; no live SQL connections are made by unit tests. It does not measure
branch coverage, native binaries or the Azure integration harness.

Bicep build/lint, generated/embedded-script synchronization, parser/analyzer and
static UI checks run separately. Coverage is also measured in CI, with generated
reports kept out of the repository. See [testing guidance](../tests/README.md)
before extending coverage.
