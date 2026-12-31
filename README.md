# Awesome-Synthetic-Uptime-API-Monitoring

## Top Synthetic Uptime & API Monitoring Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Global Probe Networks, Browser Journeys & Self-Hosted Check Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Synthetic Uptime & API Monitoring**. These tools proactively simulate user journeys and API interactions from distributed checkpoints—executing scheduled tests before real users encounter errors—so teams detect latency spikes, DNS misconfigurations, and downtime before customers report them.

**Examples** include Datadog Synthetics, Checkly, Pingdom, Catchpoint, New Relic Synthetics, ThousandEyes, UptimeRobot, Site24x7, Elastic Synthetic Monitoring, Better Stack, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the probe and check-engine layers**. **otel-net-prober** emits vendor-neutral OpenTelemetry traces and golden-signal metrics for DNS, TCP, and HTTP probes—with zero SaaS lock-in and a turnkey Grafana stack . **pulsecheck** provides a self-hosted uptime monitor with HTTP/TCP/ping checks, TLS certificate expiry warnings, and alerts through shoutrrr (Slack, Telegram, Discord, email, ntfy, and 20+ more) . **Uptime** is a Go-based HTTP monitoring service with Telegram alerting, Prometheus metrics, and an embedded React dashboard . The gap versus SaaS is **global probe distribution and managed browser journeys**—Datadog and Checkly run checks from dozens of locations worldwide, while open-source tools probe from infrastructure you provision .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Synthetics](https://www.datadoghq.com/product/synthetic-monitoring/)**  
  **Managed API, HTTP, SSL, and multi-step browser tests** unified with APM traces, logs, and metrics. **Pricing**: **$5/month per 10,000 API test runs**; **$12/month per 1,000 browser test runs** . **14-day free trial** with full access—no credit card required . **Best for**: teams already on Datadog wanting synthetic tests correlated with APM traces—accepting that the host meter is the primary cost floor, not the canary meter [citation:5].

- **[Checkly](https://www.checklyhq.com/)**  
  **Monitoring-as-code platform for API and browser checks using Playwright** . **Pricing**: **Hobby $0/month** (10 uptime monitors, 1,000 browser checks, 10,000 API checks); **Starter $24/month** (50 monitors, 3k browser, 25k API); **Team $64/month** (75 monitors, 12k browser, 100k API, private locations) . **Overage**: browser checks **$4.00 per 1k** included, **$6.50 per 1k** overage; API checks **$1.80 per 10k** included, **$2.60 per 10k** overage . **Best for**: developers wanting Playwright-powered browser checks and API monitoring with CI/CD integration—accepting that private locations require Team tier or higher .

- **[Pingdom (SolarWinds)](https://www.pingdom.com/)**  
  **Industry-leading website monitoring with synthetic checks and real user monitoring**—starts at **$10/month** . **Capabilities**: multi-location monitoring, page speed analysis, transaction monitoring, root cause analysis . **Best for**: teams wanting a proven uptime monitoring platform with RUM and page speed—accepting SolarWinds' pricing model.

- **[Catchpoint](https://www.catchpoint.com/)**  
  **Enterprise Internet Performance Monitoring (IPM) with 2,500+ global nodes** across backbone, broadband, and cloud . **Pricing**: **quote-based, not published**—Vendr benchmarks show **$40,000–$75,000/year** for 10–25 nodes, **$75,000–$200,000/year** for 25–75 nodes, and **$200,000–$500,000+** for enterprise deployments . **Overage rates** can be **1.5–2×** contracted per-unit price . **Best for**: enterprises needing the deepest global probe network and network path analysis—accepting opaque quote-based pricing and significant negotiation leverage [citation:9].

- **[New Relic Synthetics](https://newrelic.com/)**  
  **Enterprise synthetic monitoring with scripted browser tests**—**500 synthetic monitor checks included** on Free tier; **10,000** on Standard; **1,000,000** on Pro; **10,000,000** on Enterprise . **Additional checks**: **$0.005 per check** beyond included allocation . **Free tier**: 100 GB ingest, one full platform user, unlimited basic users—no per-host charges . **Best for**: New Relic customers wanting synthetic monitoring integrated with APM and infrastructure—accepting check-based overage pricing [citation:10].

- **[ThousandEyes (Cisco)](https://www.thousandeyes.com/)**  
  **Global synthetic monitoring and network intelligence**—annual subscription based on **test units** calculated from number, type, and frequency of monitoring tests . **Modules**: Network & App Synthetics, Endpoint Experience, Internet Insights, Cloud Insights, Traffic Insights . **Traffic Insights**: FPS usage calculated as a percentage of synthetic test units . **Best for**: enterprises needing global synthetic monitoring with traffic visibility at enterprise locations—accepting unit-based pricing that requires modeling test cadence and region mix [citation:11].

- **[UptimeRobot](https://uptimerobot.com/)**  
  **Popular uptime monitoring with a generous free tier**—**Free $0/month**: 50 monitors, 5-minute interval, HTTP/port/ping/keyword/API/UDP/DNS/SSL monitors, basic status pages . **Solo $9/month** (annual): 10 monitors, 60-second interval, all monitor types, 3 status pages, 12-month retention . **Team $35/month**: 100 monitors, 30-second interval, 3 seats, 100 status pages, webhook/Zapier/PagerDuty . **Scale $65/month**: 200 monitors, 15-second interval, 5 seats, unlimited status pages . **False alert prevention** on every plan—other data centers re-check before alerting . **Best for**: teams wanting a free tier with broad monitor types and false-alert prevention—accepting that 5-minute intervals on Free limit rapid detection [citation:12].

- **[Site24x7](https://www.site24x7.com/)**  
  **Website uptime and infrastructure monitoring**—**Web Uptime at $9/month** (annual): 25 basic monitors, 1-minute poll frequency, 120+ locations, 1 GB logs, 10M RUM pageviews, 20 status pages, 50 SMS/voice credits . **Pro at $39/month**: adds server/network/APM monitoring . **Enterprise at $225/month** (annual) . **Add-ons**: additional monitors, logs, network interfaces, NetFlow interfaces, RUM pageviews priced separately . **Best for**: SMBs and MSPs wanting website uptime plus infrastructure monitoring in one platform—accepting that server monitoring consumes two basic monitors per server .

- **[Elastic Synthetic Monitoring](https://www.elastic.co/observability/synthetic-monitoring)**  
  **Synthetic tests run on Elastic's global managed infrastructure**—available as an add-on to **Observability Complete** projects . **Pricing**: **$0.0123 per browser test run**; **$28.00 per location/month** for lightweight testing locations (unlimited ping availability tests for a flat rate) . **Ingest**: logs, traces, synthetics, RUM priced similarly—**as low as $0.07/GB** (Logs Essentials) or **$0.09/GB** (Complete) [citation:4]. **Best for**: Elastic-centric teams wanting synthetic monitoring within their existing Elastic deployment—accepting that synthetic monitoring requires Observability Complete [citation:4].

- **[Better Stack](https://betterstack.com/)**  
  **Uptime monitoring with incident management and on-call**—**Free for personal projects**; **Starts at $29/month** (annual) for a single responder license with unlimited phone call alerts, unlimited team members, and free telemetry access . **Includes**: 10 monitors, 30-second check frequency, unlimited SMS, multi-location checks, TCP/UDP port monitoring, SSL monitoring, TLD expiration monitoring, DNS server monitoring, traceroute & MTR diagnosis, status pages . **Heartbeats (cron monitoring)**: **$20/month** for scheduled job monitoring . **Best for**: teams wanting uptime monitoring tightly integrated with incident management and on-call—accepting that responder seats are the pricing unit [citation:7].

## Open-Source GitHub Projects

- **[otel-net-prober](https://pypi.org/project/otel-net-prober/)**  
  **OpenTelemetry Synthetic Network & Service Prober**—continuously executes asynchronous DNS, TCP connect, and HTTP(S) synthetic probes configured via external YAML, emitting **vendor-neutral OpenTelemetry traces and golden-signal metrics over OTLP/gRPC** alongside structured JSON logs correlated by trace_id and span_id . **Key advantage vs. Prometheus Blackbox Exporter**: native OTel CLIENT spans (`probe.dns`, `probe.tcp`, `probe.http`) over OTLP/gRPC—metrics-only tools cannot provide trace spans . **Telemetry contract**: `probe.duration.ms` histogram, `probe.requests.total` counter, `probe.errors.total` counter, `probe.target.up` gauge—all with service.name, probe.name, probe.type, probe.target, region, cluster attributes . **Turnkey stack**: `docker compose up` with OTel Collector, Prometheus, and pre-provisioned Grafana dashboard . **Runs locally or on k3s/k8s**—100% open-source Apache-2.0, zero SaaS lock-in . **Best for**: teams wanting vendor-neutral synthetic probing with OpenTelemetry-native traces and metrics—accepting that you provision the probe infrastructure and Grafana stack yourself .

- **[pulsecheck](https://pypi.org/project/pulsecheckcli/)**  
  **Self-hosted uptime monitor with YAML config and SQLite state**—checks HTTP(S) endpoints, TCP ports, and ping on a schedule; tracks up/down/slow state; sends alerts through **shoutrrr** (Slack, Telegram, Discord, email, ntfy, and 20+ more) . **Features**: HTTP checks with method/headers/body/expected status/redirect limit/max response time; **TLS certificate expiry warnings** (`ssl_warn_days`); TCP and ping checks with optional IPv4/IPv6 forcing; **alerts only on state change** (`down_after` to ignore blips); optional repeat reminders (`remind_every`); per-site tags, intervals, and alert routing; UTC maintenance windows; **OpenTelemetry push** (OTLP/HTTP JSON metrics and logs) to any collector . **No dashboard, no git history**—runs from GitHub Actions, GitLab CI, cron, or serverless on Vercel and Cloudflare Workers . **Python 3.12–3.15**, MIT licensed . **Best for**: teams wanting a lightweight, config-driven uptime monitor with broad alert channel support—accepting that status is text/JSON/markdown output, not a web UI [citation:3].

- **[Uptime (kgantsov/uptime)](https://pkg.go.dev/github.com/kgantsov/uptime)**  
  **Self-hosted HTTP uptime monitoring service with REST API and React dashboard**—written in Go; polls HTTP endpoints at configurable intervals, records response times and status codes, sends **Telegram notifications** on state changes . **Features**: automatic retry with exponential back-off before marking down; **Prometheus metrics endpoint** at `/metrics`; **SQLite storage** (no external database); OpenAPI 3.1 docs at `/docs`; JWT authentication; embedded React dashboard served from the same binary . **Heartbeat pruning**: records older than 30 days are pruned automatically . **Docker**: multi-stage Dockerfile, default target linux/arm/v7 (Raspberry Pi) . **Best for**: teams wanting a self-contained Go binary with Prometheus integration and Telegram alerting—accepting that Telegram is the only notification channel [citation:15].

### Additional Strong Open-Source Options

- **Prometheus Blackbox Exporter** — The standard Prometheus exporter for HTTP, HTTPS, DNS, TCP, and ICMP probing—metrics-only, no trace spans . **Best for**: teams already on Prometheus wanting synthetic probes as metrics—accepting that it does not emit OpenTelemetry traces and requires manual Grafana wiring [citation:1].
- **AcumenLogs Synthetic** — First-class synthetic and uptime monitoring with real Chrome, AI prompt-based synthetic journey generation, Lighthouse monitoring, and video recording . **Best for**: teams wanting AI-assisted synthetic journey creation—accepting that it is a commercial service, not open-source [citation:14].

**Frameworks for building custom systems**: For **vendor-neutral synthetic probing with OpenTelemetry-native traces and metrics**, **otel-net-prober** emits OTLP/gRPC spans and golden-signal metrics for DNS/TCP/HTTP probes—with a turnkey Grafana stack and zero SaaS lock-in . For **a lightweight YAML-driven uptime monitor with broad alert channels**, **pulsecheck** provides HTTP/TCP/ping checks, TLS expiry warnings, and shoutrrr notifications—running from CI or cron with no persistent daemon . For **a self-contained Go binary with Prometheus metrics and Telegram alerting**, **Uptime** embeds a React dashboard and SQLite storage . **No open-source project matches Datadog's global probe network**, **Checkly's Playwright browser journeys**, or **Catchpoint's 2,500+ nodes**—those require commercial infrastructure .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source probes run from infrastructure you provision**: **otel-net-prober**, **pulsecheck**, and **Uptime** execute checks from the server or CI runner you deploy them on . **Global probe distribution**—checking from multiple geographic locations—is a commercial SaaS capability (Datadog, Checkly, Catchpoint). Open-source gives you the check engine; commercial SaaS gives you the global network [citation:2].
- **Catchpoint pricing is quote-based and opaque**: Vendr benchmarks show **$40,000–$75,000/year** for 10–25 nodes, **$75,000–$200,000/year** for 25–75 nodes, and **$200,000–$500,000+** for enterprise . Overage rates can be **1.5–2×** contracted per-unit price . Do not accept an initial quote without market context [citation:9].
- **UptimeRobot's Free tier has 5-minute intervals**: Solo ($9/month annual) unlocks 60-second checks and broader monitor types . Free includes 50 monitors but **notify seats are unavailable**—you cannot alert other team members without upgrading [citation:12].
- **Elastic Synthetic Monitoring requires Observability Complete**: Synthetic browser tests are **$0.0123 per test run** and are available only with Observability Complete projects . Lightweight testing locations are **$28/location/month** for unlimited ping availability tests [citation:4].
- **pulsecheck has no persistent daemon or dashboard**: It runs as a scheduled command—state lives in SQLite, status output is text/JSON/markdown . It is designed for CI/cron/serverless execution, not for a continuously running web UI [citation:3].
- **Prometheus Blackbox Exporter emits metrics only**: It does not produce OpenTelemetry trace spans—if you need trace-correlated logs and spans, **otel-net-prober** is the open-source alternative [citation:1].

---

**Made for SREs, DevOps engineers, and platform teams evaluating synthetic uptime and API monitoring infrastructure.**  
Let's make synthetic monitoring choices more open, trace-aware, and honestly scoped.
