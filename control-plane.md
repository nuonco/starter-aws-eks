# Starter AWS EKS

{{ $accountId := dig "account_id" "000000000000" .nuon.install_stack.outputs }}
{{ $region := .nuon.cloud_account.aws.region }}
{{ $vpcId := dig "vpc_id" "vpc-000000" .nuon.install_stack.outputs }}
{{ $subDomain := dig "sub_domain" "whoami" .nuon.inputs.inputs }}
{{ $publicDomain := dig "name" "" .nuon.install.sandbox.outputs.nuon_dns.public_domain }}

A simple Whoami HTTP service on Amazon EKS, with ACM, an ALB, and an EKS sandbox. A small app template you can run end to end.

{{ if $publicDomain }}Your whoami instance: [https://{{ $subDomain }}.{{ $publicDomain }}](https://{{ $subDomain }}.{{ $publicDomain }}){{ else }}Deploying...{{ end }}

<nuon-tabs>

<nuon-tab name="quickstart">

<div style="padding-top:1rem;"></div>

Once deployed, you can test your whoami instance with any HTTP client:

```bash
# GET the whoami endpoint
curl https://{{ $subDomain }}.{{ $publicDomain }}

# Or open it in a browser
# https://{{ $subDomain }}.{{ $publicDomain }}
```

Expected output looks like:

```bash
Hostname: whoami-78ffb6cbf9-w6tcc
IP: 127.0.0.1
IP: ::1
IP: 10.128.134.220
IP: fe80::a0b5:67ff:fe1f:795
RemoteAddr: 10.128.0.152:44048
GET / HTTP/1.1
Host: whoami.inxxxxxxxxxxxxxxxxxxxxxxx.nuon.run
User-Agent: curl/8.7.1
Accept: */*
X-Amzn-Trace-Id: Root=1-689f5793-4409b4cb4c923e0b0189cd69
X-Forwarded-For: xxx.xxx.xxx.xxx
X-Forwarded-Port: 443
X-Forwarded-Proto: https
```

</nuon-tab>

<nuon-tab name="about">

<div style="padding-top:1rem;"></div>

## What's in this app

This app runs on an EKS sandbox with the components below. The full source code for this app is [here](https://github.com/nuonco/starter-aws-eks).

<nuon-group gap="8">
  <nuon-component-card name="certificate"></nuon-component-card>
  <nuon-component-card name="whoami"></nuon-component-card>
  <nuon-component-card name="application_load_balancer"></nuon-component-card>
</nuon-group>

## Operate with MCP

This application can be fully operated with [Nuon MCP](https://docs.nuon.co/guides/agents/setup). From your coding agent you can check status, watch workflows, and run actions and runbooks against this install.

Useful links:

- [`AGENTS.md`](https://github.com/nuonco/starter-aws-eks/blob/main/AGENTS.md) — playbook for this repo
- [MCP setup](https://docs.nuon.co/guides/agents/setup) — wire Nuon MCP into your agent
- [Agents overview](https://docs.nuon.co/guides/agents/overview) — how agents work with Nuon

</nuon-tab>

<nuon-tab name="health">

<div style="padding-top:1rem;"></div>

## Deployment Status

{{ $certificateStatus := dig "status" "unknown" .nuon.components.certificate }}
{{ $whoamiStatus := dig "status" "unknown" .nuon.components.whoami }}
{{ $albStatus := dig "status" "unknown" .nuon.components.application_load_balancer }}

<table>
  <thead>
    <tr>
      <th>Component</th>
      <th>Status</th>
      <th>Type</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>certificate</strong></td>
      <td><nuon-status status="{{ $certificateStatus }}" variant="badge"></nuon-status></td>
      <td>terraform_module</td>
    </tr>
    <tr>
      <td><strong>whoami</strong></td>
      <td><nuon-status status="{{ $whoamiStatus }}" variant="badge"></nuon-status></td>
      <td>helm_chart</td>
    </tr>
    <tr>
      <td><strong>application_load_balancer</strong></td>
      <td><nuon-status status="{{ $albStatus }}" variant="badge"></nuon-status></td>
      <td>helm_chart</td>
    </tr>
  </tbody>
</table>



</nuon-tab>

<nuon-tab name="debug">

<div style="padding-top:1rem;"></div>

## Runbooks

<div style="display:flex; flex-wrap:wrap; gap:12px; margin-bottom:1.5rem;">
  <div style="display:flex; flex-direction:column; gap:4px; align-items:flex-start;">
    <nuon-run-runbook name="deploy_and_verify"></nuon-run-runbook>
  </div>
  <div style="display:flex; flex-direction:column; gap:4px; align-items:flex-start;">
    <nuon-run-runbook name="deploy_all"></nuon-run-runbook>
  </div>
  <div style="display:flex; flex-direction:column; gap:4px; align-items:flex-start;">
    <nuon-run-runbook name="verify_status"></nuon-run-runbook>
  </div>
  <div style="display:flex; flex-direction:column; gap:4px; align-items:flex-start;">
    <nuon-run-runbook name="operational_actions"></nuon-run-runbook>
  </div>
</div>

## Recent Actions

{{ $workflows := dict }}
{{ with .nuon.actions }}{{ $workflows = default dict .workflows }}{{ end }}
{{ if $workflows }}

<table>
  <thead>
    <tr>
      <th>Action</th>
      <th>Status</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
  {{ range $name, $workflow := $workflows }}
    {{ $status := dig "status" "unknown" $workflow }}
    <tr>
      <td><code>{{ $name }}</code></td>
      <td><nuon-status status="{{ $status }}" variant="badge"></nuon-status></td>
      <td>
        <nuon-panel heading="Action: {{ $name }}" trigger="View" size="3/4">
          <table>
            <thead><tr><th>Field</th><th>Value</th></tr></thead>
            <tbody>
              <tr><td>Name</td><td><code>{{ $name }}</code></td></tr>
              <tr><td>Status</td><td><nuon-status status="{{ $status }}" variant="badge"></nuon-status></td></tr>
              <tr><td>ID</td><td><code>{{ dig "id" "—" $workflow }}</code></td></tr>
            </tbody>
          </table>
        </nuon-panel>
      </td>
    </tr>
  {{ end }}
  </tbody>
</table>

{{ else }}

<nuon-banner theme="info">No actions have run yet.</nuon-banner>

{{ end }}

</nuon-tab>

<nuon-tab name="infrastructure">

<div style="padding-top:1rem;"></div>

<div style="display:flex;gap:1.5rem;align-items:flex-start;">
  <div style="flex:1;min-width:0;">

<div style="display:flex;align-items:baseline;gap:0.75rem;"><h3 style="margin:0;">AWS Stack</h3></div>

{{ $stackStatus := dig "status" "" .nuon.install_stack }}
{{ $stackOutputs := default dict .nuon.install_stack.outputs }}

<table>
  <thead>
    <tr><th>Field</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Status</td><td>{{ if $stackStatus }}<nuon-status status="{{ $stackStatus }}" variant="badge"></nuon-status>{{ else }}—{{ end }}</td></tr>
    <tr><td>Account</td><td><code>{{ $accountId }}</code></td></tr>
    <tr><td>Region</td><td><code>{{ $region }}</code></td></tr>
    <tr><td>VPC</td><td><code>{{ $vpcId }}</code></td></tr>
  </tbody>
</table>

  </div>
  <div style="flex:1;min-width:0;">

<div style="display:flex;align-items:baseline;gap:0.75rem;"><h3 style="margin:0;">Whoami App</h3></div>

{{ $whoamiStatus := dig "status" "unknown" .nuon.components.whoami }}

<table style="width:100%;">
  <thead>
    <tr><th style="width:30%;">Field</th><th style="width:70%;">Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Status</td><td><nuon-status status="{{ $whoamiStatus }}" variant="badge"></nuon-status></td></tr>
    <tr><td>URL</td><td>{{ if $publicDomain }}<code>https://{{ $subDomain }}.{{ $publicDomain }}</code>{{ else }}—{{ end }}</td></tr>
    <tr><td>Name</td><td><code>whoami</code></td></tr>
    <tr><td>Type</td><td>helm_chart</td></tr>
  </tbody>
</table>

  </div>
</div>

<div style="margin-top:1.5rem;">

<div style="display:flex;align-items:baseline;gap:0.75rem;"><h3 style="margin:0;">Install Information</h3></div>

<table>
  <thead>
    <tr><th>Field</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Install ID</td><td><code>{{ .nuon.install.id }}</code></td></tr>
    <tr><td>Install Name</td><td>{{ dig "name" "—" .nuon.install }}</td></tr>
  </tbody>
</table>

</div>

</nuon-tab>

</nuon-tabs>
