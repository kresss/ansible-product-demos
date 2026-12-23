# ontapSTIG

Audits, and optionally remediates, a NetApp ONTAP 9 system against the DISA **NetApp ONTAP DSC 9.x STIG** (V2R4, 29 rules: 7 CAT I, 22 CAT II). It was written for Amazon FSx for NetApp ONTAP as deployed by the **Deploy a Storage Stack on AWS** workflow, and works through the ONTAP REST API.

> **Status:** developed against a mocked `netapp.ontap.na_ontap_rest_cli`. The REST CLI paths, field names and record shapes are not yet verified against a live FSx for ONTAP system. Run a **check** job first and review the `manual` and `error` results. On FSx, tested so far: 246922, 246936, 246938 and 246958 cannot be changed (audit-only); 246923, 246925, 246959 and 246964 worked. The rest are untested.

## Requirements

- Collection `netapp.ontap` (in the Product Demos 2.7 execution environment).
- Run from a host that can reach the ONTAP management endpoint (the `storage` execution node). Use `connection: local`.
- Per host: `ansible_host` (management IP). Credentials: `fsx_ontap_username` and `fsx_ontap_password`, injected by the **FSx ONTAP** credential. They are never printed.

## How it works

Each rule has its own `tasks/rule_<ID>.yml`, tagged `stigrule_<ID>` and gated by `ontapSTIG_stigrule_<ID>_Manage`. Most rules call the shared engine `_setting.yml`, which:

1. Reads the setting through `na_ontap_rest_cli` (always, including in check mode).
2. Compares it with the required value.
3. If it differs and remediation is enabled, and the play is not in check mode, patches it.
4. Records `{id, severity, title, status, detail}`.

Statuses: `compliant`, `remediated`, `non_compliant`, `manual` (needs a person or the data was not returned), `not_applicable`, `error` (the API call failed; the run continues).

`summary.yml` prints one line per rule plus totals and a compliance score (automatable rules only). It also publishes `ontapSTIG_results` and `ontapSTIG_compliance_score` with `set_stats`.

## Variables

| Variable | Default | Purpose |
|---|---|---|
| `ontapSTIG_remediate` | `true` | `false` makes every run audit-only. Check mode is always audit-only. |
| `ontapSTIG_validate_certs` | `false` | FSx uses a self-signed certificate. |
| `ontapSTIG_timeout_minutes` | `10` | Idle timeout value for V-246959. |
| `ontapSTIG_dod_banner` | standard DoD notice | Login banner text for V-246932. |
| `ontapSTIG_approved_ca_pattern` | `DoD\|DOD\|U.S. Government` | Issuer pattern for V-246945. |
| `ontapSTIG_ntp_servers` | `[]` | Servers to add for V-246936. Empty means audit only. |
| `ontapSTIG_log_destination` | `""` | Remote syslog host for V-246925 and V-246964. Empty means audit only. |
| `ontapSTIG_log_port` / `ontapSTIG_log_protocol` | `6514` / `tcp-encrypted` | Log forwarding settings. |
| `ontapSTIG_enable_fips` | `false` | Allow V-246958 to enable FIPS mode. Off by default because it needs a reboot and can break clients. |
| `ontapSTIG_fsx` | `true` | Target is Amazon FSx for ONTAP. Rules in `ontapSTIG_fsx_unsupported_rules` are audited but never changed. Set `false` for other ONTAP systems. |
| `ontapSTIG_fsx_unsupported_rules` | `[246922, 246958, 246936, 246938, 246932]` | Rule numbers FSx cannot change. Add to the list as testing finds more. |
| `ontapSTIG_admin_roles` | `[admin, fsxadmin]` | Roles the account rules (246926, 246940, 246947, 246948) treat as administrators. |
| `ontapSTIG_probe` | `false` | Diagnostic. Prints the verbs ONTAP's REST CLI accepts for each rule's command and the first record read. Read-only. |
| `ontapSTIG_xccdf_dest` | `""` | Path to write an XCCDF 1.2 TestResult (rule IDs from the V2R4 benchmark in `files/`). |
| `ontapSTIG_stigrule_<ID>_Manage` | `true` | Per-rule toggle. |

## Rules

| Level | Rules |
|---|---|
| Audit and remediate | 246923, 246931, 246935 (when auditing is configured), 246951-246955, 246959 |
| Remediate only with site input | 246925, 246964 (`ontapSTIG_log_destination`) |
| Audit-only on FSx (default `ontapSTIG_fsx_unsupported_rules`) | 246922 (session limit), 246932 (login banner), 246936 (NTP), 246938 (time zone), 246958 (FIPS). On other ONTAP systems, set `ontapSTIG_fsx: false`: 246936 then needs `ontapSTIG_ntp_servers` and 246958 needs `ontapSTIG_enable_fips`. |
| Audit only (reported, never changed) | 246926, 246927, 246930, 246933, 246939, 246940, 246944, 246945, 246946, 246947, 246948, 246949, 246950 |

CAT I rules: 246927, 246930, 246940, 246946, 246958, 246959, 246964.

## FSx findings (verified against a live system)

- Read as expected: session limit, system timeout (a single object, not a record list), role config (roles are `fsxadmin` and `fsxadmin-readonly`), NTP (only the AWS time service, 169.254.169.123), time zone (`Etc/UTC` counts as UTC), certificates, LIFs, FIPS.
- No data from the REST CLI: `system/configuration/backup` (246944) and `security/snmpusers` (246949) report as manual.
- Login banner (246932): FSx accepts the modify call but stores nothing, so the rule is audit-only.
- Expected findings that FSx will not let you fix: the Amazon FSx client CAs (246945), a single AWS NTP source (246936) and FIPS off (246958). Document them as accepted risk.

## Tags

`stigrule_<ID>` selects a single rule, for example `--tags stigrule_246932`. The summary always runs.

## Cautions

- On systems that allow it, test the banner (V-246932) and failed-logon limit (V-246931) last. Both affect how people sign in.
- Setting the password rules on a system with an existing weak password does not change that password.
- XCCDF output is rendered by the role (not the `stig_xml` callback) from `templates/xccdf-results.xml.j2`. `vars/main.yml` maps each V-ID to its benchmark rule ID, taken from the V2R4 zip in `files/`. The file is written on the execution node, so use it with a path you collect, or keep it for local runs.
