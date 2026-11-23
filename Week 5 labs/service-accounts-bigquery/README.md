# Week 5 Lab: Service Accounts and BigQuery from Compute Engine (Use Case 5.2, Utah Baby Names Co.)

Canvas assignment **5.2 Team Lab Guide: Using Service Accounts to Access BigQuery from
Compute Engine**, 40 points, team submission.

Utah Baby Names Co. runs a nightly report on a Compute Engine VM that queries the public
USA names dataset in BigQuery. Today the VM authenticates with a service-account JSON
key file that a former contractor emailed around; the key is on at least four laptops. The
owner wants the report to keep working with **no key file anywhere**: the VM itself is the
identity. You will prove the query succeeds with no credentials on disk, and that the same
script fails from a VM whose identity was never granted BigQuery.

> **Where to run it.** Students: use the **Vocareum Google Cloud lab** from Canvas. It is
> free, it has the Compute Engine, BigQuery and IAM APIs available, and nothing in this lab
> needs firewall rules. Cloud Shell inside the Vocareum project is the easiest terminal.
> Instructors or anyone with a personal GCP project can run the exact same steps there; the
> scripts in `scripts/` take the project ID as their first argument (the keyless-CI pair also
> need `<owner/repo>`; the rollback takes `-n` / `-y`).

**Start here: the Student Guide.** `Week 5 Lab 5.2 Student Guide - Service Accounts and BigQuery from Compute Engine.pdf`
(and `.docx`) in this folder walks through the lab part by part: what each step does, an orange
**Run in** line saying where to paste each block (Cloud Shell, report-vm or control-vm), the real
output of the instructor's run on **November 23, 2026** in "You should see" boxes, console
screenshots, the six Canvas screenshots to take, and a troubleshooting table. This README is the
short reference version of the same steps.

> **Week 5 has one class session (Tuesday).** Thursday is Thanksgiving. Start the lab in class
> and finish it as a team by the due date in Canvas.

## Learning objectives

1. Create a service account and grant it exactly one role (BigQuery User).
2. Attach that identity to a VM at creation time.
3. Query BigQuery from the VM with the Python client and no credentials file.
4. Show where the credential actually comes from (the metadata server).
5. Run the negative test: the same script fails from a VM whose identity has no BigQuery role.
6. Delete everything, and explain what to do about the leaked JSON key.

## Architecture

```
                 +-----------------------------+        BigQuery
                 |  report-vm (e2-small)       |  ---->  bigquery-public-data.usa_names
                 |  identity: names-report@... |  token   (SELECT ... WHERE state='UT')
                 |  role: BigQuery User        |  from
                 |  no key file, no env var    |  metadata server
                 +-----------------------------+
                 +-----------------------------+
                 |  control-vm (e2-micro)      |  ----X  403 does not have
                 |  identity: names-report-    |         bigquery.jobs.create
                 |  control@... (no roles)     |
                 +-----------------------------+
```

## Naming used in this guide

| Item | Value |
|---|---|
| Zone | `us-central1-a` |
| Service account (report) | `names-report@<PROJECT_ID>.iam.gserviceaccount.com`, role BigQuery User only |
| Service account (control) | `names-report-control@<PROJECT_ID>.iam.gserviceaccount.com`, no roles |
| VMs | `report-vm` (e2-small, Debian 12), `control-vm` (e2-micro, Debian 12) |
| Query script | `app/names.py` (takes a state code: `TX`, `UT`) |

The control VM gets its own identity with zero roles on purpose. If you give it the project's
default Compute Engine service account, the negative test depends on what that account
happens to hold, and in older personal projects it holds Editor, which includes BigQuery.

## Before you start

- Open Cloud Shell in the lab project and run `gcloud config set project <PROJECT_ID>`.
- Confirm billing is enabled (Vocareum projects are).
- Two terminals help: one for the report VM, one for the control VM.

## Part 1. APIs and the identity (IAM engineer, 10 min)

