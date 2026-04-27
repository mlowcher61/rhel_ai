# rhel_ai

An Ansible role that fully configures a [RHEL AI](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux/ai) host using Red Hat's official Ansible collections. It handles every step — InstructLab initialisation, model download, serve configuration, and systemd service management — behind a single variable-driven interface.

The default model is **granite-8b-starter-v1**, Red Hat's enterprise-ready Granite 8B model shipped with RHEL AI 1.4.

---

## Requirements

| Requirement | Notes |
|---|---|
| RHEL AI 1.4+ host | Bootable image from [Red Hat Customer Portal](https://access.redhat.com/products/red-hat-enterprise-linux-ai) |
| GPU | NVIDIA GPU required for `vllm` backend; `llama-cpp` can run on CPU |
| Red Hat subscription | Required to pull models from `registry.redhat.io` |
| Ansible ≥ 2.15 | Run from a control node (not the RHEL AI host itself) |
| Python ≥ 3.9 | On the RHEL AI managed node |

### Collection dependencies

Install before running:

```bash
ansible-galaxy collection install -r requirements.yml
```

This installs:
- `redhat.ai` — certified collection providing `ilab_init`, `ilab_model_download`, `ilab_config`, and the `ilab_serve` role
- `infra.ai` — validated collection for cloud/baremetal provisioning (available if you need to provision the host first)

> Both collections are available on [Ansible Automation Hub](https://console.redhat.com/ansible/automation-hub) and require a Red Hat subscription.

---

## Quickstart

### 1. Get registry credentials

The Granite model is pulled from `registry.redhat.io`. Generate a service account token at:

**https://access.redhat.com/terms-based-registry/**

### 2. Create your inventory

```ini
# inventory.ini
[rhelai]
my-rhelai-host.example.com ansible_user=cloud-user
```

### 3. Store credentials with Ansible Vault

```bash
ansible-vault create vars/secrets.yml
```

Add to the file:

```yaml
vault_registry_username: "your-service-account-name"
vault_registry_password: "your-service-account-token"
vault_api_token: "choose-a-token-for-the-model-api"   # optional
```

### 4. Run the playbook

```bash
ansible-playbook playbooks/configure.yml \
  -i inventory.ini \
  --ask-vault-pass
```

The playbook will:
1. Opt out of Red Hat Insights telemetry (optional, controlled by `rhel_ai_insights_opt_out`)
2. Initialise InstructLab configuration (`ilab config init`)
3. Download `granite-8b-starter-v1` from `registry.redhat.io/rhelai1/`
4. Configure the serve endpoint (host, port, backend, GPU count, API token)
5. Start and enable the `ilab_serve` systemd user service

Once complete, the model is available at `http://<host>:8000` (or your configured port) with an OpenAI-compatible API.

---

## Role Variables

All variables are defined in `defaults/main.yml` and can be overridden in your playbook or inventory.

### Model

| Variable | Default | Description |
|---|---|---|
| `rhel_ai_model_name` | `granite-8b-starter-v1` | OCI image name under `rhelai1/` namespace |
| `rhel_ai_model_release` | `latest` | OCI image tag (version) |
| `rhel_ai_model_registry_url` | `docker://registry.redhat.io` | OCI registry base URL |
| `rhel_ai_model_registry_namespace` | `rhelai1` | Namespace within the registry |

To use a different Granite model, override `rhel_ai_model_name`:

```yaml
rhel_ai_model_name: granite-8b-lab-v1
```

### Registry credentials (required)

| Variable | Default | Description |
|---|---|---|
| `rhel_ai_registry_username` | `""` | Red Hat registry service account username |
| `rhel_ai_registry_password` | `""` | Red Hat registry service account token |

These are **required**. The role will fail fast with a clear message if they are not set. Always store them in Ansible Vault — they are passed with `no_log: true`.

### Serving

| Variable | Default | Description |
|---|---|---|
| `rhel_ai_serve_host` | `0.0.0.0` | Interface the model service binds to |
| `rhel_ai_serve_port` | `8000` | Port the model service listens on |
| `rhel_ai_serve_backend` | `vllm` | Backend engine: `vllm` (GPU) or `llama-cpp` (CPU) |
| `rhel_ai_serve_gpu_count` | `1` | Number of GPUs to use — must match your instance |
| `rhel_ai_serve_api_token` | `""` | Bearer token to protect the API endpoint; empty = unauthenticated |
| `rhel_ai_serve_state` | `started` | Systemd service state: `started` or `stopped` |
| `rhel_ai_serve_enabled` | `true` | Enable service to start on boot |

### Miscellaneous

| Variable | Default | Description |
|---|---|---|
| `rhel_ai_config_force_init` | `false` | Set `true` to regenerate InstructLab config even if it already exists |
| `rhel_ai_insights_opt_out` | `true` | Write `/etc/ilab/insights-opt-out` to disable telemetry |

---

## Example: Use in your own playbook

```yaml
- name: Configure RHEL AI
  hosts: rhelai
  gather_facts: true
  roles:
    - role: mlowcher61.rhel_ai
      vars:
        rhel_ai_registry_username: "{{ vault_registry_username }}"
        rhel_ai_registry_password: "{{ vault_registry_password }}"
        rhel_ai_serve_gpu_count: 2
        rhel_ai_serve_api_token: "{{ vault_api_token }}"
        rhel_ai_serve_backend: vllm
```

## Example: Stop the model service

```yaml
- role: mlowcher61.rhel_ai
  vars:
    rhel_ai_registry_username: "{{ vault_registry_username }}"
    rhel_ai_registry_password: "{{ vault_registry_password }}"
    rhel_ai_serve_state: stopped
    rhel_ai_serve_enabled: false
```

---

## Validating the deployment

Once the role completes, verify the model is serving:

```bash
# Health check
curl http://<host>:8000/health

# List available models
curl http://<host>:8000/v1/models \
  -H "Authorization: Bearer <your-api-token>"

# Send a completion request
curl http://<host>:8000/v1/completions \
  -H "Authorization: Bearer <your-api-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "/root/.cache/instructlab/models/granite-8b-starter-v1",
    "prompt": "What is RHEL AI?",
    "max_tokens": 256
  }'
```

---

## Repository structure

```
defaults/
  main.yml              All variables with defaults
tasks/
  main.yml              Entry point — validates vars, orchestrates sub-tasks
  insights.yml          Writes /etc/ilab/insights-opt-out (become: true)
  init.yml              redhat.ai.ilab_init — creates InstructLab config
  download.yml          redhat.ai.ilab_model_download — pulls model OCI image
  configure.yml         redhat.ai.ilab_config — sets host, port, backend, GPUs
  serve.yml             Includes redhat.ai.ilab_serve — manages systemd service
meta/
  main.yml              Galaxy metadata
playbooks/
  configure.yml         Example playbook with vault integration
requirements.yml        Collection dependencies (redhat.ai, infra.ai)
```

---

## License

Apache-2.0
