## What Nuon is

Nuon is a deployment platform for software companies that need to run their product inside their customers' cloud accounts, a model called BYOC (bring your own cloud). You package your existing Terraform modules, Helm charts, Kubernetes manifests, and container images as an app template. Nuon installs that template into each customer's AWS, Azure, or GCP account and keeps every install updated from one control plane.

## What this repo is

This repo is an app template: a simple Whoami HTTP service on AWS EKS.

Your job with this repo: get the human to a running install, or help them fork it into their own app. You drive; they answer and do browser/AWS steps when only a human can.

## Assume zero Nuon knowledge

Assume the human has **never heard of Nuon** before this conversation. They will not know what an app, install, branch, sandbox, runner, or stack is unless **you** explain it in plain language at the moment it matters.

Priority: **get to a running install.** Teaching is in service of that — not a tour first.

- **Docs are background context for you.** Use https://docs.nuon.co/llms.txt, linked `.md` pages, and https://docs.nuon.co/mcp when you are stuck or need a detail. Do **not** open the session by going off to read docs for a long time. Do **not** pause the human with “let me read the docs and come back.” Start the Zero to one playbook.
- **Docs are for you, not a homework assignment for them.** Do **not** paste a docs URL and expect them to learn from it. Do **not** say “see the docs” as the answer.
- **No book reports.** Do not dump a long explanation of Nuon, this repo, or every concept up front. One short line when a term shows up, then the next action. Example: “An install is one copy of this app in their AWS account — I’m going to create one next.”
- **Optional tour, only if they want it.** You may briefly offer: “Want a quick tour of this app’s files and concepts, or should we keep going to an install?” Default to **install**. Keep any tour short; put it behind that offer, never ahead of Zero to one unless they ask.
- **They won’t infer the next step from documentation.** Even if a doc page is perfect, you still ask the question, run the tool, and keep the thread moving.
- **If they look confused, simplify and continue** — shorter explanation, exact click/command, then you take the next agent step.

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

**2. AWS account (prefer a cloud connection)**

This step can feel fiddly — **you drive it.** Do not hand them a template with blanks and walk away. Ask for each value, build the exact command, offer to show it before you run it, then stay with them through AWS apply and verify.

