# Agent Automation Scheduler v2

Run multiple AI agents, cron jobs, and workers as one disciplined system — instead of a pile of overlapping scripts.

## What you get
- **Central scheduler pattern**: register, merge duplicate in-flight demand, stagger same-source calls, resource admission, condition wake-up, cancel/recovery, receipt-driven rescheduling.
- **Direct-entry boundary**: user queries, help, manual checks, and third-party APIs bypass the scheduler by design.
- **Three-store separation** (scratch / formal / diagnostics) with committed-only reads and a generation guard against stale write-backs.
- **Single-writer discipline** per store, cross-store commit procedure, and honest bottleneck notes (main-thread writes, head-of-line blocking).
- **Target vs current labeling**: every mechanism marked target / current / to-build / proposed / undecided, so a review diagram is never sold as a shipped system.
- **Four-step verified archiving**: read → commit → read back → clear.

## Who it's for
Indie builders and small teams running agent fleets, automation pipelines, or scheduled AI workflows who keep hitting collisions, duplicate work, and unverifiable "done" claims.

## Pricing
- **$1** — Starter: SKILL.md core method
- **$4.90** — Pro: core method + checklists + task lifecycle templates
- **$9.90** — Studio: everything + worked multi-agent dispatch examples and archive/queue patterns

## Disclaimer
Workflow guidance for learning purposes, originally rewritten from studied material. No guarantee of income, uptime, or business results. You remain responsible for your systems, credentials, data, and legal compliance.

## Buy / Support

This skill is proprietary and licensed for use only — ownership is not transferred. To purchase a license, email **leishao251@gmail.com** with the product name "Agent Automation Scheduler" and you will receive payment and delivery instructions. Derivative works are permitted under the proprietary license, subject to a 10% rights-holder share — see [`LICENSE-PROPRIETARY.md`](LICENSE-PROPRIETARY.md).

购买授权请发邮件至 leishao251@gmail.com，注明产品名；专属授权、只授权使用，二次开发含 10% 权利方份额，见 LICENSE-PROPRIETARY.md。

License: proprietary, use-only; derivative works subject to 10% rights-holder share — see `LICENSE-PROPRIETARY.md`. 专属授权，见 LICENSE-PROPRIETARY.md。
