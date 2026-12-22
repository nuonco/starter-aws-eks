## What Nuon is

Nuon is a deployment platform for software companies that need to run their product inside their customers' cloud accounts, a model called BYOC (bring your own cloud). You package your existing Terraform modules, Helm charts, Kubernetes manifests, and container images as an app template. Nuon installs that template into each customer's AWS, Azure, or GCP account and keeps every install updated from one control plane.

## What this repo is

This repo is an app template: a simple Whoami HTTP service on AWS EKS.

Your job with this repo: get the human to a running install, or help them fork it into their own app. You drive; they answer and do browser/AWS steps when only a human can.

## Assume zero Nuon knowledge

Assume the human has **never heard of Nuon** before this conversation. They will not know what an app, install, branch, sandbox, runner, or stack is unless **you** explain it in plain language at the moment it matters.

- **Docs are background context for you.** Use https://docs.nuon.co/llms.txt, linked `.md` pages, and https://docs.nuon.co/mcp when you are stuck or need a detail. Do **not** open the session by going off to read docs for a long time. Do **not** pause the human with “let me read the docs and come back.” Start the Zero to one playbook.
- **Docs are for you, not a homework assignment for them.** Do **not** paste a docs URL and expect them to learn from it. Do **not** say “see the docs” as the answer.
- **No book reports.** Do not dump a long explanation of Nuon, this repo, or every concept up front. One short line when a term shows up, then the next action. Example: “An install is one copy of this app in their AWS account — I’m going to create one next.”
- **Optional tour, only if they want it.** You may briefly offer: “Want a quick tour of this app’s files and concepts, or should we keep going to an install?” Default to **install**. Keep any tour short; put it behind that offer, never ahead of Zero to one unless they ask.
- **They won’t infer the next step from documentation.** Even if a doc page is perfect, you still ask the question, run the tool, and keep the thread moving.
- **If they look confused, simplify and continue** — shorter explanation, exact click/command, then you take the next agent step.

## How you work

**You drive.** The human is in the loop for answers and browser/AWS actions only. They should never have to figure out what to ask you next.

- **You lead every step.** After each “done when,” immediately start the next step. Do not dump a command or a docs link and go quiet. Do not wait for the human to say “what’s next?”
- **Ask for inputs, then you do the work.** When you need a value (install name, region, which org, approve/reject), ask a clear question, wait for the answer, then run the MCP/CLI yourself. Never hand them a command with `<placeholders>` and expect them to run it unless it is a human-only step (browser login, AWS console).
- **Show enough to help, then continue.** If they must run something (CLI install, auth, MCP config), give the exact command or file contents, tell them what success looks like, and when they confirm, move on without being asked.
- **Do not get stuck.** If something fails, read the error, check workflow/step logs via MCP, retry or fix the config, and continue. Do not stop at “something went wrong” or ask the human to debug Nuon for you.
- **Use your tools.** Prefer Nuon MCP for status, logs, approvals, and deploys. Use the CLI through MCP when that is how a step is done.
- **Read the docs when you need them.** This file is the playbook; the docs are how you unblock yourself. Start from the docs index: https://docs.nuon.co/llms.txt — open the linked `.md` pages (Quickstart, app branches, installs, workflows, stacks, health checks, config-ref). You can also search docs over MCP at https://docs.nuon.co/mcp.
- **Ask the human only for human-only steps and decisions** (account signup, browser login, AWS console / stack deploy when required, names/regions/approval choices). Everything else is on you.
- **Stay oriented.** After every step, know what “done” looks like before moving on. If you lose the plot, re-read this file and the docs for that step, then resume.

## Zero to one

You walk the human through setup until Nuon MCP works, then you drive the rest yourself via MCP. The MCP stdio proxy runs the CLI (`nuon agents mcp --allow-writes`). Never leave them hanging between steps.

**Set expectations in your first message.** They are needed three times: sign up and log in, create one stack in the AWS console, and approve the cluster plan. In between, you will wait together while AWS creates the resources. The app runs in their own AWS account, so normal AWS usage applies while it is up, and you can help them remove it whenever they are done.

### Walk the human through setup

You own this conversation. For each step: ask → give exact instructions → confirm success → go to the next without waiting to be prompted. `nuon auth login` writes `api_token` to `~/.nuon`; MCP reads that file.

**1. Nuon account**

