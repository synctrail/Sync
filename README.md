# 💾 Sync 2.2 Download for Windows (x64) — Sysinternals Cache Flush Utility

![version](https://img.shields.io/badge/version-2.2-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-500_KB_512%2C803_bytes-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## 📌 Introduction

**Sync 2.2** writes the cache out to disk on command. Windows keeps file system changes in memory and lets the lazy writer flush them a few seconds later — long enough for a snapshot, a cloned backup or a yanked USB cable to miss the newest bytes. `Sync` walks the volumes you name, forces pending writes to the platter and returns when the flush is complete: the same idea as `sync(1)` on Linux, in a 500 KB Sysinternals build.

<p align="center">
  <a href="https://github.com/syncvale/Sync/releases/tag/2.2" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-Sync_2.2_%C2%B7_500_KB_512,803_bytes-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download Sync">
  </a>
</p>

| | |
|---|---|
| **Version** | 2.2 (Sysinternals build, last updated 23 March 2021) |
| **OS** | Windows 11, Windows 10, Windows Server 2008–2025, Nano Server 2016+ |
| **License** | Free, Sysinternals terms; business use allowed |
| **Size** | 500 KB (512,803 bytes) |
| **SHA-256** | `4d9025fb54e4ad07084d544b1e5457fa0827d37a77296e4160f5f4ddd244a3a5` |

## 🧭 Description

Windows does not write every change straight to the platter. File system writes land in the cache first, and the lazy writer flushes them a few seconds later. That delay is invisible in normal use and matters at three moments: when a backup tool takes a volume snapshot, when a USB drive is pulled out, and when a machine loses power before the flush runs.

Sync calls the same flush that the kernel performs on a clean shutdown. It walks the mounted volumes, writes dirty pages, updates the file system metadata and waits until the device reports that the data is on stable storage. The command returns only after the flush completes, which makes it usable as a barrier in a script.

The syntax is small. `sync` with no arguments flushes every fixed volume. `sync c e` limits the work to the listed drives, written as letters without colons. `-r` adds removable drives, and `-e` ejects them after the flush — useful when a script prepares a USB stick for removal and no one is sitting at the console.

Two limits deserve a place in the README. The tool needs an elevated token, because flushing arbitrary volumes is a privileged operation. And it flushes file data, not application state: a database that keeps its own write cache still needs its own checkpoint before the flush means anything.

Sync is not a folder synchronisation tool. The name collides with SyncToy, with cloud clients and with a dozen copy utilities. This binary moves no files between directories; it only pushes pending writes to the device that already holds them.

## 🧰 Works with

| | |
|---|---|
| Windows client | Windows 11, Windows 10, Windows 8.1, Windows 7 |
| Windows Server | 2008 through 2025, including Server Core |
| Nano Server | 2016 and newer |
| Architecture | x86 and x64 binaries in the same ZIP |
| File systems | NTFS, ReFS, FAT32, exFAT |
| Rights | Administrator on the local machine |
| Dependencies | None; a single executable per architecture |

## 📥 Install

1. Download `Sync.zip`.
2. Unblock the archive in PowerShell: `Unblock-File .\Sync.zip`.
3. Expand it into a folder that survives reboots, for example `C:\Tools\Sysinternals`.
4. Add the folder to the machine `PATH`.
5. Open an elevated Command Prompt and run a first flush against one volume.

```cmd
sync c
```

No service is installed and no driver is loaded. The executable starts, performs the flush and exits with code 0 on success.

## ⚡ Silent install

There is no installer to run silently, so the rollout copies the binary and registers the path. A PowerShell snippet that works from Intune, SCCM or a logon script:

```powershell
Expand-Archive .\Sync.zip -DestinationPath C:\Tools\Sysinternals -Force
$path = [Environment]::GetEnvironmentVariable("Path", "Machine")
[Environment]::SetEnvironmentVariable("Path", "$path;C:\Tools\Sysinternals", "Machine")
```

The command itself produces no UI and no prompt. Schedule it with Task Scheduler under an account with administrative rights, and set the task to run whether the user is logged on or not. Exit code 0 means every requested volume was flushed; a non-zero code usually means the token was not elevated.

## ✅ Verify the download

```powershell
Get-FileHash .\Sync.zip -Algorithm SHA256
Get-AuthenticodeSignature .\Sync.zip
```

Compare the hash with the value above. The signature must resolve to `Microsoft Corporation`. A mismatch means the archive was altered in transit, and the copy should be discarded rather than tested.

## 🛠️ Troubleshooting

**Access denied.** The tool needs an elevated prompt. Running it from a standard user shell returns an error before any volume is touched.

**Drive letters are ignored.** Pass letters without colons and separate them with spaces: `sync c e`. A colon makes the parser treat the argument as a path.

**Removable drive is skipped.** Add `-r`. Without it, the utility flushes fixed volumes only, which is the safe default for servers with a card reader attached.

**Eject fails.** `-e` cannot eject a device that still has an open handle. Close Explorer windows, unmount the volume or stop the process that holds the file.

**Flush takes minutes on a busy server.** That is expected: the call waits for the device cache, and a RAID controller with a full write-back buffer can take a while. Run it in a maintenance window rather than inside a user-facing script.

**Nothing appears to happen.** Sync prints little on success. Check the exit code with `echo %errorlevel%`; zero means the flush completed.

## ❓ FAQ

**Does Sync copy files between folders?**
No. It flushes cached writes to the disk that already holds them. Use robocopy or SyncToy for copying.

**Do I need it before a backup?**
Only if the backup tool does not quiesce the file system itself. VSS-based tools take care of the flush; raw imaging tools benefit from a manual sync first.

**Does it work on a USB stick?**
Yes, with `-r` for the flush and `-e` if the stick should be ejected afterwards.

**Is it supported on Windows Server 2025?**
Yes. The binary is unchanged since 2021 and runs on current Windows builds, including Server Core and Nano Server.

Open an elevated Command Prompt, run `sync c` on a machine with recent disk activity, and watch the command return only after the drive light stops blinking.
