# rhel_ai — Ansible Automation Platform Project

An **Ansible Automation Platform (AAP) Project** that configures [RHEL AI](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux/ai) hosts end-to-end. Sync this repo as a Project in AAP Controller, then run the included playbooks as Job Templates.

The default model is **granite-8b-starter-v1**, served on `vllm` over an OpenAI-compatible API.

This Project ships with everything AAP needs:
- An **execution environment** definition (`ansible-builder`) with all collections, Python deps, and system deps pre-baked
- A **Job Template survey** (`playbooks/survey.json`) for runtime configuration without editing files
- A **role** (`roles/rhel_ai/`) wrapping the `redhat.ai` collection's primitives behind one variable-driven interface
- A **sample inventory** for development; in production use AAP dynamic inventory sources

---

## Repository layout

```
ansible.cfg                         AAP-friendly defaults (roles_path, callbacks)
bindep.txt                          System packages baked into the EE
requirements.txt                    Python packages baked into the EE
collections/
  requirements.yml                  redhat.ai + infra.ai + transitive deps
execution-environments/
  rhel-ai-ee.yml                    ansible-builder spec — produces rhel-ai-ee:latest
inventories/
  sample/hosts.yml                  Reference inventory (use AAP Inventory in prod)
playbooks/
  configure.yml                     Main Job Template entry point
  teardown.yml                      Stop/disable the model service
  survey.json                       AAP Job Template survey spec
roles/
  rhel_ai/                          The role doing the actual work
    defaults/main.yml
    tasks/{main,insights,init,download,configure,serve}.yml
    meta/main.yml
```

---

## Setup in AAP Controller

### 1. Build and publish the Execution Environment

On a build host with `ansible-builder` and `podman`:

```bash
git clone https://github.com/mlowcher61/rhel_ai.git
cd rhel_ai

ansible-builder build \
  -f execution-environments/rhel-ai-ee.yml \
  -t rhel-ai-ee:latest \
  --container-runtime podman

# Tag and push to your private registry / Automation Hub
podman tag rhel-ai-ee:latest registry.example.com/rhel-ai-ee:latest
podman push registry.example.com/rhel-ai-ee:latest
```

In AAP Controller:
- **Administration → Execution Environments → Add**
- Name: `rhel-ai-ee`
- Image: `registry.example.com/rhel-ai-ee:latest`
- Pull: `Always` (during development) / `Missing` (in steady state)
- Registry credential: select your registry credential

### 2. Add registry.redhat.io as a Custom Credential Type

The role needs `rhel_ai_registry_username` and `rhel_ai_registry_password` to pull the Granite model. Create a Custom Credential Type so these are injected as `extra_vars` at run time.

**Administration → Credential Types → Add**

Name: `RHEL AI Registry`

Input configuration:
```yaml
fields:
  - id: rhel_ai_registry_username
    type: string
    label: Service account username
  - id: rhel_ai_registry_password
    type: string
    label: Service account token
    secret: true
required:
  - rhel_ai_registry_username
  - rhel_ai_registry_password
```

Injector configuration:
```yaml
extra_vars:
  rhel_ai_registry_username: '{{ rhel_ai_registry_username }}'
  rhel_ai_registry_password: '{{ rhel_ai_registry_password }}'
```

Then **Resources → Credentials → Add** an instance using this type. Get the actual service account token at https://access.redhat.com/terms-based-registry/.

### 3. Create the Project

**Resources → Projects → Add**

| Field | Value |
|---|---|
| Name | `rhel_ai` |
| Source Control Type | `Git` |
| Source Control URL | `https://github.com/mlowcher61/rhel_ai.git` |
| Source Control Branch | `main` |
| Default Execution Environment | `rhel-ai-ee` |
| Update Revision on Launch | ✅ |

### 4. Create the Inventory

**Resources → Inventories → Add → Inventory**, then add hosts manually or attach an Inventory Source (AWS / Azure / GCP / OpenShift). Add hosts to a group called `rhelai`.

### 5. Create the Job Template

**Resources → Templates → Add → Job Template**

| Field | Value |
|---|---|
| Name | `Configure RHEL AI` |
| Inventory | (your RHEL AI inventory) |
| Project | `rhel_ai` |
| Execution Environment | `rhel-ai-ee` |
| Playbook | `playbooks/configure.yml` |
| Credentials | Machine credential + your `RHEL AI Registry` credential |