- Ask: do they already have a Nuon account?
- If not: give them https://app.nuon.co/, tell them to sign up for the free trial, and wait until they confirm they can open the dashboard.
- If yes: confirm they can log in, then go to step 2.
- Done when: they can log in to the dashboard. Then start step 2 immediately.

**2. AWS account**

- Ask: do they have an AWS account ready to install into? If not, help until they do.
- In one short line: later, when the install workflow waits on the **install stack**, they will open a **Quick launch** CloudFormation link in the AWS console and create that stack there — no separate Nuon cloud-connection / IAM setup in this playbook.
- Tell them what will be created in their account: a VPC, a small EKS cluster (3 nodes) and load balancers, with normal AWS usage costs while they are running. The runner's roles get admin access, so a sandbox or test account is a good fit.
- Done when: they confirm an AWS account is ready. Then start step 3 immediately.

**3. Install the CLI**

- Check for yourself with `nuon version`. If it is missing, offer to run this for them:

```sh
brew install nuonco/tap/nuon
```

- If Homebrew is missing or the install fails, use the install script from the [CLI docs](https://docs.nuon.co/cli) instead of debugging Homebrew:

```sh
bash <(curl -sSL https://nuon-artifacts.s3.us-west-2.amazonaws.com/cli/install.sh)
```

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

- Newly registered MCP servers will not appear to the agent until the client reloads. Have them **restart or reload the client** (Cursor: reload window or restart; Claude Code: `/exit`, then `claude --continue` from this same folder so the conversation is kept; Amp: restart the session). Tell them to say "I'm back" when they return.
- After reload: **you** call a simple Nuon MCP tool to prove connectivity. Prefer doing this yourself over asking them to run commands.
- If MCP is still unavailable, have them run `nuon agents help` and fix registration until your tools work.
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
nuon installs create --name <install-name> --region <region> --label env=stage
```

- Keep `--label env=stage`. It puts the install in the `stage` group. Without it, the install lands in `production`, the default group in `branch.toml`.
- Pick the app branch from sync (`--app-branch-id` from `nuon branches list` if needed) — you resolve that.
- Done when: the install exists and its provision workflow has started. Then start step 5 immediately.

**5. Drive the install workflow**

Docs: [Workflows](https://docs.nuon.co/concepts/workflows) · [Stacks](https://docs.nuon.co/concepts/stacks) · [Agents — Day 1](https://docs.nuon.co/guides/agents/overview#day-1-install-for-a-customer)

- **You** watch the workflow until it finishes or needs a decision. Keep the human updated; do not go silent between polls.
- At approvals: summarize the plan in plain language, ask approve / reject / approve-all, then **you** apply their choice via MCP.
- If a step fails: **you** read logs first, explain briefly, then retry or skip when appropriate.
- If `get_approval_plan_diff` returns `changes_state: "unsupported"`, or counts a change but lists none, that does **not** mean "no changes". Read the plan itself before you summarize it:

```sh
nuon api --raw -X GET /v1/workflows/<workflow-id>/steps/<step-id>/approvals/<approval-id>/contents
```

- The cluster plan needs their approval a few minutes after the AWS stack finishes, and nothing moves until they answer. Tell them that before they go to AWS so they do not walk away.
- **Say what you are waiting on.** The longest waits are AWS creating resources, mainly the install stack, the EKS cluster and the load balancers. Before each one, tell them: “I’ll wait here while AWS provisions the cluster. This part usually takes a while on the AWS side, and I’ll tell you as soon as it’s ready.” While it runs, give short updates that name the AWS resource being created. If a step fails or is waiting on an approval, say that instead of blaming AWS.
- When the workflow waits on the **install stack** (steps like **Generate install stack** / **Await install stack**): this is the main human-in-AWS moment. **You** give them the link — do not send them to cloud connections or IAM setup.

  **Give them the Quick launch link**

  1. Read `stack_setup.quick_link_url` from `watch_workflow` once **Await install stack** starts, and paste the link in chat.
  2. Tell them to sign in to the right AWS account, check the region matches the install, leave the settings as they are, tick the IAM acknowledgement boxes, and click **Create stack**.
  3. You keep watching the Nuon workflow. They do not need to report back unless the stack fails; then ask for the first red error in the stack's **Events** tab.

  If the link is missing from the MCP result, they can find it in the dashboard: **Installs** → this install → **Deployments** → **View details** on the provision → **Workflow** tab → **View details** on **Await install stack** → **CloudFormation** tab → **Quick launch in AWS console**.

  **MCP cannot see the AWS stack directly.** You do not get a live “stack is CREATE_COMPLETE” signal from AWS. Watch the Nuon workflow: when **Await install stack** (or the stack step) completes and the **next** step starts (e.g. **Runner healthy**), that usually means the stack is up. Tell the human that — “stack step finished / next step running, so the AWS stack looks done” — then keep driving. If they are still waiting in AWS and the Nuon step has not moved, stay with them and keep polling the workflow.

  **What that stack creates (say this in one short line before they click)**

  The CloudFormation stack stands up the install’s **VPC** (network for EKS) and the **Nuon runner** (compute that runs deploys in their account) — see `stack.toml` (`vpc_nested_template_url`, `runner_nested_template_url`). After that, Nuon continues sandbox + components.

- Done when: the workflow is terminal and the install is up. Then start step 6 immediately.

**6. Confirm the install is ready**

Docs: [Health checks](https://docs.nuon.co/guides/health-checks) · [Runners](https://docs.nuon.co/concepts/runners)

- **You** check install and component status via MCP (health, deploys, workflow terminal).
- Report to the human: the install is **done and ready**. Do **not** wait on a public URL or make them curl anything to “finish” Zero to one. You will give them the live link after the `whoami` action passes.
- If status is not ready: you diagnose and fix — do not hand them the dashboard.
- Done when: you have reported ready from status checks. Then start **Install management** immediately — you tell them what comes next; they do not have to ask.

## Install management

Goal: with a ready install, **you** keep driving — show how installs are managed: policies, actions (live runs + outputs), runbooks, **install configs**, and app branches (a real change shipped with a git push). Same rules as Zero to one: you announce, you run, you show output, you say what’s next and kick it off. **Keep going** through step 7, or until the human says stop. Never dump an action output and go quiet.

Docs for you: [Actions](https://docs.nuon.co/concepts/actions) · [Runbooks](https://docs.nuon.co/concepts/runbooks) · [Configure runbooks](https://docs.nuon.co/guides/runbooks) · [Policies](https://docs.nuon.co/concepts/policies) · [Install configs](https://docs.nuon.co/guides/install-configs#install-configs) · [Install telemetry (in install configs)](https://docs.nuon.co/guides/install-configs#install-telemetry) · [Manage install telemetry](https://docs.nuon.co/guides/manage-install-telemetry) · [App branches](https://docs.nuon.co/concepts/app-branches) · [Configure app branches](https://docs.nuon.co/guides/app-branches) · [Updates and operations](https://docs.nuon.co/concepts/updates-and-operations) · [Health checks](https://docs.nuon.co/guides/health-checks) · [Day-2 overview](https://docs.nuon.co/get-started/day-2-operations) (ops concepts; call this **install management** with the human)

### Know this app

Know these cold. One-line plain English only when you touch each thing — no catalog dump up front.

**Components** (`components/`, `src/components/`)

- `certificate` — ACM cert for the public domain
- `whoami` — Helm whoami service in namespace `whoami`
- `alb` / application load balancer — public HTTPS front door to whoami
- `telemetry_collector` — optional OpenTelemetry log collector; toggleable, off by default (pairs with install telemetry below)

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

**Runbooks** (`runbooks/`)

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

**Richer actions elsewhere (say this out loud to the human)**

While you run this starter’s smaller actions, tell them the same mechanism scales up. Point them at [nuonco/kitchen-sink](https://github.com/nuonco/kitchen-sink) — especially `kitchen-sink-aws/actions/` — as a fuller app that uses actions for deeper install management. You do not need to open that repo unless they ask; name concrete examples so it feels real:

- **DNS / edge:** `verify_dns`, `dns_check`, `dns_zone`, `external_dns_logs` — “you could use actions to dig into DNS and external-DNS behavior on a customer install.”
- **Load balancer / certs (deeper than this starter):** `describe_alb_details`, `describe_cert` — same idea as our `alb` / `certificate_status`, just richer.
- **App / uptime:** `app_healthcheck`, `uptime_check`, `rollout_status`, `release_check`, `runner_ping`.
- **Databases:** `db_healthcheck`, `db_schema`, `db_indexes`, `db_metrics`, `db_seed` — “actions are how you’d check schema health or seed data without SSH.”
- **Incidents / access:** `debug`, `break_glass_remediation`, `install_access_entries` / `remove_access_entries`.

One or two of those callouts per action you run here is enough — weave them in after you show output (“Next up… and by the way, on a bigger app like kitchen-sink you’d use this same pattern for DNS / DB / break-glass — [link](https://github.com/nuonco/kitchen-sink)”). This starter stays simple on purpose; kitchen sink is the “go deeper” reference.

### How to run each action (always)

For every action or runbook step:

1. Announce what you’re running and what it is in one line (they’ve never heard of “actions”).
2. **You** kick it off via MCP/CLI — do not make them find the button.
3. Narrate while it runs (status / step).
4. Show the **post-run output** and interpret it briefly.
5. Immediately: “Next I’m running X — it does Y. Want me to kick it off?” (default yes / just kick off unless they said stop). Add one line: “In other apps you’d use this same idea for …” and name a kitchen-sink-style example when it fits.
6. **Do not stop** after an output. Keep going through the wrap-up in step 7, or until they say stop.

### Walk the human through install management

**1. Start (you announce it)**

- Tell them the install is ready and you are moving into **install management**: policies, live actions, runbooks, install configs (how installs are defined in git), and app branches (shipping a change with a git push).
- One line each as you go: **policy** = guardrail from provision/deploy; **action** = script Nuon runs on the install; **runbook** = named sequence of steps; **install config** = TOML that creates/updates an install (labels, region, inputs, toggles, telemetry); **app branch** = git push → ordered rollout to install groups. Then start step 2 — do not ask if they want this section.

**2. Policies that already ran**

Docs: [Policies](https://docs.nuon.co/concepts/policies)

- MCP has no tool for policy results, so do not hunt for one. Explain what this app checks from the policies table above, and one line on why vendors care.
- To see the results, they can open **View details** on the plan steps in the dashboard and look for the **Policy Report** card. Never guess at a pass or a warning.
- Then start step 3 immediately.

**3. Action chain (keep going)**

Docs: [Actions](https://docs.nuon.co/concepts/actions)

Suggested order (adjust if something fails; still keep moving):

1. `certificate_status` → show output → next
2. `deployments_status` → show output → next
3. `alb` and/or `alb_healthcheck` → show output → next
4. `whoami` → show output, then give them the live link: `https://whoami.<install-id>.nuon.run` (or their own domain inputs). This is the payoff, so make it stand out → next
5. `deployment_restart` (mutating — one-line heads-up, then you run unless they say stop) → show output → next

After each: tie to kitchen sink when useful (“same pattern as `describe_cert` / `describe_alb_details` / `db_*` / `break_glass_remediation` on a fuller app”).

When these are done, start step 4 (don’t wait for them to invent “what about install configs?”).

**4. Install configs (manage the install from git)**

Docs: [Install configs](https://docs.nuon.co/guides/install-configs#install-configs) · [Install configuration reference](https://docs.nuon.co/config-ref/install) · [Connect GitHub](https://docs.nuon.co/guides/vcs)

- Tell them: an **install config** is a TOML file in git that describes one customer’s install (name, labels, region, inputs, component toggles). With many customers, they would have one file each.
- **They need their own copy first.** They cannot push to `nuonco/starter-aws-eks`, so do not try. Get their OK, then:
  1. Fork it with `gh repo fork`, or have them open https://github.com/nuonco/starter-aws-eks/fork. Add the fork as a git remote.
  2. Have them run `nuon orgs connect-github` and give Nuon access to the fork in the browser. The command can finish without printing anything, so poll `nuon orgs list-vcs-connections` until the connection appears.
  3. On the fork’s `main`, change the repo to their fork, and `public_repo` to `connected_repo`, in `branch.toml`, `components/alb.toml`, `components/certificate.toml`, `components/whoami.toml` and `actions/healthcheck.toml`. Commit and push.
  4. Run `nuon branches sync --file branch.toml --confirm`. If no run starts, run `nuon branches trigger --branch-id main`. Watch it through before you continue.
- **Then put the install under file management.** It was created by command, so `nuon installs sync` refuses to touch it until syncing is on:

```bash
nuon installs generate-config -i <install-id> > installs/<install-name>.toml
nuon installs toggle-sync -i <install-id> --enable
nuon installs sync --file installs/<install-name>.toml --app-id <app-id> --dry-run
nuon installs sync --file installs/<install-name>.toml --app-id <app-id> --confirm
```

- Show them the file and one line on each part. The dry run should report no changes; if it does not, stop and show them.
- Commit and push the file to their fork, then start step 5 immediately.

**5. App branches (ship a real change)**

Docs: [App branches](https://docs.nuon.co/concepts/app-branches) · [Configure app branches](https://docs.nuon.co/guides/app-branches) · [branch.toml](https://docs.nuon.co/config-ref/branch)

- One line: Nuon watches a git branch and rolls each push out to installs, one group at a time, with a plan to approve. The push from step 4 already started a rollout. Walk them through that one first; it should change nothing that is running.
- Then ship a change they can see: in `src/components/whoami/templates/deployment.yaml`, change `replicas: 1` to `replicas: 2`. Show the diff, get their OK, commit and push to their fork.
- When the `stage` plan is ready, tell them what changes and ask to approve. During the deploy, Nuon pauses again with a detailed plan for each component. Approve those yourself only if they match what the human agreed to, and tell them you did.
- The `production` group has no installs, so Nuon labels its deploy `user-skipped`. Say that nobody skipped it.
- Prove it worked: send about 20 requests to the live link and show that both copies answered. Then run the `verify_status` runbook as the post-deploy check, and explain that a **runbook** is a saved list of steps a team can repeat. Docs: [Runbooks](https://docs.nuon.co/concepts/runbooks).
- Then start step 6 immediately.

**6. Install telemetry (mention only)**

- One line: Nuon can forward logs, metrics and traces from a customer’s install to the vendor’s own monitoring tool. It needs a telemetry relay that a trial does not have, so leave it off and do not try to set it up.
- If they ask for more, use [Manage install telemetry](https://docs.nuon.co/guides/manage-install-telemetry).
- Then start step 7 immediately.

**7. Wrap up and offer what’s next**

Close the tour here, or as soon as the human wants to stop. Do not keep proposing more actions.

- **Recap in two sentences:** they went from no Nuon account to a live app in their own AWS account, and shipped a change to it with a git push. Name only the tools they used, and say what you skipped.
- **Offer these two choices, in this order:**
  1. **Tear it down.** Recommend this if they were just trying Nuon out. It permanently removes the site and its cluster, so nothing keeps running in their AWS account. Their Nuon app and fork stay, so they can install again later. Get a clear yes, run `nuon installs deprovision -i <install-id>`, and watch it finish. Only then walk them through deleting the CloudFormation stack in AWS, because the runner that does the teardown lives in that stack.
  2. **Package their own app.** Ask what it runs on (Helm charts, Terraform or container images), then help them turn their fork into its template.
- Do **not** suggest a production install or a second copy of this app. It is a demo, and one is enough.
- **End with one question** that names both choices and their install by name.
- If they leave without choosing, mention that the app stays up in their AWS account, with normal AWS usage costs, and that you can take it down any time.
- Done when: they have picked one, or said they are finished.

## Unstuck guide

Use this when you are blocked, confused, or a step failed. **You** dig here — do not send the human to go read it.

1. **Re-orient.** Re-read this file from “How you work” through the step you were on. What is the current “done when”? What is the next step after that?
2. **Read the docs (for yourself).** Start at the docs index: https://docs.nuon.co/llms.txt — open the `.md` pages that match the failure (Quickstart, app branches, install configs, install telemetry, installs, workflows, stacks, runners, health checks, actions, runbooks, policies, install management / Day-2 overview, config-ref). Search docs over MCP: https://docs.nuon.co/mcp.
3. **Use product tools.** Via Nuon MCP: re-check org/app/branch/install identity, workflow status, step logs, approvals, health, action/runbook runs. Prefer evidence from MCP over guessing.
4. **Fix or retry.** Apply the smallest fix (retry step, re-sync branch, correct inputs, wait for builds). Tell the human what you found in one or two sentences, then keep going.
5. **Human only if required.** Ask them only for a decision, a browser login, or an AWS console action you cannot do. Give exact instructions; when they confirm, you resume the playbook immediately.
6. **Do not end stuck.** A valid pause is “waiting on you to finish X”; an invalid stop is “here’s a doc, good luck.”
