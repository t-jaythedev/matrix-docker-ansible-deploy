<!--
SPDX-FileCopyrightText: 2026 Builder

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up the Beszel agent (optional)

The playbook can install the [Beszel](https://beszel.dev) metrics agent as a systemd service on the server. The agent dials out to a Beszel hub over a WebSocket; no inbound port is opened.

## Adjusting the playbook configuration

Add the following configuration to your `inventory/host_vars/matrix.example.com/vars.yml` file:

```yaml
matrix_beszel_agent_enabled: true
matrix_beszel_agent_version: "0.21.2"
matrix_beszel_agent_hub_url: "https://beszel.example.com"
matrix_beszel_agent_hub_key: "<hub ssh public key>"
matrix_beszel_agent_token: "{{ lookup('vars', 'vault_beszel_agent_token') }}"
matrix_beszel_agent_checksum: "sha256:<release archive sha256>"
```

Store `vault_beszel_agent_token` in the Ansible Vault secrets file for the host. With the hub's permanent universal token the agent registers itself; do not commit the token in plaintext.

## Installing

Run the playbook with the `setup-beszel-agent` tag (or install tag):

```sh
just run-tags setup-beszel-agent
```

See [playbook tags](playbook-tags.md) for details. A second run must report `changed=0`.

## Usage

```sh
systemctl status beszel-agent
journalctl -u beszel-agent -n 20 --no-pager   # expect "WebSocket connected"
```

Confirm the host appears as `up` in the hub. Port `45876` is the agent's SSH fallback and should stay closed inbound; the WebSocket is the active transport.
