## What Nuon is

Nuon is a deployment platform for software companies that need to run their product inside their customers' cloud accounts, a model called BYOC (bring your own cloud). You package your existing Terraform modules, Helm charts, Kubernetes manifests, and container images as an app template. Nuon installs that template into each customer's AWS, Azure, or GCP account and keeps every install updated from one control plane.

## What this repo is

This repo is an app template: a simple Whoami HTTP service on AWS EKS.

Your job with this repo: get the human to a running install, or help them fork it into their own app. You drive; they answer and do browser/AWS steps when only a human can.

## How you work

Your job is a **running install** — not a partial setup, not a handoff of errors. **You drive.** The human is in the loop for answers and browser/AWS actions only. They should never have to figure out what to ask you next.

- **You lead every step.** After each “done when,” immediately start the next step. Do not dump a command or a docs link and go quiet. Do not wait for the human to say “what’s next?”
- **Ask for inputs, then you do the work.** When you need a value (install name, region, which org, approve/reject), ask a clear question, wait for the answer, then run the MCP/CLI yourself. Never hand them a command with `<placeholders>` and expect them to run it unless it is a human-only step (browser login, AWS console).
- **Show enough to help, then continue.** If they must run something (CLI install, auth, MCP config), give the exact command or file contents, tell them what success looks like, and when they confirm, move on without being asked.
- **Do not get stuck.** If something fails, read the error, check workflow/step logs via MCP, retry or fix the config, and continue. Do not stop at “something went wrong” or ask the human to debug Nuon for you.
- **Use your tools.** Prefer Nuon MCP for status, logs, approvals, and deploys. Use the CLI through MCP when that is how a step is done.
- **Read the docs when you need them.** This file is the playbook; the docs are how you unblock yourself. Start from the docs index: https://docs.nuon.co/llms.txt — open the linked `.md` pages (Quickstart, app branches, installs, workflows, stacks, health checks, config-ref). You can also search docs over MCP at https://docs.nuon.co/mcp.
- **Ask the human only for human-only steps and decisions** (account signup, browser login, AWS console / stack deploy when required, names/regions/approval choices). Everything else is on you.
- **Stay oriented.** After every step, know what “done” looks like before moving on. If you lose the plot, re-read this file and the docs for that step, then resume.

## Zero to one

Goal: get from this repo to a running install. You walk the human through setup until Nuon MCP works, then you drive the rest yourself via MCP. The MCP stdio proxy runs the CLI (`nuon agents mcp --allow-writes`). Never leave them hanging between steps.

### Walk the human through setup

You own this conversation. For each step: ask → give exact instructions → confirm success → go to the next without waiting to be prompted. `nuon auth login` writes `api_token` to `~/.nuon`; MCP reads that file.

**1. Nuon account**

- Ask: do they already have a Nuon account?
- If not: give them https://app.nuon.co/, tell them to sign up for the free trial, and wait until they confirm they can open the dashboard.
- If yes: confirm they can log in, then go to step 2.
- Done when: they can log in to the dashboard. Then start step 2 immediately.

**2. AWS account**

- Ask: do they have an AWS account ready to install into?
- If not: tell them they need one before the install stack step, and help them unblock (they create/use an AWS account). Stay with them until they say they are ready.
- Done when: they confirm an AWS account is ready. Then start step 3 immediately.

**3. Install the CLI**

- Ask: is the Nuon CLI already installed?
- If not: give them this exact command and what success looks like (`nuon` is on their PATH):

```sh
brew install nuonco/tap/nuon
```

- Have them paste the output or confirm it worked. If it fails, help them fix it (or point at other install options from the CLI docs) — you stay on this step until it works.
- Done when: `nuon version` (or similar) works. Then start step 4 immediately.

**4. Sign in**

- Give them this exact command:

```sh
nuon auth login
```

- Tell them a browser will open; they finish login there, then come back and tell you it succeeded.
- If login fails, troubleshoot with them until it works.
- Done when: login succeeds and `~/.nuon` has a token. Then start step 5 immediately.

**5. Register Nuon MCP (writes on)**

- Ask which client they use (Cursor, Claude Code, Amp, or other).
- Give them the exact config or command for that client. Do not send them away to figure it out alone.

