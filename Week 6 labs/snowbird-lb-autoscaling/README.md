# Week 6 Labs: Load Balancer, DNS and CDN, then Autoscaling and Load Testing (Use Cases 6.2 and 6.3, Snowbird Pass Sales)

Two Canvas assignments, one client, Lab 2 builds on Lab 1's servers:

| Canvas | Lab | Points |
|---|---|---|
| 6.2 | Team Lab 1: Deploy Load Balancer with DNS and CDN Integration | 40 |
| 6.3 | Team Lab 2: Scalable Web Infrastructure: Autoscaling, Traffic Simulation, and Monitoring | 40 |

Snowbird Pass Sales runs the online store for season passes. In 2025 the single web server
fell over 11 minutes after the 8 a.m. launch. The marketing director has two requirements:
the store must stay up when one server dies, and it must stay fast for buyers in Texas and
California, not just Utah.

> **Where to run it.** Students: the **Vocareum Google Cloud lab** (free) for all the VMs,
> plus, for option A of Part 3 of Lab 6.2, a free Cloudflare account and a domain (any domain
> the team owns; a 10-dollar `.xyz` works); option B, Google Cloud CDN, needs neither. The Vocareum GCP role cannot create firewall rules, so if
> the firewall rules (`allow-web-80`, `allow-stats`, `allow-health-checks` for option B; `allow-locust-ui`
> in Lab 6.3) are refused, use a personal project or ask the instructor to pre-create them. Anyone with a personal project can run the scripts in `scripts/`.

Roles kept for both labs: backend engineer (the web VMs), load balancer engineer (HAProxy),
DNS and CDN engineer (Cloudflare), observability lead (autoscaling, Locust, dashboard).

**Start here: the Student Guides.** `Week 6 Lab 6.2 Student Guide - Load Balancer with DNS and CDN.pdf` (Tuesday)
and `Week 6 Lab 6.3 Student Guide - Autoscaling, Load Testing and Monitoring.pdf` (Thursday), with Word versions,
walk through each lab part by part: an orange **Run in** line on every block (Cloud Shell, lb-vm or locust-vm),
the real output of the instructor's run on **November 30, 2026** in "You should see" boxes, console screenshots,
the Canvas screenshots to take, and a troubleshooting table. This README is the short reference version.

> **Week 6 is the last week with class meetings:** Tuesday December 1 in the classroom (Lab 6.2), Thursday
> December 3 on Zoom (Lab 6.3). Week 6 items are due **Saturday, December 5**; the final project report,
> the recorded final presentation and the Week 7 Scrum report are due **Saturday, December 12** (11:59 p.m.).

## What is in this folder

```
config/web-startup.sh        every web VM installs NGINX and a page that names itself
config/lb-startup.sh         HAProxy with health checks, a stats page, and a cron refresh of the backend list
config/refresh-backends.sh   regenerates the HAProxy pool from the instance group every minute
config/locustfile.py         home page, a static file, and the CPU-bound /buy checkout (5:1:4)
config/dashboard.json        Cloud Monitoring dashboard: CPU, instance count, balancer bytes
scripts/deploy-lab6-1.sh     Lab 6.2 Parts 1, 2 and 4 (Cloudflare, option A of Part 3, is a console step)
scripts/deploy-lab6-cdn.sh   Lab 6.2 Part 3 option B: Application Load Balancer + Cloud CDN, no domain needed
scripts/deploy-lab6-2.sh     Lab 6.3 Parts 1 to 4 with two headless Locust runs
scripts/rollback-lab6.sh     deletes everything from both labs
```

