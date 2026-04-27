# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

An **Ansible Automation Platform (AAP) Project** that configures RHEL AI hosts. The repo is a Project (not a standalone role) — AAP Controller syncs it via Git, builds the EE from `execution-environments/rhel-ai-ee.yml`, and runs the playbooks in `playbooks/` as Job Templates. The default model is `granite-8b-starter-v1` from `registry.redhat.io/rhelai1/`.

## Commands

```bash
# Build the execution environment
ansible-builder build \
  -f execution-environments/rhel-ai-ee.yml \
  -t rhel-ai-ee:latest \
  --container-runtime podman

# Lint
ansible-lint
ansible-navigator lint .

# Local test run (uses the EE)
ansible-navigator run playbooks/configure.yml \
  -i inventories/sample/hosts.yml \
  --eei rhel-ai-ee:latest \
  -e rhel_ai_registry_username=<user> \
  -e rhel_ai_registry_password=<token>
```

## Architecture (AAP Project layout)

```
ansible.cfg                    AAP-friendly defaults (roles_path=./roles, etc.)
bindep.txt                     System packages (lorax-lite, skopeo, git) for the EE
requirements.txt               Python deps (boto3, requests) for the EE
collections/
  requirements.yml             redhat.ai + infra.ai collection deps
execution-environments/
  rhel-ai-ee.yml               ansible-builder v3 spec; base = ee-minimal-rhel9
inventories/
  sample/hosts.yml             Reference inventory; AAP uses dynamic sources
playbooks/
  configure.yml                Main entry point — applies the rhel_ai role
  teardown.yml                 Stops/disables the service
  survey.json                  AAP Job Template survey spec
roles/
  rhel_ai/                     The actual work
    defaults/main.yml          All variables and defaults
    tasks/
      main.yml                 Validates vars, includes sub-tasks in order
      insights.yml             Writes /etc/ilab/insights-opt-out (become: true)
      init.yml                 redhat.ai.ilab_init
      download.yml             redhat.ai.ilab_model_download (no_log)
      configure.yml            redhat.ai.ilab_config (host/port/backend/GPUs)
      serve.yml                Includes redhat.ai.ilab_serve role
    meta/main.yml
```

## Key conventions for this repo

- **Always target AAP**, not ansible-core. New playbooks must work as Job Templates with the included EE.
- **Roles are referenced by path** (`role: rhel_ai`), never by Galaxy name (`mlowcher61.rhel_ai`) — AAP syncs the whole project so roles are local.
- **Secrets come from Custom Credential Types**, never from inventory or playbook vars. The `RHEL AI Registry` credential type injects `rhel_ai_registry_username` / `_password` as `extra_vars`.
- **User-tunable values come from the Job Template survey** (`playbooks/survey.json`), not from `vars:` blocks in playbooks.
- **EE dependencies are layered**: collections → `collections/requirements.yml`, Python → `requirements.txt`, system → `bindep.txt`. All three are referenced from `execution-environments/rhel-ai-ee.yml`.

## Key Variables

| Variable | Default | Source |
|---|---|---|
| `rhel_ai_model_name` | `granite-8b-starter-v1` | Survey |
| `rhel_ai_model_release` | `latest` | Survey |
| `rhel_ai_registry_username` | `""` | **Custom Credential** (required) |
| `rhel_ai_registry_password` | `""` | **Custom Credential** (required) |
| `rhel_ai_serve_backend` | `vllm` | Survey (vllm or llama-cpp) |
| `rhel_ai_serve_gpu_count` | `1` | Survey or inventory (per-host) |
| `rhel_ai_serve_api_token` | `""` | Survey (password type) |
| `rhel_ai_serve_port` | `8000` | Survey |
| `rhel_ai_config_force_init` | `false` | Default; rarely overridden |

## Collections Used

- `redhat.ai` — certified; provides `ilab_init`, `ilab_model_download`, `ilab_config` modules and `ilab_serve` role
- `infra.ai` — validated; provides cloud provisioning roles (AWS/Azure/GCP/baremetal) not used here but available for infrastructure layer

Both are available on [Ansible Automation Hub](https://console.redhat.com/ansible/automation-hub) and require a Red Hat subscription.
Always right Ansible repositories, playbooks and roles to be used on Ansible Automation Platform rather than ansible-core
