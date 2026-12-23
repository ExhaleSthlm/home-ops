# AI platform

## Layout

| Namespace | Workloads |
| --- | --- |
| `ai-agents` | Hermes, its data PVC and agent-facing credentials |
| `ai-gateway` | Agentgateway standalone, its CNPG cluster, and existing LiteLLM |
| `mcp-system` | kMCP controller and Helm releases for its CRDs |
| `mcp-servers` | Future MCP servers, with individual ServiceAccounts and credentials |
| `ai-automation` | Ollama and other existing automation services; compatibility aliases |

Agentgateway is a standalone Deployment, not a Gateway API controller. The standalone chart is pinned to `v1.8.1`. Flux owns installation, listeners, baseline authentication, networking and secret delivery. PostgreSQL stores the resources created through AG's UI. File-owned baseline resources cannot be replaced from the UI; models, providers, MCP targets and tool policies are deliberately left for UI management.

## Agentgateway

- UI: `https://ag.myk8s.se/ui/`, using the existing Authentik domain-level forward-auth provider. The ingress protects all paths, including `/api`.
- Client API: `http://agentgateway.ai-gateway.svc.cozy.local:4000`; use `/v1` for models and `/mcp` for MCP.
- Client identity: the dedicated key at Infisical `/AI_GATEWAY/AGENTGATEWAY_API_KEY`, delivered to AG and Hermes by External Secrets. It is separate from `/HERMES/API_SERVER_KEY`, which authenticates HA to Hermes.
- Models and MCP targets are not automatically copied from LiteLLM. Hermes retains its working direct OpenRouter/Ollama configuration until explicitly switched over.
- An `openrouter` provider was created through AG's configuration API during deployment. It stores `{file: /run/secrets/agentgateway/OPENROUTER_API_KEY}` in PostgreSQL, referencing the existing Infisical `/AI_GATEWAY/OPENROUTER_API_KEY`. No provider token is stored inline in that resource.
- Add model definitions referencing the provider through the UI. Add explicit MCP authorization policies before registering tool servers.
- Add future backend credentials to the ExternalSecret and mount them as files. Do not paste credentials into UI-managed resources when a file reference is supported.
- The deployment has no Kubernetes API token. Reloader watches referenced secrets; AG also supports reloading supported credential files. The explicit `$$` escapes in Helm values preserve runtime environment references through Flux substitution.
- AG's admin port `15000` remains loopback-only. UI traffic uses port `4001`, permitted only from the ingress namespace. Hermes can reach `4000`, but cannot reach `4001`.

The public hostname follows the existing External DNS and Cloudflare Tunnel pattern. Authentik has a domain-level provider for `.myk8s.se`; no new per-application OIDC registration was needed.

## Database and backups

`agentgateway-db` is a two-instance CloudNativePG cluster. CNPG generates the `agentgateway-db-app` application credentials. AG uses TLS with `sslmode=verify-full` and the mounted `agentgateway-db-ca` certificate. The bootstrap connection password is read from the Secret at runtime.

The existing Barman Cloud `postgres-backups` ObjectStore and Garage credentials in `ai-gateway` are reused, with a unique server name `agentgateway-db`. WAL archiving is enabled and a full backup is scheduled at `02:15` daily (controller timezone). The initial backup is named `agentgateway-initial-20261223`.

Backups do not replace secret management: retain Infisical credentials and provision the CNPG app credential/CA for the restored cluster. Before recovering into a fresh environment, recreate the ObjectStore and backup-access Secret, restore CNPG from the appropriate backup/WAL, and point AG at the restored database. Verify UI resources and mounted secret references after restoration.

This deployment does not add application-level encryption to UI-stored JSON or change the existing Garage encryption settings. Keep sensitive values in Infisical/file mounts and control database, backup and admin access. No full restore drill has been performed as part of this deployment.

## Network boundaries

`ai-agents`, `mcp-system` and `mcp-servers` have default-deny policies. AG has its own ingress/egress policy and is excluded from the old broad `ai-gateway` egress policy.

MCP server pods opt in to gateway access with `gateway.myk8s.se/access: agentgateway` and expose TCP/8080. Only AG pods can reach that port. Every server needs its own destination-specific egress rules (including DNS where required), credentials and least-privilege ServiceAccount. The kMCP controller remains cluster-scoped as in the previous installation; relocating it is not itself an RBAC reduction. Agents receive no controller credentials.

Hermes still needs direct HTTPS access for Telegram, OpenRouter and web tools. Direct Ollama and HA access is preserved for compatibility. These exceptions must be narrowed when the corresponding integrations move behind AG; this migration alone does not enforce gateway-only execution of every Hermes tool.

## Hermes migration, 2026-12-23

Hermes was stopped before copying its data. A CSI snapshot, `ai-automation/hermes-before-ai-agents-20261223`, was taken. The complete filesystem was copied into a new `ai-agents/hermes-agent-data` PVC. Verification compared file contents, owner/group, permissions and symlinks: 87,109 regular files and 3,054,313,883 logical bytes matched.

The original `ai-automation/hermes-agent-data` PVC remains in Git with pruning disabled. Its PV (`pvc-67def299-f0e9-40bb-8ad0-40a80b30ee48`) was set to `Retain`. Keep the old claim and snapshot until the new installation has a verified backup and the rollback window has passed. Both old and new claims carry the existing Velero backup label; `ai-agents` is included in the daily backup schedule.

The new data volume contains `.namespace-migration-complete`. The init container requires this marker before starting, preventing accidental startup with an empty home. For a future restore, restore the complete home including this marker; do not create the marker to bypass a missing-data problem.

The dashboard URL, Authentik OIDC registration and Telegram identity remain unchanged. Configuration, sessions and other persisted state moved with the data. A compatibility Service preserves HA's existing URL:

`hermes-agent.ai-automation.svc.cozy.local` → `hermes-agent.ai-agents.svc.cozy.local`

Helm resources were reinstalled in the new namespace after stopping and uninstalling the old release. The old suspended HelmRelease had to be followed by an explicit Helm uninstall to remove its ingress before the new ingress could claim the same hostname. kMCP and its CRD release were similarly reinstalled in `mcp-system` after verifying that no MCPServer objects existed.

### Rollback considerations

Stop and suspend Hermes in `ai-agents` first. The retained old PVC is a point-in-time copy from migration; a rollback without syncing subsequent writes will lose post-migration sessions. Reconcile any newer data while both instances are stopped. Remove the new Hermes ingress before restoring the old Helm release, remove the compatibility alias before the old chart recreates its Service, and restore the old HA/network rules. Never run both Telegram consumers simultaneously.

Flux `apps` and `bootstrap` were temporarily suspended for the cutover. They must be resumed after this change is committed and pushed, so the repository owns the final state.