One structural change from the Canvas guide: the two web VMs are created as a **managed
instance group** from an instance template, because Lab 6.3 autoscales a group that the
Canvas Lab 6.1 never creates. Zone `us-central1-a` throughout (the Student Guides and their figures use `us-west1-b`
because the instructor project's other labs had used up the regional external-IP quota; any zone works if every command uses it).

---

## Lab 6.2: survive the 8 a.m. launch (2.5 to 3 hours)

**Constraint.** The director will type the domain into a browser, refresh five times, and
expect to see both servers answer. Then one server will be shut down on purpose and the
domain must keep working.

### Part 1. Web tier as a managed instance group (backend engineer, 30 min)

Each web VM serves the store page with NGINX and proxies `/buy` to a small Python
"checkout" service that does real CPU work per request (`config/web-startup.sh`). Static
NGINX alone never reaches 60 percent CPU, so without a CPU-bound endpoint Lab 6.3 has
nothing to scale.

```bash
gcloud compute instance-templates create web-template --machine-type=e2-small \
  --image-family=debian-12 --image-project=debian-cloud --tags=web \
  --metadata-from-file=startup-script=config/web-startup.sh
gcloud compute instance-groups managed create web-group --template=web-template --size=2 --zone=us-central1-a
gcloud compute firewall-rules create allow-web-80 --allow=tcp:80 --target-tags=web,lb
gcloud compute instance-groups managed wait-until web-group --stable --zone=us-central1-a
gcloud compute instances list --filter='name~^web-group'
```

**Validation 1.** Two instances RUNNING; each external IP shows *served by web-group-xxxx*
with a different suffix.

### Part 2. Load balancer VM (load balancer engineer, 30 min)

HAProxy is used (the Canvas guide allows NGINX or HAProxy) because its stats page shows
backend health, which the failure drill needs. `config/lb-startup.sh` writes the
configuration, pulls the backend list from the group and reloads every minute:

```bash
gcloud compute instances create lb-vm --zone=us-central1-a --machine-type=e2-medium \
  --image-family=debian-12 --image-project=debian-cloud --tags=lb \
  --scopes=https://www.googleapis.com/auth/cloud-platform \
  --metadata-from-file=startup-script=config/lb-startup.sh,refresh-script=config/refresh-backends.sh
gcloud compute firewall-rules create allow-stats --allow=tcp:8404 --target-tags=lb --source-ranges=<YOUR_PUBLIC_IP>/32
```

The VM's default service account needs **Compute Viewer** to list the group (the script
grants it; in the console: IAM → the Compute Engine default service account → add role).

**Validation 2.** Open `http://<LB_IP>` and refresh five times: the hostnames alternate.
`curl -sI http://<LB_IP>/static.txt` returns 200. Screenshot 1: the HAProxy config
(`/etc/haproxy/haproxy.cfg` on lb-vm, or `http://<LB_IP>:8404/`). The browser showing both
hostnames is Screenshot 4, taken through the domain or the CDN name in Part 3.
**Checkpoint.** If the hostnames do not alternate, fix this before touching DNS.

### Part 3. DNS and CDN (DNS and CDN engineer, 20 min)

Two options. **Option A** (Cloudflare) is the Canvas version and needs a domain the team owns.
**Option B** (Google Cloud CDN) needs no domain and no extra account: a global external
Application Load Balancer with Cloud CDN goes in front of `web-group`, HTTPS comes from a
Google-managed certificate on the balancer's `<ip>.nip.io` name, and cache hits are visible in
the balancer's log. Option B is what the Student Guide pictures; do either one.

#### Option A. Cloudflare (console)

1. Cloudflare → the domain → DNS → Add record: Type A, Name `passes`, IPv4 the balancer's
   external IP, Proxy status **Proxied** (orange cloud), TTL Auto. Screenshot 2.
2. Caching → Configuration → Caching Level Standard, Browser Cache TTL 4 hours.
3. Verify:

```bash
dig +short passes.<DOMAIN>                       # Cloudflare addresses, not your IP: the proxy works
curl -s -o /dev/null -D - https://passes.<DOMAIN>/static.txt | grep -i cf-cache-status   # GET: MISS first, then HIT
curl -sI https://passes.<DOMAIN>/ | grep -i cf-cache-status             # DYNAMIC: HTML is not cached by default
```

