## What Nuon is

Nuon is a deployment platform for software companies that need to run their product inside their customers' cloud accounts, a model called BYOC (bring your own cloud). You package your existing Terraform modules, Helm charts, Kubernetes manifests, and container images as an app template. Nuon installs that template into each customer's AWS, Azure, or GCP account and keeps every install updated from one control plane.

## What this repo is

This repo is an app template: a simple Whoami HTTP service on AWS EKS.

Use it to get from zero to a running install, or fork it and turn it into your own app.

## How you work

Your job is a **running install** — not a partial setup, not a handoff of errors.

- **Do not get stuck.** If something fails, read the error, check workflow/step logs via MCP, retry or fix the config, and continue. Do not stop at “something went wrong” or ask the human to debug Nuon for you.
- **Use your tools.** Prefer Nuon MCP for status, logs, approvals, and deploys. Use the CLI through MCP when that is how a step is done.
- **Read the docs when you need them.** This file is the playbook; the docs are how you unblock yourself. Start from the docs index: https://docs.nuon.co/llms.txt — open the linked `.md` pages (Quickstart, app branches, installs, workflows, stacks, health checks, config-ref). You can also search docs over MCP at https://docs.nuon.co/mcp.
- **Ask the human only for human-only steps** (account signup, browser login, AWS console / stack deploy when required, explicit approval choices). Everything else is on you.
- **Stay oriented.** After every step, know what “done” looks like before moving on. If you lose the plot, re-read this file and the docs for that step, then resume.

## Zero to one

Goal: get from this repo to a running install. You walk the human through setup until Nuon MCP works, then you drive the rest yourself via MCP. The MCP stdio proxy runs the CLI (`nuon agents mcp --allow-writes`). For setup, prompt the human step by step and wait for each one to finish before continuing.

### Walk the human through setup

Ask the human to complete these one at a time. Show them the command or file to use. Confirm each step succeeded before the next. `nuon auth login` writes `api_token` to `~/.nuon`; MCP reads that file.

**1. Nuon account**

- Ask: do they have a Nuon account?
- If not, have them sign up for the free trial: https://app.nuon.co/
- Done when: they can log in to the dashboard.

**2. AWS account**

- Ask: do they have an AWS account ready to install into?
- Done when: they say yes (they will need it when the install stack is created).

**3. Install the CLI**

Have them run:

```sh
brew install nuonco/tap/nuon
```

- Done when: `nuon version` (or similar) works in their terminal.

**4. Sign in**

Have them run:

```sh
nuon auth login
```

- They finish login in the browser.
- Done when: login succeeds and `~/.nuon` has a token.

**5. Register Nuon MCP (writes on)**

Walk them through wiring MCP in their client. Cursor example — save as `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (this project):

```json
{
  "mcpServers": {
    "nuon": {
      "command": "nuon",
      "args": ["agents", "mcp", "--allow-writes"]
    }
  }
}
```

Then have them enable it:

```sh
agent mcp enable nuon
```

If they use Claude Code:

```sh
claude mcp add --transport stdio nuon -- nuon agents mcp --allow-writes
```

If they use Amp:

```sh
amp mcp add nuon -- nuon agents mcp --allow-writes
```

- Done when: the Nuon MCP server shows as connected/enabled in their client.

**6. Confirm MCP works**

- Call a simple Nuon MCP tool (or have them run `nuon agents help` if needed).
- Done when: you can reach Nuon through MCP. Then continue below on your own.

### You take over (via MCP)

You are already in this repo. Use Nuon MCP (writes on) for everything below.

**1. Org**

Docs: [CLI commands — Organizations](https://docs.nuon.co/cli-commands#organizations)

- If no org is selected, list orgs and select one (or help create one if the product flow requires it).
- Done when: MCP/CLI calls are scoped to an org.

**2. Create the app**

Docs: [App templates](https://docs.nuon.co/concepts/apps) · [CLI commands](https://docs.nuon.co/cli-commands)

```sh
nuon apps create --name starter-aws-eks
```

- Done when: the app exists and is the current app context.

**3. Sync the app branch**

Docs: [Configure app branches](https://docs.nuon.co/guides/app-branches) · [App branches](https://docs.nuon.co/concepts/app-branches) · [branch.toml](https://docs.nuon.co/config-ref/branch)

`branch.toml` tells Nuon which git repo, directory, and branch hold this app config. Syncing creates the branch and starts its first run (fetch config, build components into OCI artifacts).

```sh
nuon branches sync --file branch.toml
```

- Watch the run until builds finish. With no installs yet, the run stops after the build.
- Example watch: `nuon branches runs --branch-id main` (use the branch name/id from sync).
- Done when: the branch has an active app config / builds completed. Do **not** create an install before this.

**4. Create the install**

Docs: [Installs](https://docs.nuon.co/concepts/installs) · [Quickstart — install](https://docs.nuon.co/get-started/quickstart#install-the-example-app-in-aws)

```sh
nuon installs create --name <install-name> --region <region>
```

- `--region` is the AWS region, for example `us-east-1`.
- Pick the app branch from sync (in a script: `--app-branch-id` from `nuon branches list`).
- Done when: the install exists and its provision workflow has started.

**5. Drive the install workflow**

Docs: [Workflows](https://docs.nuon.co/concepts/workflows) · [Stacks](https://docs.nuon.co/concepts/stacks) · [Agents — Day 1](https://docs.nuon.co/guides/agents/overview#day-1-install-for-a-customer)

- Watch the workflow until it finishes or needs a decision.
- At approvals: show the plan, then approve, reject, or approve-all as the human directs — or follow install approval settings if they allow unattended progress.
- If a step fails: read logs, then retry or skip when appropriate.
- When the workflow waits on the install stack: show stack setup and keep watching after the stack exists in AWS.
- Done when: the workflow is terminal and the install is up.

**6. Verify**

Docs: [Health checks](https://docs.nuon.co/guides/health-checks) · [Runners](https://docs.nuon.co/concepts/runners)

- Use install health / outputs from MCP.
- Whoami is served over HTTPS via the install DNS once components are deployed. Confirm with the install’s public URL when outputs are available.
