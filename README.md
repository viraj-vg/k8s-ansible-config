# k8s-ansible-config

Ansible roles that prepare the EKS worker nodes and generate the monitoring configuration for the GitOps platform.

Part of a three-repo project: [k8s-gitops-platform](https://github.com/viraj-vg/k8s-gitops-platform) (Terraform) | **k8s-ansible-config** (this repo) | [k8s-gitops-config](https://github.com/viraj-vg/k8s-gitops-config) (ArgoCD and Helm).

## What it does

```mermaid
flowchart LR
    play["playbooks/site.yml"] --> nodes["Play 1: worker nodes (over SSM)"]
    play --> local["Play 2: localhost"]
    nodes --> r1["node-setup: kernel modules, sysctl, hardening"]
    nodes --> r2["node-exporter: install and run Node Exporter"]
    local --> r3["prometheus-config: rendered/node-scrape-configs.yml"]
    local --> r4["alertmanager-config: alert rules and Alertmanager config"]
    r3 --> out["rendered/ (not in Git)"]
    r4 --> out
    out -->|"kubectl create secret / apply"| cluster["EKS monitoring namespace"]
```

## Roles

| Role | Runs on | Purpose |
|---|---|---|
| `node-setup` | worker nodes | Load `br_netfilter` and `overlay`, set kernel parameters, harden the OS |
| `node-exporter` | worker nodes | Install Node Exporter 1.8.2 as a service on port 9100 |
| `prometheus-config` | localhost | Render the Prometheus scrape config for the node-exporter targets |
| `alertmanager-config` | localhost | Render the alert rules (`PrometheusRule`) and the Alertmanager config with the Slack receiver |

Worker nodes are reached through AWS Systems Manager (SSM), so no SSH keys or open ports are needed. Set these before running:

```bash
export ANSIBLE_SSM_BUCKET=capstone-5-statefile AWS_DEFAULT_REGION=ap-south-1
```

## Run it

```bash
ansible kubernetes_nodes -m ping 2>&1 | grep -E "SUCCESS|FAILED"
ansible-playbook playbooks/site.yml 2>&1 | grep -E "ok=|failed=|ERROR"
```
You want 2 `SUCCESS` and `failed=0` on all recap lines. The node IPs change after every rebuild, so run it again each time.

Apply the alert rules once the monitoring stack exists:
```bash
ansible-playbook playbooks/site.yml -e monitoring_apply_to_cluster=true
```
`monitoring_apply_to_cluster` is `false` by default because the `PrometheusRule` CRD does not exist before the monitoring stack is installed.

## Alert rules

Defined in `roles/alertmanager-config/templates/alert-rules.yml.j2`:

| Alert | Condition | For |
|---|---|---|
| `NodeExporterDown` | `up{job="node-exporter"} == 0` | 5m |
| `HighNodeCpu` | node CPU above 85% | 10m |
| `LowNodeMemory` | less than 10% node memory available | 10m |
| `PodMemoryHigh` | pod above 80% of its memory limit | 2m |

Edit the template, not `rendered/`. The `rendered/` folder is rebuilt on every run.

## Slack webhook with Ansible Vault

The Slack webhook is stored encrypted in `inventory/group_vars/all.yml` and is never committed in plain text.

Create the vault password file once (it is git-ignored):
```bash
read -s -p "Choose a vault password: " VP; echo; echo "$VP" > .vault_pass; chmod 600 .vault_pass
```

Encrypt the webhook **once**:
```bash
read -s -p "Paste Slack webhook URL: " HOOK; echo
printf %s "$HOOK" | ansible-vault encrypt_string --stdin-name alertmanager_slack_webhook_url >> inventory/group_vars/all.yml
unset HOOK
grep -c ANSIBLE_VAULT inventory/group_vars/all.yml      # must print 1
```

Rules, learned the hard way:
- Keep exactly one `alertmanager_slack_webhook_url` block. If you must redo it, delete the old block (the key line and its indented lines) first.
- Do not pass `--vault-password-file` on the command line if `ansible.cfg` already sets `vault_password_file`. Ansible then reports `vault-ids default,default`.
- A failed encrypt can append the `ansible-vault` help text to the file. Check the end of `all.yml` after any error.
- Do not check the file with PyYAML. It does not know the `!vault` tag.
- Before every commit: `git diff inventory/group_vars/all.yml | grep -c "hooks.slack.com"` must print `0`.

## Safe to commit?

| Path | In Git |
|---|---|
| `roles/`, `playbooks/`, `inventory/` | Yes |
| `.vault_pass` | **No** (in `.gitignore`) |
| `rendered/` | **No** (contains the real webhook) |

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `localhost` fails with `no_log` censored output | Usually Vault. Run the play with `no_log` temporarily off on the failing task, or check `.vault_pass` |
| `no vault secrets found` | The play cannot find the vault password file. Check `ansible.cfg` |
| `resolve_timeout` renders with `$ANSIBLE_VAULT` in it | A stray ciphertext block sits under `alertmanager_resolve_timeout`. Remove it |
| Playbook prints nothing after the cow | A YAML error in `group_vars/all.yml`. Run it without the `grep` filter |