```bash
export PROJECT_ID=$(gcloud config get-value project)
gcloud services enable compute.googleapis.com bigquery.googleapis.com iam.googleapis.com
gcloud iam service-accounts create names-report --display-name="Nightly names report"
gcloud iam service-accounts create names-report-control --display-name="Control VM identity (no roles)"
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:names-report@$PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/bigquery.user"
gcloud iam service-accounts list
```

If the binding command says the service account does not exist, wait ten seconds and
repeat it; IAM takes a moment to see a new account.

**Validation 1.** `gcloud projects get-iam-policy $PROJECT_ID --flatten="bindings[].members" --filter="bindings.members:names-report@" --format="value(bindings.role)"`
prints exactly `roles/bigquery.user`. Screenshot 1: the service account list. Screenshot 2:
Console → IAM showing names-report with only BigQuery User.

**Checkpoint question.** Why BigQuery User and not Editor? An Editor identity on a VM can
delete the project's other resources; BigQuery User can run queries and nothing else.

## Part 2. Two VMs (compute engineer, 10 min)

```bash
gcloud compute instances create report-vm --zone=us-central1-a --machine-type=e2-small \
  --image-family=debian-12 --image-project=debian-cloud \
  --service-account=names-report@$PROJECT_ID.iam.gserviceaccount.com \
  --scopes=https://www.googleapis.com/auth/cloud-platform
gcloud compute instances create control-vm --zone=us-central1-a --machine-type=e2-micro \
  --image-family=debian-12 --image-project=debian-cloud \
  --service-account=names-report-control@$PROJECT_ID.iam.gserviceaccount.com \
  --scopes=https://www.googleapis.com/auth/cloud-platform
```

**Validation 2.** `gcloud compute instances list --format="table(name,serviceAccounts[0].email,status)"`
shows both RUNNING with the two different identities. Screenshot 3.

## Part 3. Query from the report VM (data engineer, 20 min)

```bash
gcloud compute ssh report-vm --zone=us-central1-a
```

(If port 22 is closed to the internet in your project, add `--tunnel-through-iap`.)

On the VM: the Debian 12 image ships without pip, and once pip is installed Debian 12 blocks
system-wide installs (PEP 668, "externally-managed-environment"), so use a virtual environment:

```bash
sudo apt-get update && sudo apt-get install -y python3-venv
python3 -m venv ~/bq && source ~/bq/bin/activate
pip install google-cloud-bigquery
```

Create `names.py` (it is also in `app/names.py` of this folder):

```python
import sys
from google.cloud import bigquery
state = sys.argv[1] if len(sys.argv) > 1 else 'TX'
client = bigquery.Client()
query = f"""
SELECT name, SUM(number) AS total
FROM `bigquery-public-data.usa_names.usa_1910_current`
WHERE state = '{state}'
GROUP BY name ORDER BY total DESC LIMIT 5
"""
print(f"Top names in {state}:")
for row in client.query(query):
    print(f"  {row.name}: {row.total}")
```

```bash
python names.py TX
python names.py UT
```

**Validation 3.** Texas leads with James and John; Utah prints a different list. Screenshot 4.

Now prove there is no key, and show where the credential came from:

```bash
ls -la ~ | grep -i json; echo "exit code $? (1 means no key file)"
env | grep -i GOOGLE_APPLICATION_CREDENTIALS; echo "exit code $? (1 means no credentials variable)"
curl -s -H 'Metadata-Flavor: Google' \
  'http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email'
```

**Validation 4.** Both exit codes are 1 and the last line prints `names-report@...`.
Screenshot 5. The token comes from the metadata server, is short-lived, and never touches
disk. `exit`.

## Part 4. Negative test on the control VM (audit lead, 10 min)

```bash
gcloud compute ssh control-vm --zone=us-central1-a
sudo apt-get update && sudo apt-get install -y python3-venv
python3 -m venv ~/bq && source ~/bq/bin/activate && pip install google-cloud-bigquery
cat > names.py <<'EOF2'
from google.cloud import bigquery
for row in bigquery.Client().query("SELECT 1"): print(row)
EOF2
python names.py
```

