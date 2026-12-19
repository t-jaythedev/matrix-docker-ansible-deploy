<!--
SPDX-FileCopyrightText: 2026 Builder

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# matrix-beszel-agent

Installs the [Beszel](https://beszel.dev) metrics agent as a systemd service.

- Creates the system `beszel` user/group.
- Downloads a pinned Beszel agent release for the host architecture (`aarch64` -> `arm64`, `x86_64` -> `amd64`) and installs it at `/opt/beszel-agent/beszel-agent`.
- Writes `/etc/beszel-agent/agent.env` (mode `0600`, root) with `HUB_URL`, `TOKEN`, `KEY` and `PORT`. The token is a vault variable; the template task runs with `no_log: true`.
- Writes and enables `/etc/systemd/system/beszel-agent.service`.
- Disables and removes the official installer's `beszel-agent-update.timer` / `.service`.

The agent dials OUT to the hub over a WebSocket; do not open port `45876` inbound. With the hub's permanent universal token the agent auto-registers.

## Variables

Prefix: `matrix_beszel_agent_`. See `defaults/main.yml`. Required: `_version`, `_hub_url`, `_token` (vault), `_hub_key`.

## Run

```sh
ansible-playbook -i inventory/hosts setup.yml --tags setup-beszel-agent --check --diff
ansible-playbook -i inventory/hosts setup.yml --tags setup-beszel-agent
ansible-playbook -i inventory/hosts setup.yml --tags setup-beszel-agent   # gate: changed=0
```
