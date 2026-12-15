# PQC — Crypto Posture Snapshot

Scans the RHEL hosts from **Deploy Cloud Stack in AWS** with the `pqc.ansible` collection, writes a Cryptography Bill of Materials (CBOM) for each host plus HTML reports, and publishes everything on the stack's `reports` host.

## Prerequisites

- Run **Deploy Cloud Stack in AWS** first, so `aws-rhel9`, `aws-rhel10` and `reports` exist and the AWS Inventory has synced
- A **PQC EE** execution environment built from the pqc.ansible repository. The setup uses `quay.io/rh-ee-skress/pqc-ansible-ee:latest`
- `pqc.ansible` 1.0.0 in the EE (pinned in `collections/requirements.yml`)
- Port 80 open on the `reports` host (it is in `aws-test-sg` by default)

## Configure credentials

| Credential | Type | Notes |
|------------|------|-------|
| APD Machine Credential | Machine | SSH as `ec2-user` with sudo, used for the scanned hosts and the `reports` host |

## Survey prompts

| Prompt | Variable | Default |
|--------|----------|---------|
| Report server | `pqc_posture_report_host` | `reports` |
| Report port | `pqc_posture_web_port` | `80` |

The job limit defaults to `aws-rhel9:aws-rhel10:localhost` and is prompted on launch. Keep `localhost` in the limit, because the report plays run there and are skipped otherwise. Keep the report host out of the limit so it is not scanned. Optional extra variables: `pqc_profiles` (comma-separated profile ids) and `pqc_as_of` (ISO date).

## Job templates

| Template | What it does | Playbook |
|----------|--------------|----------|
| **Infrastructure ǀ PQC Posture Snapshot** | Runs `crypto_posture_snapshot`, writes CBOMs, scores each host against the framework profiles, renders per-host and fleet HTML, and copies it all to the report host | [posture_snapshot.yml](../pqc/posture_snapshot.yml) |

Published at `http://<reports host>/pqc/`:

| File | Content |
|------|---------|
| `index.html`, `posture-report.html` | Fleet snapshot summary |
| `<host>.html` | Per-host cryptographic posture |
| `<host>.cbom.json` | CycloneDX 1.6 CBOM |
| `profile-report.html`, `profile-report.json` | Verdicts per framework profile |

## Why it matters

Post-quantum migration starts with knowing what cryptography you run. The snapshot gives an inventory (the CBOM) and a readiness view per host without changing any system.

## Presenter walkthrough

1. Show the Cloud Stack hosts, then launch **Infrastructure ǀ PQC Posture Snapshot**.
2. Open the URL printed at the end of the job.
3. Walk through the fleet summary, then one host page, then the profile report.
4. Download a CBOM and show it is standard CycloneDX JSON.

## Talking points

- The scan is read-only and uses only native OS tools.
- The CBOM is an open format that other tools can consume.
- The same profile report scores the fleet against NIST, CNSA 2.0, BSI, EU and PCI frameworks.

## Related demos

| Demo | Description |
|------|-------------|
| [Deploy Cloud Stack in AWS](../../cloud/docs/deploy-cloud-stack.md) | Creates the hosts this demo scans |
