# IT 360 Cloud Integration: Fall 2026 Labs (v2)

Lab guides, scripts, YAML and sample code for **IT 360 Cloud Integration** at Ensign College.
Weeks 1 to 6 are published: every lab of the course.

## Get the files

- **Download everything:** click the green **Code** button above, then **Download ZIP**, and unzip it.
- **Or with Git:** `git clone https://github.com/isijackson/IT360-Fall-Labs-v2.git`
- **Read online:** open a folder below and click a `.pdf` guide; GitHub shows it in the browser.

## What is here

| Week | Folder | Labs |
|---|---|---|
| 1 | [Week 1 labs](Week%201%20labs) | VM migration to Google Cloud (AWS and Azure variants), cross-cloud automation with Ansible, cross-cloud infrastructure as code |
| 2 | [Week 2 labs](Week%202%20labs) | CI/CD for a React app with GitHub and Azure, Lab 2B (grow the app and practise CI/CD), the class demo app |
| 3 | [Week 3 labs](Week%203%20labs) | Lab 1: Kubernetes on GKE with Helm and a NetworkPolicy. Lab 2: Docker and a Jenkins CI/CD pipeline |
| 4 | [Week 4 labs](Week%204%20labs/timpanogos-timesheet) | The Timpanogos nurse timesheet: build and containerize it (Lab 1), deploy it to GKE with a private backend (Lab 2), secure it with Identity-Aware Proxy (Lab 3) |
| 5 | [Week 5 labs](Week%205%20labs/service-accounts-bigquery) | Service accounts and BigQuery from Compute Engine: a VM queries BigQuery with no key file, and a VM without the role is refused (Lab 5.2) |
| 6 | [Week 6 labs](Week%206%20labs/snowbird-lb-autoscaling) | Snowbird Pass Sales: a load balancer with a CDN and a failure drill (Lab 6.2), then autoscaling, load testing and monitoring (Lab 6.3) |

### Week 3 at a glance

| Lab | Student guide | Files the guide uses |
|---|---|---|
| Lab 1 (Canvas 3.2), about 80 min | [Week 3 Lab 1 Student Guide (PDF)](Week%203%20labs/gke-helm-networkpolicy) | `Week 3 labs/gke-helm-networkpolicy/k8s/` (the guide downloads both YAML files for you) |
| Lab 2 (Canvas 3.3), about 90 min | [Week 3 Lab 2 Student Guide (PDF)](Week%203%20labs/jenkins-docker-pipeline) | `Week 3 labs/jenkins-docker-pipeline/jenkins/` and `menu-board/` |

For Lab 2, create **your own** public GitHub repository called `menu-board` and upload only
`index.html`, `Dockerfile` and `Jenkinsfile` from `menu-board/`. Jenkins needs them at the top
level of a repository, so do not fork this whole repository for that lab.

### Week 4 at a glance

All three guides are in [`Week 4 labs/timpanogos-timesheet`](Week%204%20labs/timpanogos-timesheet), with the app code, the Kubernetes manifests and the scripts.

| Day | Lab | Student guide | Where you run it |
|---|---|---|---|
| Day 1 (Tue) | Lab 1 (Canvas 4.3), about 2 h | Week 4 Lab 1 Student Guide - Build and Containerize the Timesheet App (PDF) | Your laptop: Terminal or PowerShell, Docker Desktop, Node.js |
| Day 2 (Thu) | Lab 2 (Canvas 4.4), about 75 min | Week 4 Lab 2 Student Guide - Deploy the Timesheet to GKE with a Private Backend (PDF) | Cloud Shell |
| Day 2 (Thu) | Lab 3 (Canvas 4.5), 1 to 2 h | Week 4 Lab 3 Student Guide - Secure the Timesheet with Identity-Aware Proxy (PDF) | Cloud Shell and the Google Cloud console |

Each guide starts by downloading the folder for you (no `git clone` needed). For Lab 1 your team pushes the
folder to **its own** `timesheet` repository; Lab 2 adds the edited `k8s/` files to it.

### Week 5 at a glance

Week 5 has one class session (Tuesday); Thursday is Thanksgiving. Start the lab in class and finish it as a team by the due date in Canvas.

| Lab | Student guide | Where you run it |
|---|---|---|
| Lab 5.2 (Canvas 5.2), about 60 min | [Week 5 Lab 5.2 Student Guide - Service Accounts and BigQuery from Compute Engine (PDF)](Week%205%20labs/service-accounts-bigquery) | Cloud Shell in the Vocareum Google Cloud lab, then SSH to the two VMs |

The guide gives every command to paste, including the report script, so you do not need to download anything.
`app/names.py` and `scripts/` in the same folder are there for reference and for teams that want to automate the lab afterwards.

### Week 6 at a glance

Week 6 is the last week with class meetings. Week 6 items are due **Saturday, December 5**; the Week 7 final report, recorded presentation and Scrum report are due **Saturday, December 12** (11:59 p.m.).

| Day | Lab | Student guide | Where you run it |
|---|---|---|---|
| Tue Dec 1 (classroom) | Lab 6.2 (Canvas 6.2), about 2 h | [Week 6 Lab 6.2 Student Guide - Load Balancer with DNS and CDN (PDF)](Week%206%20labs/snowbird-lb-autoscaling) | Cloud Shell, then SSH to lb-vm |
| Thu Dec 3 (Zoom) | Lab 6.3 (Canvas 6.3), about 2 h | [Week 6 Lab 6.3 Student Guide - Autoscaling, Load Testing and Monitoring (PDF)](Week%206%20labs/snowbird-lb-autoscaling) | Cloud Shell, then SSH to locust-vm |

Lab 6.2's first step downloads the folder into Cloud Shell for you. Keep the Lab 6.2 build running: Lab 6.3 scales the same servers. The Vocareum role cannot create firewall rules; if it refuses one, use a personal project or tell the instructor.

## Ground rules

- Every guide was run end to end by the instructor; "You should see" boxes show real output. Your
  names, IP addresses and times will differ.
- Never commit keys, tokens, passwords or account IDs to any repository, including your team's.
- Delete cloud resources at the end of each lab; each guide ends with the clean-up commands.
- Questions or a mistake in a guide: post in Canvas with the exact error text and a screenshot.

Instructor: Jackson Isiko, Ph.D., IT 360 Cloud Integration, Ensign College.
