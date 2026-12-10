<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/customer-innovation/.github/main/assets/cit-logo-light.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/customer-innovation/.github/main/assets/cit-logo-dark.png">
  <img alt="Customer Innovation Team — Built with customers, for what's next" src="https://raw.githubusercontent.com/customer-innovation/.github/main/assets/cit-logo-dark.png" width="280">
</picture>

# Build with Microsoft 365, Work IQ, and Copilot

We are hands-on builders shipping live-proven reference architectures, working code, and agent-ready playbooks for Microsoft 365, Work IQ, and Copilot. Every repository here runs against real tenants so you can hand it straight to your engineering team and your coding agents.

## Featured repository

| Repository | What it gives you | Proven in a live tenant |
|---|---|---|
| [**`workiq-agent-poc`**](https://github.com/customer-innovation/workiq-agent-poc) | Two-way Microsoft Work IQ and shared-memory MCP reference implementation | Entra Agent User auth, Custom Federated Copilot Connector, automated tenant bootstrap, and recorded demo videos |

### Where to jump in

- [**Onboarding guide**](https://github.com/customer-innovation/workiq-agent-poc/blob/main/ONBOARDING.md) — Stand up the reference implementation in your own Microsoft 365 test tenant.
- [**Coding-agent guide (`AGENTS.md`)**](https://github.com/customer-innovation/workiq-agent-poc/blob/main/AGENTS.md) — Give your coding agent the exact repo map, verification commands, and guardrails.
- [**Automating test-tenant admin work**](https://github.com/customer-innovation/workiq-agent-poc/blob/main/docs/agent-admin-automation.md) — Let coding agents safely provision Entra apps, seed synthetic Microsoft 365 data, and run verification checks unattended.

## How to use our repos

- **Watch the live demos.** Start with the recorded runs inside each flagship repository to see real tenant behavior before changing anything in your environment.
- **Point your coding agent at `AGENTS.md`.** Every repository ships structured agent instructions, safe verification commands, and repeatable admin patterns so your agents can build and test alongside your engineers.
- **Run the reproducible scripts in your own test tenant.** Clone a repository, run its idempotent bootstrap and seeding scripts against an isolated test tenant, and verify permissions, data boundaries, and spending caps end to end.