**Validation 5.** The script ends with
`403 ... does not have bigquery.jobs.create permission`. Screenshot 6. One sentence for the
owner: this VM has an identity too, but nobody granted it BigQuery, so the same script fails.

## Part 5. Cleanup (audit lead, 5 min)

```bash
gcloud compute instances delete report-vm control-vm --zone=us-central1-a --quiet
gcloud projects remove-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:names-report@$PROJECT_ID.iam.gserviceaccount.com" --role="roles/bigquery.user"
gcloud iam service-accounts delete names-report@$PROJECT_ID.iam.gserviceaccount.com --quiet
gcloud iam service-accounts delete names-report-control@$PROJECT_ID.iam.gserviceaccount.com --quiet
```

Or run `bash scripts/rollback-lab5.sh <PROJECT_ID>`, which finds and deletes all of it after
one confirmation (`-n` lists only, `-y` skips the prompt).

For the old JSON key on four laptops: Console → IAM → Service accounts → the old account →
Keys → delete every user-managed key, then confirm the org policy
`iam.disableServiceAccountKeyCreation` is enforced so none can be created again.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `add-iam-policy-binding` says the service account does not exist | IAM has not seen the new account yet | Wait 10 s and repeat |
| 403 on the report VM | Role granted after the VM fetched its first token | Wait a minute or restart the VM |
| `pip: command not found` | pip is not on the image; the venv (which brings its own pip) is not created or not activated | `source ~/bq/bin/activate` |
| Query hangs | BigQuery API not enabled | `gcloud services enable bigquery.googleapis.com` |
| Control VM query succeeds | Its identity has a role with BigQuery | Use the role-less `names-report-control` account |
| `ssh: connect ... timed out` | Port 22 closed to the internet | `gcloud compute ssh ... --tunnel-through-iap` |

## Deliverables (Canvas 5.2)

Screenshots 1 to 6, the Canvas summary paragraph, and the Team Collaboration and
Documentation section (members, roles, contributions).

## Scripts in this folder

| Script | Where to run | What it does |
|---|---|---|
| `scripts/deploy-lab5.sh <PROJECT_ID>` | Cloud Shell or a laptop with gcloud | Parts 1 to 4 end to end, printing every validation |
| `scripts/rollback-lab5.sh <PROJECT_ID> [-n] [-y]` | Same | Part 5: deletes the VMs, the binding and both service accounts |
| `app/names.py` | On report-vm | The query script |

## Stretch

Replace BigQuery User with BigQuery Job User and rerun. It still works for a public dataset,
because reading public tables needs no dataset-level role; record that as the minimum.

## What changed in the industry, April to October 2026

- **Keys are off by default.** Google organisations created on or after May 3, 2024 enforce
  `iam.disableServiceAccountKeyCreation`; key creation fails with FAILED_PRECONDITION and the
  documented replacement is Workload Identity Federation. The 2024 JSON key in the use case
  could not be minted in a new organisation today.
- **Identity for agents.** AgentCore, Foundry and the Gemini Enterprise Agent Platform all give
  an agent its own identity and short-lived credentials; the pattern is this lab's: attach
  the identity to the workload, grant one role, never hand out a file.
- **Keyless CI across all three clouds** uses the same OIDC exchange: GitHub Actions presents an
  OIDC token, and AWS (`configure-aws-credentials` with a role), Azure (federated credential
  on a managed identity) or Google (Workload Identity Federation) returns a short-lived token.
- **FinOps:** 49 percent of FinOps teams call AI for FinOps a high priority; BigQuery cost per
  query is the kind of number the names report should log.

### Across the providers: workload identity without keys (October 2026)