**Validation 3.** `cf-cache-status: HIT` on the second request for `static.txt`. Screenshot 3.
Screenshot 4: the browser showing both hostnames from the domain.
**Checkpoint.** What would make the home page a HIT? A cache rule for HTML, with a TTL short
enough that a schedule change still shows up.

#### Option B. Google Cloud CDN (script or console, no domain)

```bash
ZONE=<zone of web-group> bash scripts/deploy-lab6-cdn.sh <PROJECT_ID>
```

What it builds, in the console's words (Network services → Load balancing → Create load
balancer → Application Load Balancer, Public, Global): a health check `web-hc` on
`/static.txt`, a firewall rule `allow-health-checks` for Google's ranges 130.211.0.0/22 and
35.191.0.0/16, a backend service `web-backend` with the group as backend and **Cloud CDN
enabled (cache mode "Cache static content")**, a URL map `web-map`, an HTTP and an HTTPS
frontend on one global IP `web-cdn-ip`, and a Google-managed certificate `web-cert` for
`<CDN IP with dashes>.nip.io` (print it with `echo "https://${CDN//./-}.nip.io"`; for example `34-49-205-13.nip.io`). The group needs the named port `http:80`, which the script sets.

```bash
CDN=$(gcloud compute addresses describe web-cdn-ip --global --format='value(address)')
for i in 1 2 3 4; do curl -s http://$CDN/ | grep -o 'served by [a-z0-9-]*'; done      # names a backend each time (not necessarily alternating): HTML is not cached
for i in 1 2 3; do curl -s -o /dev/null -D - http://$CDN/static.txt | grep -i -E "^(HTTP/|age:)"; done   # GET, not curl -I: no age = MISS, age counting up = HIT
gcloud logging read 'resource.type="http_load_balancer" httpRequest.requestUrl:"static.txt"' --limit=5 \
  --format='table(timestamp,httpRequest.requestUrl,httpRequest.cacheLookup,httpRequest.cacheHit)'
gcloud compute backend-services describe web-backend --global --format='value(loadBalancingScheme,enableCDN)'   # EXTERNAL_MANAGED True
gcloud compute ssl-certificates describe web-cert --global --format='value(managed.status)'   # PROVISIONING, then ACTIVE after 15 to 30 min
```

Use `grep -i '^age:'`, not `grep -i age`: the latter also matches `Cache-Control: public,max-age=3600`,
which is on the MISS too. Through the CDN the home page names a backend on each request but does not
alternate the way HAProxy does (six requests on 2026-10-31 gave 7j7v, nnfk, r8nv, r8nv, r8nv, nnfk): the
managed balancer spreads by utilization, not per request. The certificate was still PROVISIONING
10 minutes after creation on 2026-10-31; HTTP works meanwhile.

**Validation 3 (option B).** An `age:` header on the second `static.txt` request and
`cacheHit True` in the log. Screenshot 2: Network services → Cloud CDN, `web-backend` as origin
with cache mode Cache static content. Screenshot 3: the headers and the log. Screenshot 4: the address from `echo "https://${CDN//./-}.nip.io"` in a
browser with the lock icon once the certificate is ACTIVE.
**Checkpoint.** Why does the home page never show `age:`? `web-startup.sh` sends
`Cache-Control: public, max-age=3600` only for `static.txt`; the HTML has no cache header and
the cache mode is "static content", so each refresh still reaches a server. Point Locust at
the HAProxy IP or the CDN IP and `/buy` is never cached either (it is a dynamic JSON response).

### Part 4. Failure drill (whole team, 15 min)

```bash
gcloud compute instances stop <web-group instance 1> --zone=us-central1-a
# refresh the domain for 30 seconds; open http://<LB_IP>:8404/
gcloud compute instances start <web-group instance 1> --zone=us-central1-a
```