Save, then open the Template and click **Survey → Edit Survey**. Click the import icon and paste the contents of `playbooks/survey.json`, or recreate the questions manually using that file as a reference.

### 6. Launch

**Templates → Configure RHEL AI → Launch.** The survey prompts for model, backend, GPU count, port, and (optionally) an API token. The registry credential is injected automatically.

---

## What the role does

When the Job runs, the `rhel_ai` role on each target host:

1. **Validates** that registry credentials were provided (fails fast otherwise)
2. **Opts out of Red Hat Insights** by writing `/etc/ilab/insights-opt-out` (controlled by `rhel_ai_insights_opt_out`)
3. **Initialises InstructLab** via `redhat.ai.ilab_init` (idempotent — skipped if config exists)
4. **Downloads the model** via `redhat.ai.ilab_model_download` from `registry.redhat.io/rhelai1/<model>:<release>`
5. **Configures serving** via `redhat.ai.ilab_config` — host, port, backend, GPU count, optional bearer token
6. **Manages the systemd user service** via the `redhat.ai.ilab_serve` role — restarts only when config changed

After completion, the model is reachable at `http://<host>:<port>/v1/...` (OpenAI-compatible).

---

## Role variables

All variables come from `roles/rhel_ai/defaults/main.yml`. Override via the survey, inventory, or `extra_vars`.

### Model

| Variable | Default | Description |
|---|---|---|
| `rhel_ai_model_name` | `granite-8b-starter-v1` | OCI image name under `rhelai1/` namespace |
| `rhel_ai_model_release` | `latest` | OCI image tag (version) |
| `rhel_ai_model_registry_url` | `docker://registry.redhat.io` | OCI registry base URL |
| `rhel_ai_model_registry_namespace` | `rhelai1` | Namespace within the registry |

### Registry credentials (required — provide via Custom Credential Type)

| Variable | Default | Description |
|---|---|---|
| `rhel_ai_registry_username` | `""` | Red Hat registry service account username |
| `rhel_ai_registry_password` | `""` | Red Hat registry service account token |

### Serving

| Variable | Default | Description |
|---|---|---|
| `rhel_ai_serve_host` | `0.0.0.0` | Interface the model service binds to |
| `rhel_ai_serve_port` | `8000` | Port the model service listens on |
| `rhel_ai_serve_backend` | `vllm` | `vllm` (GPU) or `llama-cpp` (CPU) |
| `rhel_ai_serve_gpu_count` | `1` | Number of GPUs — must match the host |
| `rhel_ai_serve_api_token` | `""` | Bearer token to protect the API; empty = unauthenticated |
| `rhel_ai_serve_state` | `started` | Systemd service state — `started` or `stopped` |
| `rhel_ai_serve_enabled` | `true` | Enable service to start on boot |

### Miscellaneous

| Variable | Default | Description |
|---|---|---|
| `rhel_ai_config_force_init` | `false` | Set `true` to regenerate InstructLab config |
| `rhel_ai_insights_opt_out` | `true` | Write `/etc/ilab/insights-opt-out` to disable telemetry |

---

## Validating the deployment

After the Job completes, verify the model is serving:

```bash
# Health check
curl http://<host>:8000/health

# OpenAI-compatible completion
curl http://<host>:8000/v1/completions \
  -H "Authorization: Bearer <api-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "/root/.cache/instructlab/models/granite-8b-starter-v1",
    "prompt": "What is RHEL AI?",
    "max_tokens": 256
  }'
```

For automated validation inside AAP, add a follow-up task to a separate Job Template that uses `redhat.ai.completion` to ping the deployed model.

---

## Local development (optional)

You can run this Project outside AAP using `ansible-navigator`, which uses the same EE:

```bash
ansible-galaxy collection install -r collections/requirements.yml
pip install -r requirements.txt

ansible-navigator run playbooks/configure.yml \
  -i inventories/sample/hosts.yml \
  --eei rhel-ai-ee:latest \
  -e rhel_ai_registry_username=<user> \
  -e rhel_ai_registry_password=<token>
```

---

## License

Apache-2.0
