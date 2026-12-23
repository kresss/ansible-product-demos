# NetApp ONTAP DISA STIG

## Description

Audits Amazon FSx for NetApp ONTAP against the DISA NetApp ONTAP DSC 9.x STIG (V2R4, 29 rules: 7 CAT I, 22 CAT II) and remediates the settings that can be changed safely. The job runs as a **check** job by default, so a first run changes nothing and produces a per-rule report. The `demo.compliance.ontapSTIG` role does the work through the ONTAP REST API.

## Workflow

```mermaid
flowchart LR
  A[Deploy a Storage Stack on AWS] --> B[FSx ONTAP in storage inventory]
  B --> C[STORAGE ǀ NetApp ONTAP DISA STIG]
  C --> D[Audit 29 rules over REST]
  D --> E{Check job?}
  E -- yes --> F[Report only]
  E -- no --> G[Remediate settings it can change]
  G --> F
  F --> H[Per-rule results and compliance score]
```

## Video

Not recorded yet.

## Prerequisites

- The cloud setup is loaded (it defines the **FSx ONTAP** credential type and the *Ansible Product Demos Storage Inventory*).
- **Deploy a Storage Stack on AWS** has completed, so the inventory contains a host in the `fsx_ontap` group.
- The job template is pinned to the `storage` instance group (created empty by the cloud setup, populated by the Deploy workflow), so it runs on the storage execution node.
- The job runs in the Product Demos 2.7 execution environment, which contains `netapp.ontap`.

## Configure credentials

The **FSx ONTAP** credential supplies the ONTAP administrator user and password as `fsx_ontap_username` and `fsx_ontap_password`. Replace the `REPLACEME` placeholder values before launching. The role never prints them.

## Survey prompts

| Prompt | Variable | Type | Required |
|---|---|---|---|
| Which ONTAP systems do you want to check? | `_hosts` | text | Yes |

Default: `fsx_ontap`.

Site values are passed as extra variables at launch (the template prompts for them): `ontapSTIG_ntp_servers`, `ontapSTIG_log_destination`, `ontapSTIG_enable_fips`, `ontapSTIG_remediate`. See the [role README](../../collections/ansible_collections/demo/compliance/roles/ontapSTIG/README.md) for the full list.

## Job templates

| Template | Playbook | Description |
|---|---|---|
| STORAGE ǀ NetApp ONTAP DISA STIG | [`storage/compliance.yml`](../compliance.yml) | Audits, and optionally remediates, ONTAP against the STIG |

## Why it matters

Storage holds the data that compliance regimes care about, and it is often the one system left out of automated hardening. The same pattern used for RHEL, Windows and IOS-XE now covers the array: one job, a per-rule result, and a score you can track over time.

## Presenter walkthrough

1. Show the deployed FSx file system and its entry in the storage inventory.
2. Launch **STORAGE ǀ NetApp ONTAP DISA STIG** as a **Check** job. Walk through the rule list: compliant, non-compliant, and `manual` rules that need a person.
3. Point out that audit-only rules (accounts, PKI, LIF policies) are reported but never changed.
4. Relaunch as a **Run** job. Show the rules marked `remediated`, such as password complexity and session timeouts.
5. Relaunch once more as **Check** to show the score improving.
6. Mention that FIPS mode, log forwarding and NTP are off by default because they need site input or can disrupt clients.

## Talking points

- Rules map one-to-one to tasks and tags (`stigrule_<ID>`), so a single rule can be run alone.
- Every change honors check mode.
- Results are published with `set_stats` and can feed a report or a workflow.
- XCCDF output is available by setting `ontapSTIG_xccdf_dest`; rule IDs come from the DISA V2R4 benchmark.
- Verification status: the role has been exercised against a mocked API. Treat the first run on a real FSx system as a check-only validation.

## Related demos

| Demo | Description |
|---|---|
| [DISA STIG (network)](../../network/docs/network-disa-stig.md) | STIG role for IOS-XE |
| [DISA STIG (Linux)](../../linux/docs/linux-disa-stig.md) | STIG hardening for RHEL |
