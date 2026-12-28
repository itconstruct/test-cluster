# AGENTS.md

Rules for AI agents and other automation working in this repository.
This is the **test** cluster (`itconstruct/test-cluster`). The production
cluster lives in `itconstruct/cluster` and is out of scope here.

## Working rules

1. **Every change is a pull request** for the owner's review.
   One small step per PR. Wait for the owner's OK before starting the next one.
2. **No live cluster changes without a repo commit.** Git is the source of truth;
   Flux applies what is merged.
3. **Cluster access is read-only** unless the owner says otherwise in writing for
   that specific action. Allowed by default:
   - `kubectl get`, `kubectl describe`, `kubectl logs`, `kubectl events`
   - `flux get ...`
   - `talosctl health` and other read-only `talosctl` queries
   - `helm template`, `helm diff` (no install, upgrade or rollback)

   Not allowed by default: `apply`, `patch`, `edit`, `delete`, `scale`, `drain`,
   `cordon`, `exec`, `helm install/upgrade`, `talosctl apply-config/upgrade/reboot`.
4. **Don't run `flux reconcile` after a merge.** The GitHub webhook
   triggers it, and Flux also checks the repo once an hour.
   Watch progress with `flux get hr -A --watch` instead.
5. **No real values or secrets** in the repo, docs, commit messages or PR text.
   Use example tokens such as `example.com`, `192.0.2.10`, `<CLOUDFLARE_TOKEN>`.
   Secrets are SOPS-encrypted; never commit a decrypted file.
6. **Don't touch** `kubeconfig`, `talosconfig` or the SOPS age key, and don't
   print their contents.
7. **Branch targets:** the live cluster follows `v5`, so changes go there. `main`
   still holds the old version 4 files until cutover. Check which branch Flux
   follows with `flux get sources git -A`.

## Verifying a change

- Render Helm values locally with `helm template` before opening a PR, and say in
  the PR what was checked.
- Some chart values are passthrough (for example
  `dependencies.postgresql.operator.pgVersion` in common-2026 TrueCharts), so a
  typo will not fail rendering. Check the rendered output itself, such as the
  CNPG image tag.
- After merge, watch `flux get hr -A --watch` and report the result in the PR.

## Environment (test cluster)

- Talos Linux on ESXi, bootstrapped with TrueForge ClusterTool; GitOps with Flux.
- Single control-plane node (`k8s-control-1`). The test cluster stays on one
  node for now.
- CNI is Cilium (`cniConfig: none`, kube-proxy replacement on).
- Apps are published with Envoy Gateway: `envoy-internal` for the home network,
  `envoy-external` for apps reached through the Cloudflare Tunnel. ingress-nginx
  is gone.
- Workload apps: bytestash, cloudflared, grafana, threadfin. Grafana is the only
  CNPG-backed app (no backups on test).
- Cluster CLI tools (`kubectl`, `flux`, `talosctl`, `helm`) run on the
  `devops-test` host, which is managed with Ansible.

## Repository layout

- `kubernetes/apps/` – Flux-managed apps, grouped by area (`flux-system`,
  `kube-system`, `networking`, `observability`, `other`, `system`). Each app has a
  `ks.yaml` and an `app/` folder.
- `kubernetes/components/` – shared pieces apps include. A new app needs
  `discord-alerts` in the `kustomization.yaml` that holds its `namespace.yaml`.
- `kubernetes/config/` – `cluster-secrets`, the encrypted settings used as
  `${VARIABLE}` in the apps.
- `kubernetes/flux-entry/` – where Flux starts, with the defaults shared by all
  Helm releases.
- `kubernetes/repositories/` – Flux Helm and OCI repository sources.
- `talos/` – Talos configuration for ClusterTool.
- `.github/renovate.json5` – Renovate config. Renovate only opens PRs against
  `main`, so check chart versions on `v5` by hand until cutover.
