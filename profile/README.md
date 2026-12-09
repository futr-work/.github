[![futr.work — One fleet. Twelve AI pods for intake, sales, growth and operations.](https://raw.githubusercontent.com/futr-work/.github/main/profile/pod-fleet.png)](https://futr.work/pods)

<p align="center"><a href="https://futr.work/pods"><strong>Explore all 12 pods</strong></a> &nbsp; · &nbsp; <a href="https://futr.work/activity">See live activity</a> &nbsp; · &nbsp; <a href="https://futr.work/#pricing">Managed plans</a> &nbsp; · &nbsp; <a href="https://github.com/futr-work/factory-pods">Open-source toolkit</a></p>

## What work would you hand off?

An unanswered inquiry, a deposit you’re still chasing, a checkout form that quietly broke. **Futr Work gives businesses a dedicated software worker, called a pod, for each of these jobs.** Run one on its own or connect several to the phones, calendars, payment tools, and team channels you already use.

![How a pod works. A business event triggers a specific task and produces a result your team can act on.](https://raw.githubusercontent.com/futr-work/.github/main/profile/pod-workflow.png)

## Find a pod for your team

| Intake & customer conversations | What it does |
| --- | --- |
| [Voice Receptionist](https://futr.work/voice-receptionist) | Answers callers’ questions and books appointments on your calendar. |
| [Missed-Call Text-Back](https://futr.work/missed-call-textback) | Texts a caller when your line is busy and asks what they need. |
| [Webchat-to-SMS](https://futr.work/webchat-to-sms) | Moves a website question into a text conversation the visitor can continue after leaving the page. |

| Sales & scheduling | What it does |
| --- | --- |
| [Speed-to-Lead](https://futr.work/speed-to-lead) | Responds to a new form inquiry and connects the prospect with a sales rep. |
| [No-Show Shield](https://futr.work/no-show-shield) | Lets customers confirm or reschedule an appointment by replying to a text. |
| [Database Reactivation](https://futr.work/database-reactivation) | Follows up with past inquiries and identifies people who are ready to book. |

| Marketing & visibility | What it does |
| --- | --- |
| [Content Creator & Growth](https://futr.work/content-creator) | Turns project wins into social posts and articles for your team to approve. |
| [Google Review Booster](https://futr.work/review-booster) | Invites customers to review your business after a completed job or payment. |
| [Authority SEO](https://futr.work/authority-seo) | Checks sitemaps and crawler access so your team can fix pages that search engines can’t reach. |

| Payments & operations | What it does |
| --- | --- |
| [Text-to-Pay & Deposit Collector](https://futr.work/text-to-pay) | Sends customers a mobile payment link for a deposit or outstanding invoice. |
| [Checkout & Form Sentry](https://futr.work/checkout-sentry) | Tests checkout and lead forms, then alerts your team when a submission fails. |
| [Model Governor](https://futr.work/model-governor) | Tracks AI usage and costs, and switches providers when a model hits a rate limit. |

## See a pod at work

Try a customer conversation in the [interactive simulator](https://futr.work/#reception). To see an operational pod running on Futr Work’s own site, open the [live crawler activity view](https://futr.work/activity).

## Run it your way

**For business teams.** Choose a managed pod for one workflow or a fleet for several. [Compare plans and hosting](https://futr.work/#pricing).

**For developers.** [Factory Pods](https://github.com/futr-work/factory-pods) is the open-source TypeScript toolkit for building your own workers on Cloudflare. Scaffold a starter, install its dependencies, create its local database tables, and run it:

```sh
npm create @futr-work/factory-pod@latest my-worker
cd my-worker
npm install
npx wrangler d1 execute DB --local --file=schema.sql
npm run dev
```

[Browse reference implementations](https://github.com/futr-work/factory-pods/tree/main/pods) · [Read the pod contract](https://github.com/futr-work/factory-pods/blob/main/docs/pod-contract.md) · [View the catalog as JSON](https://futr.work/api/pods)