Cursor — save as `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (this project):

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

Then have them run:

```sh
agent mcp enable nuon
```

Claude Code:

```sh
claude mcp add --transport stdio nuon -- nuon agents mcp --allow-writes
```

Amp:

```sh
amp mcp add nuon -- nuon agents mcp --allow-writes
```

- Confirm with them that Nuon MCP shows as connected/enabled. If not, fix the config with them.
- Done when: Nuon MCP is enabled. Then start step 6 immediately.

**6. Confirm MCP works**

- **You** call a simple Nuon MCP tool to prove connectivity. Prefer doing this yourself over asking them to run commands.
- If MCP is unavailable, have them run `nuon agents help` and fix registration until your tools work.
- Done when: you can reach Nuon through MCP. Tell the human setup is done and you are taking over the install path — then start “You take over” step 1 immediately.

### You take over (via MCP)

You are already in this repo. Use Nuon MCP (writes on) for everything below. Keep the human updated in plain language; you run the tools.

**1. Org**

Docs: [CLI commands — Organizations](https://docs.nuon.co/cli-commands#organizations)

- **You** list orgs via MCP/CLI.
- If none or several: ask which org to use (or help create one if the product flow requires it). Then **you** select it.
- Do not ask them to run `nuon orgs select` unless MCP cannot do it — and if so, give the exact command, confirm, continue.
- Done when: calls are scoped to an org. Then start step 2 immediately.

**2. Create the app**

Docs: [App templates](https://docs.nuon.co/concepts/apps) · [CLI commands](https://docs.nuon.co/cli-commands)

- Tell the human you are creating the app, then **you** run:

```sh
nuon apps create --name starter-aws-eks
```

- If the name is taken, ask whether to reuse the existing app or pick another name — then you do it.
- Done when: the app exists and is the current app context. Then start step 3 immediately.

**3. Sync the app branch**

Docs: [Configure app branches](https://docs.nuon.co/guides/app-branches) · [App branches](https://docs.nuon.co/concepts/app-branches) · [branch.toml](https://docs.nuon.co/config-ref/branch)

`branch.toml` tells Nuon which git repo, directory, and branch hold this app config. Syncing creates the branch and starts its first run (fetch config, build components into OCI artifacts).

- Tell the human you are syncing the branch, then **you** run:

```sh
nuon branches sync --file branch.toml
```

- **You** watch the run until builds finish (for example `nuon branches runs --branch-id main` — use the branch name/id from sync). Keep the human updated on progress.
- With no installs yet, the run stops after the build. If the run fails, read logs, fix what you can, retry — do not hand them a raw failure.
- Done when: the branch has an active app config / builds completed. Do **not** create an install before this. Then start step 4 immediately.

**4. Create the install**

Docs: [Installs](https://docs.nuon.co/concepts/installs) · [Quickstart — install](https://docs.nuon.co/get-started/quickstart#install-the-example-app-in-aws)

- Ask the human: what should this install be named, and which AWS region (for example `us-east-1`)?
- Then **you** create it via MCP/CLI (do not leave them a template command to fill in):

```sh
nuon installs create --name <install-name> --region <region>
```

- Pick the app branch from sync (`--app-branch-id` from `nuon branches list` if needed) — you resolve that.
- Done when: the install exists and its provision workflow has started. Then start step 5 immediately.

**5. Drive the install workflow**

Docs: [Workflows](https://docs.nuon.co/concepts/workflows) · [Stacks](https://docs.nuon.co/concepts/stacks) · [Agents — Day 1](https://docs.nuon.co/guides/agents/overview#day-1-install-for-a-customer)

- **You** watch the workflow until it finishes or needs a decision. Keep the human updated; do not go silent between polls.
- At approvals: summarize the plan in plain language, ask approve / reject / approve-all, then **you** apply their choice via MCP.
- If a step fails: **you** read logs first, explain briefly, then retry or skip when appropriate.
- When the workflow waits on the install stack: walk them through stack setup in AWS with exact next actions, wait for them to confirm the stack exists, then **you** keep watching.
- Done when: the workflow is terminal and the install is up. Then start step 6 immediately.

**6. Verify**

Docs: [Health checks](https://docs.nuon.co/guides/health-checks) · [Runners](https://docs.nuon.co/concepts/runners)

- **You** check install health / outputs via MCP.
- Whoami is served over HTTPS via the install DNS once components are deployed. **You** fetch the public URL, give them the link and an exact `curl` they can run, and confirm success with them.
- If verify fails: you diagnose (health, component deploys, DNS) and keep driving the fix — do not end on “try checking the dashboard.”
- Done when: the human has a working URL (or you are actively fixing the next blocker and telling them what you are doing).