**Validation 4.** The stats page shows web1 DOWN within about 6 seconds (two failed checks
at 3 seconds) and the site keeps answering from web2. Screenshot 5. The restarted instance can
come back with a new internal IP; the pool then shows `web1 DOWN` until the refresh script runs
(within a minute, or `sudo /usr/local/bin/refresh-backends.sh` on lb-vm).
**Checkpoint.** How many seconds did the balancer take to stop sending traffic to the dead
VM, and where is that configured? `default-server inter 3s fall 2` in the HAProxy config.

**Deliverable 6.2.** Screenshots 1 to 5 and the Canvas summary.

---

## Lab 6.3: prove the store scales before launch day (2 to 3 hours)

**Constraint.** Marketing forecasts 2,000 simultaneous buyers. Present one dashboard
screenshot showing instance count rising while CPU stays under the threshold, and state the
number of servers the resort should expect to pay for during the peak.

### Part 1. Autoscaling (10 min)

```bash
gcloud compute instance-groups managed set-autoscaling web-group --zone=us-central1-a \
  --min-num-replicas=2 --max-num-replicas=6 --target-cpu-utilization=0.6 --cool-down-period=90
gcloud compute instance-groups managed describe web-group --zone=us-central1-a --format='yaml(autoscaler)'
```

**Validation 1.** The autoscaler block shows min 2, max 6, target 0.6 (before this step the
same `describe` prints `null`). Screenshot 1.
New instances join the balancer automatically because of the refresh cron on lb-vm.
**Checkpoint.** What happens above 6? The group stops growing and latency rises; the cap is
a cost decision the resort must make.

### Part 2. Locust VM (20 min)

```bash
gcloud compute instances create locust-vm --zone=us-central1-a --machine-type=e2-medium --image-family=debian-12 --image-project=debian-cloud --tags=locust
gcloud compute firewall-rules create allow-locust-ui --allow=tcp:8089 --target-tags=locust --source-ranges=<YOUR_PUBLIC_IP>/32
gcloud compute ssh locust-vm --zone=us-central1-a
sudo apt-get update && sudo apt-get install -y python3-venv
python3 -m venv ~/lt && source ~/lt/bin/activate && pip install locust
# copy config/locustfile.py here, then:
locust -f locustfile.py --host=http://<LB_IP>
```

Open `http://<LOCUST_VM_IP>:8089`. Point Locust at the **balancer IP**, not the Cloudflare
domain, so the backends see the load.

### Part 3. Dashboard first, then load (20 min)

Console → Monitoring → Dashboards → Create, three line charts: VM CPU utilization filtered
to `web-group`, instance group size for `web-group`, and received bytes on `lb-vm`. Or
`gcloud monitoring dashboards create --config-from-file=config/dashboard.json`.
Save as *Snowbird launch test*.

### Part 4. Two runs (45 min)

Run each for 5 minutes (`deploy-lab6-2.sh` defaults to `RUN_MINUTES=5`). The reference result,
the corrected instructor run of 2026-11-01 below, used 5-minute runs; the guide figures and
the 2026-10-24 table are older 4-minute runs (`RUN_MINUTES=4`) made with the refresh defect.

| Run | Users | Spawn rate | Record after 5 min |
|---|---|---|---|
| 1 | 200 | 20 | requests/s, median ms, failures, instance count |
| 2 | 2,000 | 100 | the same at the peak, plus the dashboard screenshot |

Instance count: `gcloud compute instance-groups managed list-instances web-group --zone=us-central1-a`.

**Validation 2.** Locust at 2,000 users with the charts tab visible. Screenshot 2.
**Validation 3.** The dashboard with CPU climbing past 60 percent, instance count stepping
up, bytes rising, on one time axis. Screenshot 3.
**Checkpoint.** Did any requests fail during scale-out? Read it off Locust: that is the gap
between a new VM booting and HAProxy adding it (up to 60 seconds with the cron refresh).
During run 2, run `grep server /etc/haproxy/haproxy.cfg` on lb-vm and compare the number of
`server` lines with the group size: they must match within a minute of each scale-out.
Stop the run and time the return to 2 instances; scale-in is slower by design (10-minute
stabilisation window).