| Provider | What it offers for this week |
|---|---|
| AWS | IAM roles on EC2, Lambda and EKS pods (IRSA, Pod Identity); GitHub Actions assumes a role over OIDC; IAM Roles Anywhere |
| Azure | Managed identities on VMs and App Service; federated credentials for GitHub Actions; Entra Workload ID on AKS |
| Google Cloud | Service account on the VM (this lab), Workload Identity on GKE, Workload Identity Federation for CI (keyless-ci, tested); keys off by default for orgs created since May 3, 2024 |
| DigitalOcean | Scoped personal access tokens with expiry; no identity federation yet, so a droplet still holds a token |
| Oracle Cloud | Instance and resource principals, OKE workload identity, Workload Identity Federation accepting OIDC tokens from GitHub |

Market context (Synergy Research, Q2 2026): 143.4 billion dollars in the quarter, up 43 percent; AWS 28, Azure 20, Google 15 percent.

Sources for this section:
- https://docs.cloud.google.com/organization-policy/restrict-service-accounts (keys disabled for orgs created on or after May 3, 2024)
- https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys
- https://tenki.cloud/blog/oidc-keyless-auth-aws-gcp-azure-github-actions
- https://www.linuxfoundation.org/press/state-of-finops-survey-ai-value-and-skills-top-priorities-as-finops-matures-across-technology-value-98-manage-ai-90-saas-64-licensing-48-data-center-1

### AI and automation extension (optional, 30 min, tested)

1. **Keyless CI:** `scripts/deploy-lab5-keyless-ci.sh <PROJECT_ID> <owner/repo>` creates a
   Workload Identity Federation pool and provider for GitHub, lets the repository impersonate
   `names-report`, pushes `keyless-ci/` and runs the workflow. The Actions log prints the
   Texas and Utah lists with no key in the runner either. `rollback-lab5-keyless-ci.sh`
   removes the pool (and the repo with `--repo`).
2. **Cross-cloud table:** fill one row per provider: who issues the token, what the trust
   condition is (`assertion.repository` on Google, the subject claim on Azure, the role trust
   policy on AWS), and how long the credential lives.
3. **Agent identity:** ask an AI assistant to write the IAM binding that would let an agent
   running on Cloud Run query BigQuery read-only. Check it grants a role to a service
   account, not a key to a person.

## Instructor run (2026-11-23, us-central1-a)

| Validation | Result |
|---|---|
| 1. Role | `names-report` holds exactly `roles/bigquery.user` |
| 2. VMs | report-vm (names-report) and control-vm (names-report-control) RUNNING |
| 3. Query | TX: James 282255, John, Michael, David, Robert. UT: Michael 29424, David, Robert, James, John |
| 4. No key | both exit codes 1; the metadata server returns `names-report@<project>.iam.gserviceaccount.com`; its token expires in about 30 minutes |
| 5. Control | `403 ... does not have bigquery.jobs.create permission` |
| Timing | `deploy-lab5.sh` end to end in 7 minutes (the client install on each VM is the slow step) |

## Earlier instructor run (2026-10-24)

| Validation | Result |
|---|---|
| 1. Role | `names-report` holds exactly `roles/bigquery.user` |
| 2. VMs | report-vm (names-report) and control-vm (names-report-control) RUNNING |
| 3. Query | TX: James, John, Michael, David, Robert. UT: Michael, David, Robert, James, John |
| 4. No key | both exit codes 1; metadata server returns `names-report@<project>.iam.gserviceaccount.com` |
| 5. Control | `403 ... does not have bigquery.jobs.create permission` |
| Rollback | both VMs, the binding and both service accounts deleted |
| Keyless CI (extension) | pool + provider created, private repo `it360-keyless-ci`, workflow run 40166384868 green: TX and UT lists with no key in the runner. The first run, started seconds after the bindings, failed with `iam.serviceAccounts.getAccessToken` denied; the script now waits 90 s and retries |

Port 22 is IAP-only in that project, so the script fell back to `--tunnel-through-iap` on its own.