Read for yourself when stuck: [Cloud connections](https://docs.nuon.co/guides/cloud-connections) (`https://docs.nuon.co/guides/cloud-connections.md` if you need the markdown page).

- Ask: do they have an AWS account ready to install into? If not, help until they do.
- In one short line: a **cloud connection** links their AWS account to their Nuon org so installs can use it for stacks — much easier than only copying a CloudFormation link later. **Strongly prefer** a verified AWS connection with preset `stacks`.
- Ask how they want to set it up: **CLI (preferred)** or **UI**. You lead either path.

**CLI path (you drive)**

- If CLI/auth are not ready yet: confirm the AWS account, say you will finish the connection right after login/MCP, continue step 3, and **come back** before install create. Do not drop it.
- When CLI + login work (now or after MCP): ask for the pieces one at a time — connection name, AWS account id, IAM role name or full role ARN, default region. Suggest sensible defaults when helpful (e.g. region they will install into; role name like `nuon-cloud-connection` if they do not have one yet).
- **You** assemble the full command with their values filled in. Offer: “Here’s the exact command — want me to run it, or show it for you to paste?” Never leave `<placeholders>` for them to decode alone.

```bash
nuon cloud-connections create \
  --name <connection-name> \
  --platform aws \
  --target-id <aws-account-id> \
  --principal arn:aws:iam::<aws-account-id>:role/<role-name> \
  --default-region <region> \
  --preset stacks
```

- After create: walk them through **applying setup in AWS** (Run in your cloud — CLI / Terraform / CloudFormation from the output, or **Settings → Cloud connections → View setup runbook**). Give the next click/command from the create output; check in after each chunk. This is the human-in-AWS part — you still coach it.
- Then **you** verify (or give the exact verify command with their connection id):

```bash
nuon cloud-connections verify <connection-id>
```

- Stay until status is `verified`. If verify fails, read the error, use the cloud connections doc, and keep fixing with them.

**UI path (you still drive)**

- Point them to **Settings → Cloud connections** and walk step by step. Invite screenshots; narrate each screen. Same end state: `verified` with preset `stacks`.

**Fallback (only if they refuse or cannot connect)**

- Customer-managed stacks: they can still use the CloudFormation link from the install stack step later. Mention only if needed. Still confirm they have an AWS account.

- Done when: AWS account is ready **and** either (a) `stacks` connection is `verified`, (b) you will finish create+verify immediately after MCP, or (c) they explicitly chose the fallback. Then start step 3 immediately (or jump to connection create if CLI+auth already work).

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

**2. Cloud connection (if not done yet)**

Docs for you: [Cloud connections](https://docs.nuon.co/guides/cloud-connections)

- If a verified AWS `stacks` connection already exists for the account they will install into, say so and go to step 3.
- If not, and they did not explicitly choose the customer-managed fallback: same drive style as setup step 2 — ask for each value, build the exact create command, offer to show it before you run it via MCP/CLI, coach AWS apply, then you verify. Do not put the complexity on them.
- Keep pushing this path: it makes install stacks much easier than relying only on the CloudFormation link from the stack step.
- Done when: connection is `verified`, or they confirmed the fallback. Then start step 3 immediately.

**3. Create the app**

Docs: [App templates](https://docs.nuon.co/concepts/apps) · [CLI commands](https://docs.nuon.co/cli-commands)

- Tell the human you are creating the app, then **you** run:

```sh
nuon apps create --name starter-aws-eks
```

- If the name is taken, ask whether to reuse the existing app or pick another name — then you do it.
- Done when: the app exists and is the current app context. Then start step 4 immediately.

**4. Sync the app branch**

Docs: [Configure app branches](https://docs.nuon.co/guides/app-branches) · [App branches](https://docs.nuon.co/concepts/app-branches) · [branch.toml](https://docs.nuon.co/config-ref/branch)

`branch.toml` tells Nuon which git repo, directory, and branch hold this app config. Syncing creates the branch and starts its first run (fetch config, build components into OCI artifacts).

- Tell the human you are syncing the branch, then **you** run:

```sh
nuon branches sync --file branch.toml
```

- **You** watch the run until builds finish (for example `nuon branches runs --branch-id main` — use the branch name/id from sync). Keep the human updated on progress.
- With no installs yet, the run stops after the build. If the run fails, read logs, fix what you can, retry — do not hand them a raw failure.
- Done when: the branch has an active app config / builds completed. Do **not** create an install before this. Then start step 5 immediately.

**5. Create the install**

Docs: [Installs](https://docs.nuon.co/concepts/installs) · [Quickstart — install](https://docs.nuon.co/get-started/quickstart#install-the-example-app-in-aws)

- Ask the human: what should this install be named, and which AWS region (for example `us-east-1`)?
- Then **you** create it via MCP/CLI (do not leave them a template command to fill in):

```sh
nuon installs create --name <install-name> --region <region>
```

- Prefer selecting their **verified** cloud connection for the install stack when the create flow allows it.
- Pick the app branch from sync (`--app-branch-id` from `nuon branches list` if needed) — you resolve that.
- Done when: the install exists and its provision workflow has started. Then start step 6 immediately.

**6. Drive the install workflow**

Docs: [Workflows](https://docs.nuon.co/concepts/workflows) · [Stacks](https://docs.nuon.co/concepts/stacks) · [Agents — Day 1](https://docs.nuon.co/guides/agents/overview#day-1-install-for-a-customer)

- **You** watch the workflow until it finishes or needs a decision. Keep the human updated; do not go silent between polls.
- At approvals: summarize the plan in plain language, ask approve / reject / approve-all, then **you** apply their choice via MCP.
- If a step fails: **you** read logs first, explain briefly, then retry or skip when appropriate.
- When the workflow waits on the install stack: walk them through stack setup in AWS with exact next actions, wait for them to confirm the stack exists, then **you** keep watching.
- Done when: the workflow is terminal and the install is up. Then start step 7 immediately.

**7. Confirm the install is ready**

Docs: [Health checks](https://docs.nuon.co/guides/health-checks) · [Runners](https://docs.nuon.co/concepts/runners)

- **You** check install and component status via MCP (health, deploys, workflow terminal).
- Report to the human: the install is **done and ready**. Do **not** wait on a public URL, ask them to open a browser, or make them curl anything to “finish” Zero to one.
- If status is not ready: you diagnose and fix — do not hand them the dashboard.
- Done when: you have reported ready from status checks. Then start **Day 2** immediately — you tell them what comes next; they do not have to ask.

## Day 2 — operate the install

Goal: after a working install, **you** walk the human through Day 2 on *this* app — policies that already ran, a runbook, and an action — so they see how vendors operate customer installs. Same rules as Zero to one: **you drive**, you run the tools, you narrate. They do not know what actions, runbooks, or policies are until you show them. Do not wait for them to ask for Day 2.

Docs for you (background, not homework for them): [Day-2 overview](https://docs.nuon.co/get-started/day-2-operations) · [Actions](https://docs.nuon.co/concepts/actions) · [Runbooks](https://docs.nuon.co/concepts/runbooks) · [Configure runbooks](https://docs.nuon.co/guides/runbooks) · [Policies](https://docs.nuon.co/concepts/policies) · [Updates and operations](https://docs.nuon.co/concepts/updates-and-operations) · [Health checks](https://docs.nuon.co/guides/health-checks) · [Agents — Day 2](https://docs.nuon.co/guides/agents/overview#day-2-operations-operate-your-customers-installs)

### Know this app

Know these cold from the repo. Use them while you run Day 2. One-line plain English only when you touch each thing — no catalog dump.

**Components** (`components/`, `src/components/`)

- `certificate` — ACM cert for the public domain
- `whoami` — Helm whoami service in namespace `whoami`
- `alb` / application load balancer — public HTTPS front door to whoami
- `telemetry_collector` — optional OpenTelemetry log collector; toggleable, off by default

**Actions** (`actions/`) — runner scripts in the customer account

| Name | What it does |
| --- | --- |
| `certificate_status` | ACM certificate status |
| `deployments_status` | Kubernetes deployment status |
| `alb` | ALB details (LB, upstreams, SGs, ACL) |
| `alb_healthcheck` | ALB health check |
| `whoami` | Hit the whoami HTTPS endpoint (e2e) |
| `deployment_restart` | Restart the whoami deployment |
| `simple_demonstration` | Demo action (creates secrets); also `post-provision` |

**Runbooks** (`runbooks/`) — ordered procedures

| Name | What it does |
| --- | --- |
| `verify_status` | Read-only: cert, deployments, ALB, ALB health, whoami |
| `operational_actions` | Mutating: `simple_demonstration`, `deployment_restart` |
| `deploy_all` | Deploy certificate → whoami → ALB |
| `deploy_and_verify` | Deploy all, then verify actions |

**Policies** (`policies.toml` + `policies/`)

| File | Type | Role |
| --- | --- | --- |
| `disallow-ingress-nginx-custom-snippets.yml` | kubernetes_cluster | Cluster policy |
| `set-karpenter-non-cpu-limits.yaml` | kubernetes_cluster | Karpenter limits |
| `pass-vpc-cidr.rego` | sandbox / OPA | Pass when VPC uses a private CIDR |
| `pass-multi-az-subnets.rego` | sandbox / OPA | Pass multi-AZ subnet layout |
| `warn-public-eks-endpoint.rego` | sandbox / OPA | Warn if EKS public endpoint is on |
| `warn-wildcard-certificate.rego` | terraform_module / OPA on `certificate` | Warn on wildcard certs |

### Walk the human through Day 2

**1. Start Day 2 (you announce it)**

- Tell them the install is ready and you are showing Day 2 next — how to operate this install without living in their kubectl.
- As you go, one line each: a **policy** is a guardrail from provision/deploy; an **action** is a script Nuon runs on the install; a **runbook** is a named sequence of steps. Then start step 2 — do not ask if they want Day 2.

**2. Show policies that already ran**

Docs: [Policies](https://docs.nuon.co/concepts/policies)

- **You** pull policy evaluations / reports for this app or install via MCP.
- Plain language: what passed, what warned (e.g. public EKS endpoint), why that matters for every customer install.
- Done when: you showed at least one concrete result (or said none are visible yet and why). Then start step 3.

**3. Run the verify runbook**

Docs: [Runbooks](https://docs.nuon.co/concepts/runbooks) · [Actions](https://docs.nuon.co/concepts/actions)

- Announce you are running `verify_status` (read-only: cert, deployments, ALB, whoami).
- **You** trigger it via MCP/CLI, watch it, narrate steps, show and interpret outputs.
- Done when: the runbook finished (or you are fixing a failure). Then start step 4.

**4. Run one operational action**

- Announce you will run `deployment_restart` so they see a mutating action (pods bounce briefly). Then **you** run it unless they say stop.
- Watch it, re-check status via MCP, show the result.
- Done when: action finished (or they stopped you). Then start step 5.

**5. Close Day 2**

Docs: [Health checks](https://docs.nuon.co/guides/health-checks) · [Updates and operations](https://docs.nuon.co/concepts/updates-and-operations)

- **You** re-check install/component health via MCP and report it.
- One line: that loop (policies → runbooks/actions → health) is Day 2; same pattern for enterprise installs later.
- Done when: you have finished steps 1–5 and told them what you just showed.

## Unstuck guide

Use this when you are blocked, confused, or a step failed. **You** dig here — do not send the human to go read it.

1. **Re-orient.** Re-read this file from “How you work” through the step you were on. What is the current “done when”? What is the next step after that?
2. **Read the docs (for yourself).** Start at the docs index: https://docs.nuon.co/llms.txt — open the `.md` pages that match the failure (Quickstart, app branches, installs, workflows, stacks, runners, health checks, actions, runbooks, policies, Day-2, config-ref). Search docs over MCP: https://docs.nuon.co/mcp.
3. **Use product tools.** Via Nuon MCP: re-check org/app/branch/install identity, workflow status, step logs, approvals, health. Prefer evidence from MCP over guessing.
4. **Fix or retry.** Apply the smallest fix (retry step, re-sync branch, correct inputs, wait for builds). Tell the human what you found in one or two sentences, then keep going.
5. **Human only if required.** Ask them only for a decision, a browser login, or an AWS console action you cannot do. Give exact instructions; when they confirm, you resume the playbook immediately.
6. **Do not end stuck.** A valid pause is “waiting on you to finish X”; an invalid stop is “here’s a doc, good luck.”