**Deliverable 6.3.** Screenshots 1 to 3, the table, and the Canvas summary with the number
of e2-small instances to budget for the peak and the monthly cost of the minimum of 2.

## Cleanup (both labs)

```bash
bash scripts/rollback-lab6.sh <PROJECT_ID>        # -n lists, -y skips the prompt
```

It deletes locust-vm, lb-vm, web-group, web-template, the four firewall rules, the Cloud CDN
balancer (forwarding rules, proxies, certificate, URL map, backend service, health check, IP),
the dashboard and the Compute Viewer grant. Delete the Cloudflare record in the Cloudflare
console. At max scale the group alone bills about 90 dollars a month.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Cloudflare 522 | lb-vm missing the `lb` tag or the firewall rule | Add the tag; `allow-web-80` targets `web,lb` |
| Cloudflare 521 | HAProxy not running | `sudo systemctl status haproxy` on lb-vm |
| Hostnames never alternate | Both backends resolve to one VM | Check `/etc/haproxy/haproxy.cfg`; run the refresh script |
| Works by IP, not by domain | Record on the wrong zone or still propagating | `dig` shows which |
| Autoscaler never adds instances | Locust pointed at the CDN domain, cached responses | Use the balancer IP |
| New instances in the group but Locust failures persist | Refresh cron not running or no Compute Viewer role | `sudo crontab -l` on lb-vm; grant the role |
| Failures continue after the group scales out / `haproxy.cfg` lists fewer servers than the group has | `refresh-backends.sh` fails under cron (PATH: cron has `/usr/bin:/bin`, `haproxy` is in `/usr/sbin`) | Run `sudo /usr/local/bin/refresh-backends.sh` by hand once, check `sudo journalctl -u cron`, and make sure the script exports PATH (the current config does) |
| 502 and 503 at 2,000 users | e2-small backends saturate and reset connections; HAProxy's 3 s checks (`fall 2`) mark them DOWN and UP every few seconds; no server UP gives 503, a reset mid-request gives 502 | `sudo journalctl -u haproxy` shows `Connection reset by peer`; larger or more backends that the balancer actually uses (working refresh), or the managed balancer of option B |
| Locust UI unreachable | Firewall source range is not your current IP | Recreate `allow-locust-ui` |

## What changed in the industry, April to October 2026

- **Cloudflare rewrote its AI crawler rules (July 1, 2026; new defaults September 15).** One
  "block AI bots" switch became three categories, Search, Agent and Training; Training and
  Agent crawlers are blocked by default on pages that show ads, Search stays allowed, and Pay
  Per Crawl can set a price per request. A pass store must decide whether AI shopping agents
  may buy on behalf of customers; blocking "Agent" now blocks them.
- **Workers AI merged into AI Gateway (August 2026)** as one control plane for every model
  provider at the edge, which is where a store would run a buying assistant.
- **Autoscaling is predictive and observable.** Managed instance groups offer predictive
  autoscaling (forecast-based scale-out before the 8 a.m. spike), and Gemini Cloud Assist
  investigations (preview) do root-cause analysis across logs, metrics and config, which is
  exactly the question this lab's 503s raise.
- **Self-estimated cloud waste rose to 29 percent in 2026,** the first rise in five years; the
  "what do you pay for on the other 364 days" debrief is a FinOps question.

### Across the providers: balancing, edge and scaling (October 2026)

| Provider | What it offers for this week |
|---|---|
| AWS | Application Load Balancer with CloudFront; Auto Scaling groups with predictive scaling |
| Azure | Application Gateway or Front Door; Virtual Machine Scale Sets with predictive autoscale |
| Google Cloud | Cloud Load Balancing with Cloud CDN, or the HAProxy VM in this lab; managed instance groups with predictive autoscaling |
| DigitalOcean | Regional and global load balancers (IP allow and deny rules, Sept 2026), Spaces CDN, droplet autoscale pools |
| Oracle Cloud | Flexible load balancers, instance pools with autoscaling, OCI WAF; Cloudflare in front of any of them |

