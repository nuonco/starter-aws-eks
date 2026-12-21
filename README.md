# Starter AWS EKS

## What Nuon is

Nuon is a deployment platform for software companies that need to run their product inside their customers' cloud accounts, a model called BYOC (bring your own cloud).

You package your existing Terraform modules, Helm charts, Kubernetes manifests, and container images as an app template. Nuon installs that template into each customer's AWS, Azure, or GCP account and keeps every install updated from one control plane.

## Get started

**This repo is set up to run agent-first.** If you choose that path, open it in your coding agent with [Nuon MCP](https://docs.nuon.co/guides/agents/setup) and follow [`AGENTS.md`](./AGENTS.md) — from sign up to first install.

You can also start a [free trial](https://app.nuon.co/) — the signup flow walks you through installing the CLI, creating your org, and deploying this app end to end.

For other useful resources on getting started, check out our [docs](https://docs.nuon.co) and the [Quickstart](https://docs.nuon.co/get-started/quickstart).

## Fork It

[Fork it](https://github.com/nuonco/starter-aws-eks/fork) into your own GitHub account or org, open the fork in your coding agent with [Nuon MCP](https://docs.nuon.co/guides/agents/setup), and follow [`AGENTS.md`](./AGENTS.md) to set it up.

For more examples, see our [kitchen-sink](https://github.com/nuonco/kitchen-sink).

## What this template is

This repo is a small **app template**: Whoami on Amazon EKS, with ACM, an ALB, and an EKS sandbox. The goal is a complete, readable config you can run end to end and simulate **install management** in Nuon.

<details>
<summary>What's in this config</summary>

**[Sandbox](https://docs.nuon.co/concepts/sandboxes)** · [`sandbox.toml`](./sandbox.toml), [`sandbox.tfvars`](./sandbox.tfvars)  
A sandbox is the shared infrastructure each install lands in — networking, permissions, and compute primitives such as a Kubernetes cluster.

**[Inputs](https://docs.nuon.co/concepts/app-inputs)** · [`inputs.toml`](./inputs.toml)  
Inputs are values collected per install to configure the sandbox and components — domains, resource IDs, and other parameters that differ from customer to customer.

**[Components](https://docs.nuon.co/concepts/components)** · [`components/`](./components/)  
A component represents a part of your App — use them to connect your existing container images, Helm charts, Kubernetes manifests, and Terraform code to your app template.

**[Actions](https://docs.nuon.co/concepts/actions)** · [`actions/`](./actions/)  
Actions are reusable workflows that run on your installs so you can automate operational tasks — migrations, maintenance scripts, diagnostics, and custom checks.

**[Runbooks](https://docs.nuon.co/concepts/runbooks)** · [`runbooks/`](./runbooks/)  
A runbook turns a multi-step procedure, such as a version upgrade or a database migration, into one file you run the same way on every install.

**[Policies](https://docs.nuon.co/concepts/policies)** · [`policies.toml`](./policies.toml), [`policies/`](./policies/)  
Policies enforce compliance, security, and operational standards across deployments — they validate infrastructure during builds and deploys, blocking or warning on violations.

**[Install configs](https://docs.nuon.co/guides/install-configs#install-configs)** · [`installs/`](./installs/)  
When you ship your app template to customers, you create one install per customer — install configs are how you define and sync those installs (labels, region, inputs, and more).

**[App branches](https://docs.nuon.co/concepts/app-branches)** · [`branch.toml`](./branch.toml)  
An app branch connects one git branch to your app template so a push rolls changes across your fleet through ordered install groups, with a plan and approval gate for each group.

</details>
