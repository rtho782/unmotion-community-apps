# unMotion for Unraid

Clone VMs locally, move them between paired Unraid hosts, or keep scheduled ZFS replicas on another host. unMotion provides preflight checks, transfer progress, CPU compatibility preparation and guarded ownership in the Unraid web interface.

**Stable release: [0.5.5](https://github.com/rtho782/unmotion/releases/tag/0.5.5).** Community Apps and both plugin feeds offer this version, displayed in Plugins as **2026.12.15.01-0.5.5**. Beta installations keep their opt-in channel for future prereleases. Live controls retain beta labels in the interface; software-TPM support remains experimental within its documented scope.

[Plugin source](https://github.com/rtho782/unmotion) · [Releases](https://github.com/rtho782/unmotion/releases) · [Help and bug reports](https://github.com/rtho782/unmotion/issues)

## Features

- **Cold Move:** transfer a powered-off VM and optionally start it at the destination.
- **Warm Move:** prepare/update storage while the VM runs, then shut down for final cutover. Independent preparations and cutovers can run concurrently; same-VM and overlapping-storage conflicts remain blocked.
- **Live migration:** transfer eligible running guests' disk and RAM through native SSH/libvirt, with a handover pause and no guest reboot. Supports independent raw/qcow2 files, whole raw ZFS volumes and mixed guests, with optional software TPM 2.0.
- **Normal completion and cleanup:** the live destination becomes a normal VM without reboot/manual hand-back, with captured autostart restored. Verified obsolete successful-source disks/NVRAM/TPM are removed automatically after transfer sessions close. Failed/unresolved copies stay retained; cleanup blockers are reported separately. Non-owner start fences and history remain.
- **CPU compatibility:** cached host/peer masks, a suggested common mode, reviewed persistent-XML application and a default for new VMs. Fresh checks can approve same-vendor newer-to-older migration when the complete active guest CPU is compatible.
- **Local cloning:** independent disks, new UUIDs/MACs and optional Ubuntu Guest Agent identity/DHCP customization.
- **Storage and state:** native resumable ZFS transfers for dedicated VM objects, sparse file transfers for supported ordinary/shared layouts, UEFI/TPM handling and Cold/Warm ISO copy/map/omit choices.
- **Replication and manual recovery:** scheduled incremental points, configurable RPO/retention, opportunistic powered-off TPM checkpoints, guarded manual activation and explicit keep/delete retirement with new replication cycles.
- **Diagnostics and responsive inventory:** progressively populated VM details, transparent background refreshes, and reviewable job/VM/storage/host reports that you download or submit yourself.

## Install and set up

Requires **Unraid 7.3.2 or later**, VM Manager, user shares, sufficient storage/RAM and SSH connectivity. Local cloning needs no paired host. Live migration additionally requires the reviewed matching virtualization stack below.

**Storage:** Leave `/mnt/user/appdata/unmotion` free. unMotion creates its private folder when the array and user shares are online. It will refuse an unrecognised folder, even if empty. Keep each host’s folder on one local volume, outside Mover transfers. Do not share it between hosts.

| Channel | Version | Installation |
| --- | --- | --- |
| Stable / Community Apps | [0.5.5](https://github.com/rtho782/unmotion/releases/tag/0.5.5) | [Stable installer](https://raw.githubusercontent.com/rtho782/unmotion/plugin-stable/unmotion.plg) |
| Beta feed — retains future opt-in | [0.5.5 stable](https://github.com/rtho782/unmotion/releases/tag/0.5.5) | [Beta-channel installer](https://raw.githubusercontent.com/rtho782/unmotion/plugin-beta/unmotion.plg) |

1. Install through **Apps**, or paste the chosen installer URL into **Plugins → Install Plugin**. Keep the installed descriptor named **unmotion.plg**.
2. Open **Settings → unMotion** on each host. Review image storage, zvol parent and ISO paths; pool names may differ between hosts.
3. Pair by discovery or address, accept the reviewed Ed25519 fingerprint, then test the connection.
4. Review a disposable VM's preflight and verify its destination boot, networking and applications before using important guests.

The small PLG downloads a SHA-256-pinned TXZ from GitHub Releases. The verified current package remains cached for offline boots. Successful updates remove only recognized older package downloads, preserving settings, logs, newer packages and VM storage. Initial/uncached installs need GitHub access; end users do not install Go.

### Pairing hosts

Enter the peer address, SSH port and root password, then choose **Pair**. Review the **Trust this host?** fingerprint and choose **Accept and pair** or **Cancel**. Like a new SSH connection, this uses explicit trust on first use. Manual verification is optional:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub -E sha256
```

The preview sends no password or installs keys. Authentication is bound to the accepted key, which is rechecked before password authentication and pinned afterward. Reciprocal pairing keys are restricted to authenticated unMotion operations; those operations remain privileged. Pair only hosts/administrators you trust. A deliberate host-key change requires verification and resolving dependent policies before recreating the pairing.

Discovery uses Avahi/mDNS on the local network. Enable discovery on both hosts and allow multicast, or enter the address directly. New pairing needs 0.4.7 or later on both peers; existing pairings are preserved during updates.

### Upgrading from an older version

**Back up flash and `appdata/unmotion` together.** Flash holds configuration and start controls. Appdata holds the current replication checkpoints and replica inventories. Restore matching backups on the original host; never substitute an empty folder or downgrade after conversion. See [storage and recovery](https://github.com/rtho782/unmotion/blob/main/docs/APPDATA.md).

Pause replication, finish any outstanding work and back up both hosts. On each host use **Plugins → Check for Updates → Update**, then refresh unMotion. Verify pairing, native start controls, existing policies and incoming replicas before resuming. The first write converts an older checkpoint without requiring a new full copy. See [upgrade and replication test results](https://github.com/rtho782/unmotion/blob/main/docs/QUALIFICATION-0.5.5.md).

Normal completed destinations need no shutdown just to update unMotion. A still-managed owner needs compatible start controls and its original admission. Active recovery-managed VMs require shutdown. Read the specific Plugins-console refusal rather than deleting ownership records. See [update guidance](https://github.com/rtho782/unmotion/blob/main/docs/PLUGIN-UPDATES.md#running-migrated-vms-during-an-update).

Protocol **7** is unchanged since 0.4.2. Otherwise-supported ordinary operations keep their capability gates; live migration needs matching 0.5.5 and explicit native trust. Older settled owners can normalize after both upgraded peers prove completion, but unproven historical data is not retroactively deleted. Old queued guarded jobs must be resolved before creating fresh native jobs.

For **0.4.1 or earlier**, finish/remove old prepared or partial transfers while both hosts still run compatible versions, then perform a coordinated update. Never fabricate reservations or delete ownership/partial data to bypass a blocker. Updates preserve settings, pairing and recovery records. unMotion does not restart VM Manager automatically.

## Moving a VM

For **Cold Move**, shut down the source, choose **Cold migrate**, review destination resources/media and start the move.

For **Warm Move**, choose **Prepare** while the source runs or is stopped. Wait for **READY**; **Update** refreshes storage without cutover. Choose **Cut over** to request graceful shutdown, transfer final disk changes and UEFI/TPM state, then start the destination. Prepared copies are provisional, not independently bootable backups. Growing images are supported during preparation; cutover forces the final delta even when size/timestamps match.

Independent Warm Move preparations/cutovers can run together. Cold moves, destination overwrite and attached-ISO copies wait cancellably for exclusive access. Same-VM/overlapping-storage operations remain blocked. Update, Cut over and Remove are disabled while a job owns that VM; media choices appear only when an ISO is attached. Parallel jobs share storage/network/RAM capacity.

Cold/Warm source policies are:

- **Unregister and retain storage:** remove the old definition but keep its files.
- **Retain and rename:** keep the definition/data, disable autostart and append the destination to the name.
- **Delete after validation:** delete proven source data after five minutes of continuous destination runtime.

Child datasets or unrelated contents select sparse file transfer rather than whole-dataset replication. Foreign snapshots/holds, child datasets or uncertain ownership block source cleanup. Choose retention when backups or other contents must remain. If destination startup fails, repair/start it, then use **Resolve migration** to finish the original source policy without retransferring or overwriting your repaired XML. Never run both copies.

### Live migration

<a id="live-migration--stable-050-baseline"></a>

Both hosts need matching **0.5.5**, reciprocal pairing and verified native hooks. Enable **Settings → unMotion → Native live migration trust** on **both**. Temporary system-libvirt/forwarding access is administrator-equivalent, not a per-VM/path sandbox; use it only between trusted administrators. Permanent pairing keys remain restricted. Disposable live-job keys are source-address/expiry bound, revoked after use, and exact sessions are closed. No custom Go payload relay, RPC inspector or extra application-controlled pause is used.

Select **SSH encryption** in Settings: **AES-128-GCM** is the default, with **AES-256-GCM** available for outgoing live, Cold/Warm Move and replication SSH connections. Live jobs pin their choice; existing sessions do not change. There is no silent fallback or plaintext option. Hardware and workload determine performance; AES-256 is not invariably slower.

The reviewed stack uses **libvirt 12.2.0**, matching QEMU, and the same exact versioned Q35/i440fx machine. Use an active compatible custom CPU from the same vendor. The complete active CPU/nested contract is freshly validated at the destination; physical generation alone neither approves nor rejects a move. Changing next-boot XML requires a full stop/start before it takes effect. Cold/Warm Move do not require a common mode and can support otherwise-compatible Intel/AMD guests.

Supported storage is **one to sixteen independent raw/qcow2 files or whole raw zvols**, including mixed guests, on direct local pool paths, with explicit cache `none`, `directsync` or `writeback`. Full copy preserves writeback without `--unsafe`. Zvols remain zvols with full destination reservations; files stay sparse. Capacity combines objects sharing a pool, allocation overhead, quota limits and 20% headroom. Other workloads and retained failed/blocked copies still consume capacity. A source `/mnt/user` disk is eligible only if the running QEMU already holds the same unique, verified backing file. Destination disk XML always uses direct pool paths; ambiguous backing and unresolved FUSE I/O remain excluded.

BIOS and reviewed UEFI are supported, including the [validated numeric OVMF PCI MMIO setting](https://github.com/rtho782/unmotion/blob/main/docs/OVMF-FIRMWARE.md). Software TPM 2.0 (`tpm-tis`/`tpm-crb`) uses native state transfer into independent job/UUID-scoped state, requiring freshly matching swtpm/libtpms builds. No shared TPM disk is required. External/passthrough TPMs, TPM1.2 and encrypted/custom-profile backends are excluded. Keep recovery keys and test protected boot; Windows Server 2025 Core/TPM-only BitLocker is qualified, not every Windows/PCR/PIN profile.

The standard internal `qemu-vdagent` clipboard channel can live-migrate on active **Q35/i440fx machine type 10.1 or newer**. An older machine requires a full stop/start after changing type, or use a supported Cold/Warm Move. Reconnect the VNC console on the destination.

Passthrough USB/PCI/GPU, backing chains, native ZFS-encrypted zvols, unrelated block devices, huge pages, advanced CPU tuning and active recovery/replication-managed guests are excluded. Equivalent physical networking and guest VLAN/IP settings remain your responsibility. Intel nesting needs fresh validation on both hosts; AMD nested live migration remains blocked. unMotion does not change host KVM module settings.

Choose **Live migrate (beta)** and review destination CPU placement, ISO handling and transfer deadline. Leave the destination unpinned or select a CPU set; ordinary shares/quotas are preserved. Supported empty CD-ROM drives may remain. For attached read-only ISOs, match, map or copy verified files, or explicitly eject from the source. Copy needs a direct-pool ISO directory and combined disk/media capacity. Copied files remain in the destination ISO library; ejected media is not automatically reinserted after failure or cancellation.

**Recheck** after changing options and start only after fresh preflight passes. Disk/RAM copy while the source runs; native libvirt performs stop/finish/resume, then unMotion records ownership. UUID/MACs, guest CPU model and resources are retained. Only one live job may run per host. The **5-minute to 24-hour** deadline (default **30 minutes**) limits the transfer, not the guest pause. Plan for disk transfer and RAM convergence; approximately **4× throughput headroom** over memory dirtying is recommended. Neither NIC speed nor preflight guarantees a pause or ETA.

After confirmed completion the destination is an ordinary VM, without reboot/manual hand-back. Captured autostart is restored. Exact obsolete source disks/NVRAM/TPM are automatically removed after sessions close; this is separate from Cold/Warm Move's five-minute source policy. Cleanup blockers do not stop the destination. Failed/cancelled/unresolved data stays retained, and small non-owner start fences/history remain. An older blocked completion can offer **Retry completion**.

**Request cancellation** uses libvirt abort, not forced guest shutdown. After an interruption, use **Reconcile** on the source once its worker/native job has stopped and both hosts are reachable. A missing host, absent job record or paused receiver is not ownership proof. Ambiguous outcomes stay fenced for review; reconciliation does not automatically boot a stopped source. Never manually resume an incoming VM or boot a retained source to bypass ownership.

See [full live requirements](https://github.com/rtho782/unmotion/blob/main/docs/LIVE-MIGRATION-BETA.md), [trust model](https://github.com/rtho782/unmotion/blob/main/docs/NATIVE-TRUSTED-MIGRATION.md) and [0.5.4 qualification and limits](https://github.com/rtho782/unmotion/blob/main/docs/DEVELOPMENT-0.5.4.md).

### CPU compatibility and defaults

**Settings → unMotion** compares cached host/peer masks and suggests a common mode. One preferred revision per family is shown; **Show all revisions** exposes older definitions. Q35/i440fx checks are automatic. Review the bulk XML changes, then apply; topology, pinning and existing nesting exposure are preserved and freshly validated. Existing VMs need a full stop/start, not an in-guest reboot. Older modes may reduce performance or hide required instructions.

Choose **Use for new VMs** to pin the reviewed mode. Unraid's native CPU selector offers **unMotion default**; existing VM profiles and saved templates keep their own settings. **Clear default** restores ordinary new-VM selection. Integration supports reviewed native-editor sources; unknown/externally changed sources are not overwritten. Check integration after an Unraid update. [CPU guide](https://github.com/rtho782/unmotion/blob/main/docs/CPU-COMPATIBILITY.md).

### Clean up an inactive live copy

On the non-owning host, choose **Clean up retained copy**, review exact paths and confirm **Delete reviewed data**. The old definition must be absent; cleanup does not stop/unregister VMs. The reachable current owner can remain running, but must freshly prove ownership and storage identity.

Changed identities, VM/kernel/open-file references, holds, unrelated snapshots, children/clones, receive tokens and unproven legacy state block deletion. Cleanup is non-recursive and preserves fences/history. **Cleanup BLOCKED** offers review/retry; it is not a failed migration. A host restart does not silently resume a deletion. [Cleanup guide](https://github.com/rtho782/unmotion/blob/main/docs/LIVE-CLEANUP-BETA9.md).

## Cloning

Shut down the source, choose **Clone locally** and a unique name. The independent clone finishes stopped with autostart off. Without customization its NICs stay disconnected for console review.

**Ubuntu DHCP** needs QEMU Guest Agent: boot with NICs disconnected, reset hostname/machine ID/SSH host keys, replace Netplan with DHCP, then shut down. NICs are enabled only after success. Review application identities/licences yourself; customization is not universal. TPM and PCI-passthrough guests cannot be cloned; USB passthrough is removed.

## Replication and manual recovery

Choose **Replicate**, destination, RPO and retention sliders. RPO ranges from **5 minutes to 24 hours**; historical points are spread across the last day while keeping the newest. Available retention depends on interval. Actual recovery-point age can exceed the target when copying is slow.

Every writable disk needs a dedicated ZFS zvol or image in an isolated ZFS dataset. Shared/non-ZFS layouts, native ZFS encryption and backing chains are unsupported for replication. Use **ZFS Master** or another storage tool to arrange datasets; unMotion does not convert layouts. Replica points stay read-only/inactive.

QEMU Guest Agent supplies consistency and recovery-eligibility evidence; without eligible evidence, use replication-only. Failed freezing may produce a crash-consistent point. TPM checkpoints display capture quality; powered-off captures are safer and the last verified safe checkpoint is retained. Test your guest's recovery and keep recovery keys.

Shut down the source before explicitly arming recovery. Verified native hooks then let unMotion manage autostart and single-use start permits; native Unraid autostart remains disabled until ownership is safely reconciled. Only one destination may be armed per VM. Activation requires a reachable, stopped, fenced source and uses separate writable copies, preserving retained points. Start managed guests through unMotion.

**Not implemented:** automatic failover, unreachable-source activation, quorum/witness voting, alternate-TPM selection, automated failback or committed cold failback. This is coordinated manual recovery, not automatic HA. Recovery deliberately armed after normal completion follows its own ownership rules. [Recovery guide](https://github.com/rtho782/unmotion/blob/main/docs/RECOVERY.md).

### Ending replication

<a id="ending-replication-beta"></a>

Use **End replication** to permanently retire a cycle with keep/delete choices. Disabling a schedule only pauses it. End/review both peers' authority before deleting retained data; partial receives need explicit review. Ownership uncertainty, snapshots/holds, foreign references or missing peers can block cleanup without deleting source VM disks or releasing required bases.

After retirement completes, create a new cycle for the same VM/destination. It gets independent paths/identity and a full initial copy, never old authority or reservations. Old history/tombstones remain. [Retirement instructions](https://github.com/rtho782/unmotion/blob/main/docs/REPLICATION.md#ending-replication-beta).

## Other limitations

- unMotion does not create bridges, configure VLANs or change in-guest static IPs during migration.
- Shared image datasets can use file-copy migration; concurrent shared writable guest disks are not supported.
- Warm Move has shutdown, final-copy and startup downtime. Replication is not a replacement for independent backups and tested recovery.
- Uninstall refuses unresolved/armed recovery, retained replicas or unfinished retirement/cleanup. Finish the paired workflows; never delete ownership records to bypass guards.

## Updates and support

Use **Plugins → Check for Updates → Update** and the coordinated precautions above. Both feeds offer **0.5.5**; beta installations retain their opt-in URL. To change tracks, install the chosen feed URL through **Plugins → Install Plugin**, keeping the descriptor named **unmotion.plg**.

Save logs you need before rebooting; new worker logs are kept in RAM. Choose **Report a problem** on a migration/clone job, including failed/stuck jobs. Review/edit the anonymised job logs, VM/storage metadata and available specifications for both hosts, then download/copy. Redaction is best-effort; review filenames, paths and logs before public sharing. **Open GitHub issue draft** uploads nothing: sign in, attach/paste the reviewed report and submit yourself. Without GitHub, save the report and share it with someone helping you.

For a failed preparation proven never to have copied storage, **Archive failed record** removes the active entry and preserves its metadata locally. Copied/partial storage needs a separate confirmed cleanup. Dialogs show progress during fresh checks; VM refreshes retain unchanged details. If browser login expires, reload/sign in; server-side jobs continue.

## About

This repository contains the Community Apps template and guide; the [main repository](https://github.com/rtho782/unmotion) contains source, technical documentation and releases. The Apps template always installs stable.

Author: **Richard Skinner**. Copyright (C) 2026 Richard Skinner. Licensed under [GPL-3.0-only](LICENSE), with no warranty under its terms. Keep verified backups.