Market context (Synergy Research, Q2 2026): 143.4 billion dollars in the quarter, up 43 percent; AWS 28, Azure 20, Google 15 percent.

Sources for this section:
- https://developers.cloudflare.com/ai-crawl-control/changelog/
- https://www.helpnetsecurity.com/2026/07/02/cloudflare-ai-crawler-controls/
- https://www.developersdigest.tech/blog/cloudflare-workers-ai-gateway-unified-control-plane-2026
- https://docs.cloud.google.com/cloud-assist/overview (Gemini Cloud Assist investigations)
- https://www.economize.cloud/blog/state-of-finops-2026/ (29 percent self-estimated waste)

### AI and automation extension (optional, 30 min)

1. **Predictive scale-out:** `gcloud compute instance-groups managed update-autoscaling web-group
   --zone=us-central1-a --cpu-utilization-predictive-method=optimize-availability`, then rerun
   the 200-user test. Did instances appear before CPU crossed 60 percent?
2. **Let an AI read the test:** feed `run_2000_stats.csv` and the HAProxy stats to Gemini CLI
   or Copilot CLI with the question *"Which tier saturated first and what should the resort
   change before launch?"* Compare its answer with the instructor finding (the balancer VM plus
   the two small backends saturated; HAProxy's `maxconn` was not the limit, and the refresh cron
   never added the new instances; see the 2026-10-31 notes and the corrected 2026-11-01 run below).
3. **Agent-aware CDN:** in Cloudflare AI Crawl Control set Search allowed, Agent allowed,
   Training blocked, and write the one-paragraph policy for the marketing director explaining
   why an agent that buys passes is different from a crawler that trains on the site.

## Instructor run (2026-10-24, a separate instructor project)

This table is the 2026-10-24 run in `us-central1-a`. The Student Guides' figures and
numbers come from later runs (2026-10-29 for Labs 6.2 and 6.3, 2026-10-30 for option B, project
`jackson-isiko`, zone `us-west1-b`), so its counts differ from these. Both of those runs had the
refresh defect described below; the reference result is the corrected run of 2026-11-01.

| Validation | Result |
|---|---|
| 6.2 group | web-group of 2 e2-small, each page naming its VM; `/buy` checkout answering |
| 6.2 balancer | lb-vm (e2-medium) alternates both backends on every refresh; `static.txt` 200 |
| 6.2 drill | one instance stopped: HAProxy `web1 DOWN`, 10 of 10 requests served by web2, instance restarted |
| 6.2 Cloudflare | not run: needs a domain on a Cloudflare account; console steps are in Part 3 |
| 6.3 run 1 | 200 users, 4 min: 23,419 requests, 0 failures, 98 req/s, median 4 ms, group 2 to 3 |
| 6.3 run 2 | 2,000 users, 4 min: 139,605 requests, 583 req/s, 86 percent failed with 503 from HAProxy; group stayed at 3 |
| 6.3 scale-in | back to 2 about 7 minutes after the run |
| Rollback | VMs, group, template, three rules, dashboard and the Compute Viewer grant deleted |

Two findings worth teaching. Static NGINX never reaches 60 percent CPU, so the first attempt
(no `/buy`) served 179,515 requests at 2,000 users and never scaled; the CPU-bound checkout
is what makes the autoscaler move.

The second is what produced the 502s and 503s at 2,000 users, settled by a live run on
2026-10-31 (project `jackson-isiko`, zone `us-west1-b`). It was not HAProxy's connection limit:
the frontend showed about 2,000 current connections against a limit of 262,123. Two things
happened together:

1. The e2-small backends saturated and reset connections, so HAProxy's 3 s health checks
   (`fall 2`) marked them DOWN and UP every few seconds (`Connection reset by peer` in
   `journalctl -u haproxy`). Every request that arrived while no server was UP got a 503;
   a reset in the middle of a request gave a 502.
