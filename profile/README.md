<p align="center">
  <a href="https://github.com/customer-innovation"><img src="https://raw.githubusercontent.com/customer-innovation/.github/main/brand/headers/org-hero.webp" alt="Captain, a frosted-glass figure in a warm amber cap, and Stoker, a small clear-glass robot with glowing teal eyes, riding their glowing all-glass tandem bicycle across a deep navy-to-indigo glass stage with trailing glass prisms" width="100%"></a>
</p>

# Hi, we're CIT (Customer Innovation Team)

<sub>Unofficial community reference · independent MIT samples built on publicly documented APIs</sub>

**People and agents, riding tandem.** We build with customers in live M365 tenants and share what works: reference architectures, working code, and agent-ready playbooks for M365, Work IQ, and Copilot.

**Engineers:** start with a live demo run, then clone a repo and run its scripts in your own test tenant. **Coding agents:** read a repo's `AGENTS.md` first for the repo map, verification suite, and repeatable test-tenant admin patterns.

**Web front door:** [customer-innovation.github.io](https://customer-innovation.github.io/): explore our interactive showcases, live tenant proofs, and agent-ready playbooks.

## Start here

### [`workiq-agent-poc`](https://github.com/customer-innovation/workiq-agent-poc) · [Interactive Showcase](https://customer-innovation.github.io/workiq-agent-poc/)

<a href="https://customer-innovation.github.io/workiq-agent-poc/"><img align="left" width="360" src="https://raw.githubusercontent.com/customer-innovation/.github/main/brand/headers/workiq-poc-hero.webp" alt="Captain and Stoker at a glass workshop table bridging glowing amber memory crystals and glowing teal workplace documents, envelopes, and chats while Stoker turns a brass key-plug"></a>

Two-way Work IQ and shared-memory MCP, proven end to end in a live tenant. Connect agents to M365 knowledge while keeping strict per-user boundaries intact, complete with Entra Agent User auth, a Custom Federated Copilot Connector, automated tenant bootstrap, and inline desktop and mobile demo videos on the [interactive showcase](https://customer-innovation.github.io/workiq-agent-poc/).

**Start:** [Watch the demos](https://customer-innovation.github.io/workiq-agent-poc/#demos) · [Interactive showcase](https://customer-innovation.github.io/workiq-agent-poc/) · [GitHub repo](https://github.com/customer-innovation/workiq-agent-poc) · [Onboarding guide](https://github.com/customer-innovation/workiq-agent-poc/blob/main/ONBOARDING.md) · [Coding-agent guide (`AGENTS.md`)](https://github.com/customer-innovation/workiq-agent-poc/blob/main/AGENTS.md)

<br clear="left">

### [Automate test-tenant admin with coding agents](https://github.com/customer-innovation/workiq-agent-poc/blob/main/docs/agent-admin-automation.md)

<a href="https://github.com/customer-innovation/workiq-agent-poc/blob/main/docs/agent-admin-automation.md"><img align="left" width="360" src="https://raw.githubusercontent.com/customer-innovation/.github/main/brand/headers/agent-admin-hero.webp" alt="Captain relaxing with a glowing amber teacup while Stoker happily unlocks a frosted-glass vault cube as glowing teal check-orbs rise above it"></a>

Skip the repetitive Entra portal clicking and personal MFA phone taps. Four vendor-standard patterns (cloud-only test admin with RFC 6238 software TOTP in Azure Key Vault, least-privilege Graph Provisioner app roles, synthetic M365 seeding with ACL canaries, and an AES-256-GCM token vault) let coding agents bootstrap and verify test tenants unattended while keeping MFA and spending caps intact.

**Start:** read [the admin-automation playbook](https://github.com/customer-innovation/workiq-agent-poc/blob/main/docs/agent-admin-automation.md) or hand it straight to your coding agent.

<br clear="left">

## How to ride tandem with our repos

- **Watch the live demos.** Every flagship repository includes recorded runs against live M365 tenants so you can see real behavior before changing a single setting.
- **Point your coding agent at `AGENTS.md`.** Every repository ships structured agent guidance, verification commands, and repeatable test-tenant patterns so your agents can build and test right beside you.
- **Run the reproducible scripts in your own test tenant.** Clone a repository, run its idempotent bootstrap and seeding scripts against an isolated test tenant, and verify permissions, data boundaries, and spending caps end to end.

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/customer-innovation/.github/main/assets/cit-logo-light.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/customer-innovation/.github/main/assets/cit-logo-dark.png">
    <img alt="Customer Innovation Team: Built with customers, for what's next" src="https://raw.githubusercontent.com/customer-innovation/.github/main/assets/cit-logo-dark.png" width="180">
  </picture>
</p>

<p align="center"><sub>Independent, unofficial open-source reference built against publicly documented Microsoft 365, Entra, and Work IQ APIs using synthetic data. Provided as-is under the MIT License, with no official Microsoft endorsement, support, or SLA.</sub></p>
