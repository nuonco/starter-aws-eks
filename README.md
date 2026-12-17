# Starter AWS EKS

## What Nuon is

Nuon is a deployment platform for software companies that need to run their product inside their customers' cloud accounts, a model called BYOC (bring your own cloud).

You package your existing Terraform modules, Helm charts, Kubernetes manifests, and container images as an app template. Nuon installs that template into each customer's AWS, Azure, or GCP account and keeps every install updated from one control plane.

Start with the [docs](https://docs.nuon.co) or the [Introduction](https://docs.nuon.co/get-started/introduction). For the why behind BYOC:

**[What is Bring Your Own Cloud?](https://nuon.co/blog/what-is-bring-your-own-cloud/)**  
The deployment model in plain terms — SaaS feel, customer cloud.

**[EU Data Residency and Sovereignty: Where BYOC Fits](https://nuon.co/blog/eu-data-residency-sovereignty-byoc/)**  
How BYOC maps to residency, sovereignty, and control requirements.

## Get started

**This repo is set up to run agent-first.** If you choose that path, open it in your coding agent with [Nuon MCP](https://docs.nuon.co/guides/agents/setup) and follow [`AGENTS.md`](./AGENTS.md) — from sign up to first install.

Wire MCP with writes enabled ([MCP Install Guide](https://docs.nuon.co/guides/agents/setup)), for example in Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`):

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

## Run it or fork it

Run this repo as-is with your Nuon org and AWS account.

Or [fork it](https://github.com/nuonco/starter-aws-eks/fork) into your own GitHub account or org, connect that fork as the git source for your Nuon app (see [app branches](https://docs.nuon.co/concepts/app-branches) and [Configure app branches](https://docs.nuon.co/guides/app-branches)), and replace Whoami with your own components and policies — same install-management patterns, your product.

For a denser example of the same platform surface, see [kitchen-sink](https://github.com/nuonco/kitchen-sink).

## What this template is

This repo is a small **app template**: Whoami on Amazon EKS, with ACM, an ALB, and an EKS sandbox. The goal is a complete, readable config you can run end to end and simulate **install management** in Nuon.

**[Components](https://docs.nuon.co/concepts/components)** · [`components/`](./components/)  
A component represents a part of your App — use them to connect your existing container images, Helm charts, Kubernetes manifests, and Terraform code to your app template.

**[Actions](https://docs.nuon.co/concepts/actions)** · [`actions/`](./actions/)  
Actions are reusable workflows that run on your installs so you can automate operational tasks — migrations, maintenance scripts, diagnostics, and custom checks — without SSH or kubectl into the customer account.

**[Runbooks](https://docs.nuon.co/concepts/runbooks)** · [`runbooks/`](./runbooks/)  
A runbook turns a multi-step procedure, such as a version upgrade or a database migration, into one file you run the same way on every install — each step deploys or tears down a component, runs an action, or reprovisions the sandbox, in order, as a workflow.

**[Policies](https://docs.nuon.co/concepts/policies)** · [`policies.toml`](./policies.toml), [`policies/`](./policies/)  
Policies enforce compliance, security, and operational standards across deployments — they validate infrastructure during builds and deploys, blocking or warning on violations so you are not relying on review discipline per install.

**[Install configs](https://docs.nuon.co/guides/install-configs#install-configs)** · [`installs/`](./installs/)  
When you ship your app template to customers, you create one install per customer — install configs are how you define and sync those installs (labels, region, inputs, and more), including at scale from a schema.

**[App branches](https://docs.nuon.co/concepts/app-branches)** · [`branch.toml`](./branch.toml)  
An app branch connects one git branch to your app template so a push rolls changes across your fleet through ordered install groups, with a plan and approval gate for each group — the git event is the trigger, and the rollout is one reviewable workflow.
