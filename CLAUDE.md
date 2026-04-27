# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

An Ansible role (`mlowcher61.rhel_ai`) that configures a RHEL AI host end-to-end using the official `redhat.ai` certified collection and `infra.ai` validated collection. It wraps four `redhat.ai` primitives — `ilab_init`, `ilab_model_download`, `ilab_config`, and the `ilab_serve` role — behind a single, variable-driven interface. The default model is `granite-8b-starter-v1` from `registry.redhat.io/rhelai1/`.

## Commands

```bash
# Install collection dependencies
ansible-galaxy collection install -r requirements.yml

# Lint the role
ansible-lint

# Run the example playbook (requires a RHEL AI host in inventory)
ansible-playbook playbooks/configure.yml -i inventory.ini \
  -e rhel_ai_registry_username=<user> \
  -e rhel_ai_registry_password=<password>
```

## Architecture

```
defaults/main.yml     — all tuneable variables with defaults
tasks/
  main.yml            — entry point: validates vars, includes sub-tasks in order
  insights.yml        — opt-out file at /etc/ilab/insights-opt-out (become: true)
  init.yml            — redhat.ai.ilab_init (idempotent; skip if config exists)
  download.yml        — redhat.ai.ilab_model_download (no_log: credentials)
  configure.yml       — redhat.ai.ilab_config (host_port, token, backend, gpu_count)
  serve.yml           — includes redhat.ai.ilab_serve role (systemd user service)
meta/main.yml         — Galaxy metadata; min Ansible 2.15, RHEL 9
requirements.yml      — redhat.ai + infra.ai collections
playbooks/configure.yml — example playbook showing vault integration
```

## Key Variables

| Variable | Default | Notes |
|---|---|---|
| `rhel_ai_model_name` | `granite-8b-starter-v1` | OCI image name under `rhelai1/` |
| `rhel_ai_model_release` | `latest` | OCI image tag |
| `rhel_ai_registry_username` | `""` | **Required** — RHN service account |
| `rhel_ai_registry_password` | `""` | **Required** — never log |
| `rhel_ai_serve_backend` | `vllm` | `vllm` or `llama-cpp` |
| `rhel_ai_serve_gpu_count` | `1` | Must match instance GPU count |
| `rhel_ai_serve_api_token` | `""` | Empty = unauthenticated endpoint |
| `rhel_ai_serve_port` | `8000` | Internal port; expose via nginx proxy if needed |
| `rhel_ai_config_force_init` | `false` | Set true to regenerate ilab config |

## Collections Used

- `redhat.ai` — certified; provides `ilab_init`, `ilab_model_download`, `ilab_config` modules and `ilab_serve` role
- `infra.ai` — validated; provides cloud provisioning roles (AWS/Azure/GCP/baremetal) not used here but available for infrastructure layer

Both are available on [Ansible Automation Hub](https://console.redhat.com/ansible/automation-hub) and require a Red Hat subscription.
