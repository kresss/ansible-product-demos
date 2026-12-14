# Ansible Portal — Deploy on OpenShift

Deploys the Red Hat Ansible automation portal on an existing OpenShift cluster with the automation portal operator, then wires it to the AAP that is running your demo. A second workflow tears it down again.

## Prerequisites

- An OpenShift cluster, and an **OpenShift Credential** with cluster-admin rights (installing an operator needs it)
- The automation portal operator available in the cluster's `redhat-operators` catalog
- A running AAP whose version supports the automation portal operator (the operator is documented for AAP 2.7)
- A `registry.redhat.io` service account for the portal plugin registry ([create one here](https://access.redhat.com/terms-based-registry/))
- An **AAP Credential** attached to the jobs (host plus either an OAuth token or username and password)

## Configure credentials

| Credential | Type | Where to get it |
|------------|------|-----------------|
| OpenShift Credential | OpenShift or Kubernetes API Bearer Token | Cluster API URL and a cluster-admin token (pre-configured on demo.redhat.com) |
| AAP Credential | Red Hat Ansible Automation Platform | Pre-configured on demo.redhat.com |
| Ansible Portal Registry | Ansible Portal Registry (custom) | Registry service account username and token; optional GitHub or GitLab OAuth client id and secret for SCM |

## Survey prompts

The jobs take extra variables at launch (no survey). Defaults work for most labs.

| Variable | Default | Purpose |
|----------|---------|---------|
| `portal_namespace` | `automation-portal` | Namespace for the operator and portal |
| `portal_operator_package` | auto-discovered | Operator package name when more than one match |
| `portal_operator_channel` | catalog default | Operator subscription channel |
| `portal_aap_org_name` | `Default` | AAP organization that owns the OAuth application |
| `portal_orgs` | AAP org name | AAP organizations the portal catalog syncs |
| `portal_admin_users` / `portal_super_users` | `user:default/admin` | Portal RBAC admins and super users |
| `portal_image_tag` | `1.10` | Portal (RHDH hub) image tag |
| `portal_devtools_registry` / `portal_devtools_repository` / `portal_devtools_tag` | `registry.redhat.io` / `ansible-automation-platform-27/ansible-dev-tools-rhel9` / `latest` | Ansible dev tools image |
| `portal_uninstall_operator` | `false` | Teardown only: also remove the operator subscription |

## Job templates

| Template | What it does | Playbook |
|----------|--------------|----------|
| **Infrastructure ǀ Ansible Portal ǀ Preflight** | Checks the cluster, the operator catalog entry, AAP reachability and registry credentials | [preflight.yml](../portal/preflight.yml) |
| **Infrastructure ǀ Ansible Portal ǀ Install** | Installs the operator, creates the AAP OAuth application and token, creates the Secrets and portal instance, then fixes the redirect URI once the Route exists | [install.yml](../portal/install.yml) |
| **Infrastructure ǀ Ansible Portal ǀ Validate** | Checks the Route, pod readiness and the OAuth redirect URI | [validate.yml](../portal/validate.yml) |
| **Infrastructure ǀ Ansible Portal ǀ Uninstall** | Removes the instance, OAuth application, token and namespace | [uninstall.yml](../portal/uninstall.yml) |

Workflows: **Infrastructure ǀ Ansible Portal - Deploy** (Preflight, Install, Validate) and **Infrastructure ǀ Ansible Portal - Teardown**.

## Why it matters

The portal gives non-experts a catalog of AAP job templates they can launch themselves. Standing it up next to a demo AAP shows the full self-service story without hand-built OAuth apps and Secrets.

## Presenter walkthrough

1. Launch **Ansible Portal - Deploy** and show the three stages.
2. Open the portal URL printed by Install and sign in through AAP.
3. Show AAP job templates appearing in the portal catalog.
4. Launch **Ansible Portal - Teardown** when finished.

## Talking points

- The portal uses AAP as its identity provider through an OAuth application.
- A write-scoped token lets the portal sync the template catalog.
- Install is idempotent. Re-running reuses the OAuth application and Secrets.

## Related demos

| Demo | Description |
|------|-------------|
| [Automation Orchestrator](./automation-orchestrator.md) | Another OpenShift-hosted component wired to AAP |
| [ROSA Cluster Lifecycle](./rosa-lifecycle.md) | Provision an OpenShift cluster on AWS to host the portal |
