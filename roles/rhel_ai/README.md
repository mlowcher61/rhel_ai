# rhel_ai role

Configures a RHEL AI host using the `redhat.ai` certified collection. See the [project README](../../README.md) for full documentation, AAP setup, and variable reference.

## Quick reference

Required variables (typically provided by AAP Custom Credential Type):
- `rhel_ai_registry_username`
- `rhel_ai_registry_password`

Common optional overrides (typically provided by Job Template Survey):
- `rhel_ai_model_name` (default: `granite-8b-starter-v1`)
- `rhel_ai_serve_backend` (default: `vllm`)
- `rhel_ai_serve_gpu_count` (default: `1`)
- `rhel_ai_serve_api_token` (default: `""`)
