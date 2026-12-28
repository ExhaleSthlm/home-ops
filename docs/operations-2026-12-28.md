# Cluster recovery, 2026-12-28

## Findings

- `k8s01` had `drbd.linbit.com/lost-quorum:NoSchedule` since December 26. Local-volume workloads including qBittorrent and Recyclarr could not schedule.
- DRBD 9.3.2 reported `ASSERTION i >= 0 FAILED in put_ldev` and `lower-pending: 4294967294`. Three temporary Velero HA backup volumes were stuck in `Detaching`/deletion on `k8s01` and `k8s03`. Active replicated volumes were checked separately.
- Radarr's liveness probe also checked qBittorrent, causing repeated Radarr restarts while the downloader was unavailable. Commit `e7f5117f` removes this dependency.
- Twelve Velero DataUploads were stuck in `Prepared` for hours or days. Their cancellation was requested through `spec.cancel`, allowing Velero to clean up temporary resources. Backup records remain available and retain their failure status.

## Recovery

The operator approved sequential node reboots with temporary service interruptions. An etcd snapshot was saved before maintenance. `k8s01` was drained; CNPG switched affected primaries to healthy replicas. Normal reboot stalled stopping the ZFS extension after workloads were stopped, requiring Talos's force reboot mode. After restart, ZFS reported healthy pools, the HA controller removed the quorum taint automatically, and active DRBD volumes resynchronized. All ten CNPG clusters recovered to two ready instances before proceeding to `k8s03`.

Do not remove quorum taints or PV finalizers to conceal this failure. The three older `Retain` PVs for qBittorrent/Jellyfin and the retained Hermes migration PVC are not disposable backup scratch volumes and are intentionally preserved.

## Follow-up

Rebooting clears the current kernel state but does not update DRBD. The installed Talos extension is `drbd 9.3.2-v1.13.6`. Plan a compatible Talos/DRBD update: upstream documents a fix for a reference-count imbalance producing `put_ldev` assertions after resync allocation failure. This matches the observed symptoms but does not establish the exact triggering bug.

- [DRBD changelog](https://github.com/LINBIT/drbd/blob/master/ChangeLog)
- [Talos force reboot documentation](https://docs.siderolabs.com/talos/v1.12/getting-started/what%27s-new-in-talos)

A successful new backup is required after recovery; historical partially failed backups must not be interpreted as complete coverage. A restore drill is a separate verification step.
