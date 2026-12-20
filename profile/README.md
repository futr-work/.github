[![futr.work: the front office that runs itself, for home service businesses](https://raw.githubusercontent.com/futr-work/.github/main/profile/hero.svg)](https://futr.work)

Every call answered, booked, paid, reviewed and rebooked, on the phone number, calendar and Stripe account you already have.

<p align="center"><a href="https://futr.work/#watch"><strong>Watch one job go through</strong></a> &nbsp; · &nbsp; <a href="https://futr.work/pods">See the parts</a> &nbsp; · &nbsp; <a href="https://futr.work/#pricing">Pricing</a> &nbsp; · &nbsp; <a href="https://github.com/futr-work/shipyard">Open source</a></p>

## One system, seven parts

Built for service and emergency trades with technicians in the home: HVAC, plumbing, electrical, roofing, garage doors, pest control. Each part handles one stage of the loop, and all of them share one customer record, so each part knows what the others did.

[![The loop: Answered, Booked, Paid, Reviewed, Rebooked](https://raw.githubusercontent.com/futr-work/.github/main/profile/loop.svg)](https://futr.work/pods)

| Stage | Part | What it does |
| --- | --- | --- |
| **Answered** | [Voice receptionist](https://futr.work/voice-receptionist) | Answers calls, qualifies the lead and books it on your calendar. |
| | [Missed-call text-back](https://futr.work/missed-call-textback) | Texts the caller back when nobody can pick up. |
| | [Website chat](https://futr.work/webchat-to-sms) | Moves a website question into a text conversation the visitor can continue later. |
| **Booked** | [No-show shield](https://futr.work/no-show-shield) | Confirms visits by text so the truck never rolls to an empty house. |
| **Paid** | [Tech checkout](https://futr.work/text-to-pay) | Sends a mobile payment link before the truck leaves. |
| **Reviewed** | [Review booster](https://futr.work/review-booster) | Asks happy customers for a Google review after the job. |
| **Rebooked** | [Reactivation](https://futr.work/database-reactivation) | Brings past customers back for the next season. |

You keep your number, your calendar (Google or Outlook), your Stripe account and your people. Your dispatcher still decides every callout. Refunds and messages to many customers wait for your OK in one approvals inbox, on your phone, Slack or Telegram. Every Monday you get one number: calls answered, jobs booked, money collected, customers rebooked.

## Pricing

**$349 a month for all seven parts**, after a 14-day free trial. Any single part is $99 a month with the same trial. No contract, no setup fee, no per-user fees. [Start a free trial](https://futr.work/#pricing).

Not a home service shop? [Speed-to-Lead](https://futr.work/speed-to-lead), [Checkout & Form Sentry](https://futr.work/checkout-sentry), [Content Creator & Growth](https://futr.work/content-creator), [Authority SEO](https://futr.work/authority-seo) and [Model Governor](https://futr.work/model-governor) run on their own. See [industries](https://futr.work/for) and [comparisons](https://futr.work/compare).

## Built in the open

The rules the system runs by are public. It's built with Shipyard, our open-source standard for AI that does real work. Because the rules are written down where anyone can check them, nobody (including us) can change them quietly.

| Repo | What it is |
| --- | --- |
| [**shipyard**](https://github.com/futr-work/shipyard) | Open standard and zero-dependency `sy` CLI for building and launching autonomous AI workers: five fail-closed gates, cross-family verification, SQLite logbook. MIT. |
| [**shipbroker**](https://github.com/futr-work/shipbroker) | The `ship.yaml` schema and validator behind the [Shipbroker directory](https://ships.futr.work) of ready-made workers. |
| [**factory-pods**](https://github.com/futr-work/factory-pods) | TypeScript toolkit for autonomous edge workers on Cloudflare Workers with D1 state and an MCP interface. |
| [**worldview**](https://github.com/futr-work/worldview) | Map any dev stack, server fleet or agent ecosystem into a read-only 3D and 2D atlas. |

Building for the trades yourself? Start here:

```sh
git clone https://github.com/futr-work/shipyard
```

Run your workers on [Managed Harbor](https://app.futr.work), or browse ready-made ones on [Shipbroker](https://ships.futr.work).

---

[futr.work](https://futr.work) · [Guides](https://futr.work/blog) · [contact@futr.work](mailto:contact@futr.work)