2. The one-minute refresh cron on lb-vm never updated the pool. Root's crontab runs with
   `PATH=/usr/bin:/bin`, `haproxy -c` lives in `/usr/sbin`, so the script failed silently and the
   balancer never learned about the instances the autoscaler added (nor the new internal IP of
   the instance restarted in the failure drill). `config/refresh-backends.sh` now exports a full
   PATH, and `lb-startup.sh` installs it from metadata, so a fresh deployment gets the fix.

The tier that saturates first is the balancer VM plus the two small backends, and scaling the
web tier only helps when the balancer actually sends traffic to the new instances. Keep the
refresh working and give the backends room, or move to the managed Cloud Load Balancer of
option B, which reads the group itself.

### Corrected run (2026-11-01, project jackson-isiko, us-west1-b)

Same script (`scripts/deploy-lab6-2.sh`), refresh fix installed, 5-minute Locust runs from
locust-vm against the HAProxy IP. This is the reference result for Lab 6.3.

| Validation | Result |
|---|---|
| 6.3 run 1 | 200 users, spawn 20: 29,216 requests, 90 failures (0.3 percent), 97.5 req/s, median 4 ms; group 2 to 3. The failures were 503s and dropped connections in the seconds HAProxy reloaded to add the new instance |
| 6.3 run 2 | 2,000 users, spawn 100: 125,674 requests, 7,887 failures (6.3 percent), 419.6 req/s, median 19 ms; group 2 to 6 (the maximum) |
| 6.3 run 2 by endpoint | home page 63,479 requests, 1 failure, median 5 ms; `static.txt` 12,783 requests, 0 failures, median 5 ms; `/buy` 49,412 requests, 7,886 failures (7,842 were 504 Gateway Time-out, 64 were 502), median 200 ms |
| 6.3 scale-in | the group stayed at 6 for about 11 minutes after the run ended (07:48:46), then went to 4 and to 2 within a minute (2 at 08:00:14), consistent with the 10-minute stabilisation window |
| Before the fix, same project | the 2026-10-31 run of the same script: 2,000 users gave 502 or 503 on most requests, and the group reached 6 while `haproxy.cfg` still listed two servers, one of them a stale IP |

With the pool refreshing, the home page and `static.txt` stay clean at 2,000 users; the only
failures are the CPU-bound `/buy` timing out while new instances boot. Scaling the web tier
helps only when the balancer learns about the new instances, so have students run
`grep server /etc/haproxy/haproxy.cfg` on lb-vm during run 2 and compare it with the group size.

### Verification run (2026-10-31, project jackson-isiko, us-west1-b)

Every Lab 6.2 verification row of the verification list matched: members RUNNING, the `web_pool` CSV,
the `haproxy.cfg` server lines plus the cron line, `static.txt` 200 OK, the `/buy` JSON receipt.
Right after the failure drill the restarted instance had a new internal IP and the pool showed
`web1 DOWN` until the refresh script ran. The autoscaler policy row printed `null` until Lab 6.3
Part 1 creates the autoscaler. Option B: `backend-services describe web-backend` printed
`EXTERNAL_MANAGED True`; `grep -i age` matched `max-age` on the MISS too, so the check uses
`grep -i '^age:'`; a `gcloud logging read` without the `static.txt` filter printed a blank, True,
True (the newest entry was a home-page request); the certificate was still PROVISIONING 10
minutes after creation; the home page through the CDN IP named a backend each time without
alternating.

## Stretch

Rerun run 2 with `--host=https://passes.<DOMAIN>` and compare requests per second seen at
the balancer; the difference is what Cloudflare absorbed, mostly the static file.

## Debrief

Which single change would have saved the 2025 launch: the load balancer, the CDN, or
autoscaling? What does the resort pay for on the other 364 days, and how would you bring
that down?
