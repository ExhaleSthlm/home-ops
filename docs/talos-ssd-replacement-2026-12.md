# Talos boot-SSD replacement (k8s03, then k8s01)

Status as of 2026-12-28. Do not start a node replacement until the preflight below is complete. Replace one node at a time; wait for etcd, LINSTOR/DRBD, ZFS and workloads to recover before touching the next node.

## Inventory and current checks

- [x] All three control-plane nodes are Ready, Talos v1.13.6 / Kubernetes v1.36.1. The reported replacement USB uses schematic `2760eab5e8eafea807056f46c8015756d60799107fa589c961831bcc2c31a8a7`, matching the running k8s03 extension schematic. Extensions: drbd, i915, intel-ice-firmware, intel-ucode, nut-client, zfs. Verify the USB boots the intended v1.14.2 installer before removing any disk.
- [x] System disk on k8s03 is `sda` (PNY 250 GB SATA); data disk is `nvme0n1` (Kingston 1 TB). Confirm disk identity again at installation. **Never install Talos to the NVMe.**
- [ ] Recommended Talos target for the Cozystack v1.7/v1.8 path: **v1.14.2** (Cozystack's documented version, DRBD 9.3.4, ZFS 2.4.4). The user reports writing a v1.14.2 factory ISO with schematic `2760eab5e8eafea807056f46c8015756d60799107fa589c961831bcc2c31a8a7` to USB; verify the actual USB boots the intended installer before removing any disk. Before moving any node to 1.14, add `drbd_transport_tcp` to `machine.kernel.modules` on all nodes while still on 1.13.6 and verify DRBD connectivity. Current exports list `drbd` but not this transport module. Do not reuse the 1.13.6 config unchanged with a 1.14/1.15 installer. Defer Talos 1.15 until Cozystack compatibility and its Talos config changes are validated separately.
- [x] LINSTOR satellites k8s01/k8s02/k8s03 Online. Each has a `data` ZFS storage pool (928 GiB total): free 399.39 / 406.48 / 115.75 GiB respectively at inspection. Each also has `DfltDisklessStorPool`. ZFS `data` on `/dev/nvme0n1p1` is ONLINE with zero read/write/checksum errors on all nodes. No `zpool upgrade` is planned.
- [x] No non-running/non-succeeded pods, Pending/Lost PVCs or unattached CSI VolumeAttachments at inspection. All ten CNPG clusters report two ready instances.
- [x] The two released Velero HA temporary PVs, `pvc-3ccce8b4-a384-44c1-9917-5103e87dc930` and `pvc-eefc5fb9-0c3c-4485-afc7-961072e1c2bf`, were cleaned up after the k8s02 reboot. Both PVs now return `NotFound`; no matching LINSTOR resource, resource definition, volume or CSI VolumeAttachment was found. The latest matching `VolumeFailedDelete` events were about 21 minutes old at inspection, before the reboot. No finalizers or DRBD resources were manually removed.
- [ ] HA VM uses RWO `haos-rootdisk-replicated`; its live-migration warning is known. Plan a controlled stop if it is on the node being replaced.

## Recovery material

- [x] Fresh raw Talos MachineConfig exports: `bootstrap/backups/k8s01-machineconfig-20261228.raw.yaml`, `k8s02-machineconfig-20261228.raw.yaml`, `k8s03-machineconfig-20261228.raw.yaml`. This directory is Git-ignored. Files contain credentials; never commit them.
- [x] Independent local copy outside Kubernetes and the Git repo: `~/Documents/talos-recovery-20261228-213816/`, with all three exports, `talosconfig`, `talosconfig-new` and `SHA256SUMS`; directory mode 0700, files mode 0600. These raw configs include cluster tokens and CA/private-key material required for recovery. Keep the Mac available during replacement and protect the copy with FileVault/offline encryption.
- [ ] Confirm an additional encrypted/off-machine copy if the Mac itself is not a sufficient backup.
- [x] Extra Talos etcd snapshot saved outside Kubernetes at `~/Documents/talos-recovery-20261228-213816/etcd-pre-ssd-20261228-214435.db` (539,717,664 bytes); SHA-256 recorded in `SHA256SUMS`.
- [ ] Immediately before k8s03: save another fresh Talos etcd snapshot outside Kubernetes and verify file size/checksum. Tonight's snapshot is a safety copy, not a substitute for this step.
- [ ] Immediately before k8s03: reconfirm Garage backup destinations and successful *recent* Velero application/KubeVirt backups, plus completed CNPG backups for the currently deployed clusters. On 2026-12-29, BSLs `default`, `cozy-default` and `kubevirt-backups` were Available. `haos-daily-20261229020057` was Completed. The 2026-12-29 scheduled app backup was PartiallyFailed solely because the deleted `nextcloud` namespace remained in its includedNamespaces; its 16 volume operations completed. Removed `nextcloud` from `kubernetes/bootstrap/velero-app-backups.yaml`, applied the schedule, and ran `apps-pre-ssd-20261229` from it. That backup **Completed at 09:16:23 UTC with 0 errors, 845/845 objects and 16/16 volume operations**. Commit the GitOps change so reconciliation does not restore the old schedule. A BSL health check alone does not prove a restore; ideally perform a restore drill. Recheck backup freshness before the physical replacement.

## 2026-12-28 k8s02 maintenance attempt

- [x] k8s02 cordoned and HA VM stopped gracefully; drain attempted with PDB enforcement.
- [x] Drain timed out after 3 minutes on Redis/KubeVirt disruption budgets while many replacement pods remained unready. **No k8s02 reboot was performed.** Node uncordoned; HA VM started and verified Running/Ready on k8s01. k8s03 briefly became NotReady under heavy etcd/API load, then recovered to Ready. LINSTOR controller returned to Ready on k8s02.
- [x] The earlier replacement-pod backlog and unused-app cleanup were addressed before the third k8s02 drain attempt. The released temporary PVs were still stuck at that point; their cleanup is recorded above.
- [x] Second k8s02 drain attempt after the cluster recovered: aborted before reboot when Pending pods rose again and LINSTOR controller was rescheduled onto overloaded k8s03. k8s02 was uncordoned. The not-yet-started controller pod on k8s03 was replaced; its successor started Ready on k8s02. No node reboot or DRBD force-deletion was performed.
- [x] k8s02 cleanup was handled separately from a full-cluster drain; the third drain, reboot and automatic cleanup are recorded below. The fresh application-backup gate for the later k8s03 replacement remains in the recovery checklist.
- [x] Third k8s02 drain attempt after unused apps were removed: etcd snapshot `~/Documents/talos-recovery-20261228-213816/etcd-pre-k8s02-reboot-20261228-231010.db` saved and checksummed; drain completed and LINSTOR controller became Ready on k8s03. At that point reboot was deferred because seven CNPG replicas (ai-automation, agentgateway, litellm, authentik, blocky, coder, grafana) have local PVC node affinity to k8s02 and cannot reach 2/2 while it is cordoned.
- [x] k8s02 reboot completed with `talosctl -n 192.168.222.22 reboot --mode force` after K8S01 and K8S03 showed a healthy etcd quorum. Talos reported the reboot sequence completed, reconnected to k8s02, and passed its post-check.
- [x] After reboot, all three etcd members reported the same leader and caught up (`RAFT APPLIED INDEX` matched each member's `RAFT INDEX`; no errors). Kubernetes reported k8s02 `Ready,SchedulingDisabled`; `kubectl uncordon k8s02` succeeded and a follow-up check reported `Ready`.
- [x] Revised k8s02 reboot gate completed: accepted temporary 1/2 readiness for local replicas while k8s02 was cordoned; verified etcd quorum before reboot and catch-up after return. Do not require those replicas to be 2/2 while their node-local PVCs are unavailable.
- [x] Verified after reboot: all seven k8s02-local CNPG clusters (ai-automation, agentgateway-db, litellm-db, authentik-db, blocky-db, coder-db, grafana-db) report 2/2 ready and healthy; each k8s02-local instance pod is Running and 2/2 ready.

## Per-node runbook

- [ ] Check etcd member health/quorum, node placement, current alerts, ZFS/LINSTOR/DRBD states and all backup gates above.
- [ ] Cordon and drain the selected node with appropriate handling for HA VM and database primaries; verify workloads have moved and etcd quorum remains healthy. Do not drain a second control-plane node.
- [ ] Shut down with `talosctl shutdown -n <node-ip>` and wait for physical power-off. A forced shutdown is last resort only after checking storage safety.
- [ ] Disconnect power, replace **SATA boot SSD only**, leave Kingston NVMe and its partitions untouched. Boot the verified Talos v1.14.2 factory USB only after the 1.14 preflight above; select the new Intenso SATA SSD, not the NVMe.
- [ ] Reapply the exported node MachineConfig through the Talos maintenance API and confirm the install target in its `machine.install.disk` is correct for the new SATA disk. Preserve the node identity/network configuration; do not generate new cluster secrets.
- [ ] Wait for node Ready, etcd member healthy, ZFS `data` ONLINE, LINSTOR satellite Online, DRBD resources UpToDate, CSI volumes attached and CNPG instances healthy. Then uncordon and check workload/backup health.
- [ ] Only after a stable observation period repeat on k8s01.

Physical access: **yes**, for swapping the SATA SSD and usually for selecting/confirming the USB boot device and install target. Keyboard and monitor are strongly recommended for first boot and recovery; remote Talos maintenance access may work if network/BIOS boot order are already correct, but should not be the only recovery path.
