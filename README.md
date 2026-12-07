# AI job search tool for software engineers: what Backdoor's free tier covers, what the $29/$79/$99 passes add, and when emailing founders beats auto-apply

Backdoor AI is a hiring copilot built around startup roles, and the career-help part is free: the chat, the research on your background, your resume, a sample search and one draft email. Sending outreach costs a pass you buy once and never renews: **$29 for 7 days, $79 for 30 days, $99 for 90 days** outside India, and ₹999, ₹1,999 or ₹2,499 in India.

That suits a software engineer who wants to reach a founder at a funded startup before the role is posted anywhere. It does not fill in or submit an ATS form, and its ceiling is 10 new founders a day, 20 if you ask. So the honest comparison is not "Backdoor vs. every other AI job search tool". It is "10 emails to people who can hire you" against "100 applications into a queue", and the right answer depends on where you're applying.

What follows: the three passes side by side, where the automation in this category actually stops, what "free" means for each tool engineers shortlist, and the cases where a $2–10/month open-source setup beats all of them.

> **Quick verdict:** targeting seed to Series B startups, and you'd rather have ten founder conversations a week than a hundred applications pending? Start on the free tier, and buy the **$79 30-day pass** once the drafts read like something you'd send. The $99 90-day pass works out to about $1.10 a day and is the one to take if your search will run a quarter. 👉 [Start free and check the current pass prices](https://backdoorai.app/with/cash)

## The three passes, what they cost, and what actually changes between them

Every pass ships the same machinery: up to 10 new outreach emails a day (20 on request), automatic follow-ups in the same thread that stop when someone replies, WhatsApp or iMessage for the daily notes, a web dashboard, and sending from your own Gmail after you approve each note. The differences are duration, the per-day price, and one protection that only applies to the longer passes.

| Pass | What you get | Price outside India | Price in India | Best for | Buy |
| --- | --- | --- | --- | --- | --- |
| Free (career help) | Chat, research on your background, resume help, a sample search with one draft email, intros to partner startups | $0 | $0 | Judging whether the drafts sound like you | [Start free](https://backdoorai.app/with/cash) |
| 7-day pass | Up to 10 new founders a day, follow-ups, dashboard | $29 (about $4.14/day) | ₹999 | One focused week, or a single funding cycle you want to hit | [Buy the 7-day pass](https://backdoorai.app/with/cash) |
| 30-day pass | Same limits, plus a free 30-day extension if 50 first emails get no founder reply | $79 (about $2.63/day) | ₹1,999 | A normal search month | [Buy the 30-day pass](https://backdoorai.app/with/cash) |
| 90-day pass | Same limits and the same extension rule, longest runway | $99 (about $1.10/day) | ₹2,499 | Senior or staff-level searches that take a quarter | [Buy the 90-day pass](https://backdoorai.app/with/cash) |

Three details from Backdoor's terms that change how you should buy:

- **Nothing renews.** A pass is a one-off purchase. There is no subscription to cancel and no annual price hiding behind a monthly figure.
- **Passes stack.** Buy a second pass while one is running and its days are added to the end of the current one, so buying early costs you nothing.
- **Old subscription prices are frozen.** Anyone still on a legacy USD monthly, quarterly or $8 weekly plan, or a rupee subscription, keeps that price until the plan ends. New buyers get pass pricing.

The 30 and 90-day passes carry the only refund-adjacent promise in the pricing: send 50 first outreach emails and get no reply from any founder, and Backdoor adds 30 days once, free. Fifty first emails is five working days at the standard daily cap, so the promise is testable inside the first week or two of a 30-day pass rather than at the end of it.

## Where the automation stops: four ways an AI job search tool can "apply"

This is the part the category's landing pages tend to blur, and it decides whether a tool can help you at all.

| Path | Who does it | Where it breaks |
| --- | --- | --- |
| Direct submission through ATS APIs | Advant says it submits Greenhouse, Lever and Ashby applications on its own | Personal questions and CAPTCHAs come back to you; Workday and iCIMS sign-ins fall back to a browser extension |
| Assisted fill in a visible browser | HireSignal opens the real form, fills standard fields, attaches your resume and cover letter, then hands over for you to click Submit | There is no applicant-side submission API to use: Greenhouse's requires an employer key and returns HTTP 401 without one, and Ashby's sits behind reCAPTCHA |
| Matching and materials only | Leap and Vela score roles and tailor documents; applypack builds the application pack and states that nothing is ever submitted for you | Nothing leaves your machine, so the sending is still your job |
| No form at all | Backdoor writes to the founder directly | Only works where a founder actually reads their own inbox |

Backdoor's automation sits in the writing and the chasing, not the submitting. Each morning it picks startups from funding, launch and hiring news, finds a founder's address that is printed on a public page (it won't guess one from a name pattern, and it tells you when it finds none), and drafts a note. You reply SEND, EDIT or SKIP. It sends from your Gmail and follows up in the same thread until someone answers. Nothing touches LinkedIn, and the mail comes from your own address, which is why it lands in an inbox rather than a filter and why the reply arrives to you.

The trade is volume, and it's deliberate. HireSignal's write-up of the technical constraint is the clearest explanation of why the rest of the market can't promise true full automation, and it's worth reading before you believe any tool that says it applies everywhere for you. Backdoor sidesteps the constraint instead of fighting it.

If your applications are going to large employers through Workday, this tool has nothing to do. It also won't help if you want 200 applications out this month. 👉 [Try the free tier on your own resume before paying for a pass](https://backdoorai.app/with/cash)

## What "free" means for each tool on your shortlist

Four different products use the same word, and the gap between them is bigger than the price gap.

| Tool | What free includes | What comes next |
| --- | --- | --- |
| Backdoor | Career help, research on you, resume, a sample search and one draft email, intros to partner startups | Passes from $29 (7 days) to $99 (90 days), non-renewing |
| Leap | A free account with no credit card: matching by stack and seniority, company blacklists, separate IC and management tracks | No paid tier or price published on the page |
| Vela | A 7-day trial with no credit card, cancel anytime: 70%+ fit filtering, three sweeps a week across 10+ boards, 8–10 interview questions per role | Price after the trial is not shown |
| Advant | Matching, the tracker and the first 25 tailored applications, no card to sign up | Pro removes the cap; the price isn't on the page |
| applypack | The software, self-hosted, with your data in your own Postgres | Your own AI bill: roughly **$2–10/month** on an Anthropic API key, about $0.003 per posting classified on Haiku 4.5, or $0 if you already pay for Claude, ChatGPT or Gemini CLI, or run a local model |
| HireSignal | The software, running locally on SQLite, with a 37,000-company board directory and 14 ATS platforms | Your own compute and API; the first full sync can take an hour or more on CPU |

Backdoor's free tier is the only one on that list that includes a real, sendable draft. One email is enough to judge whether the writing sounds like you, which is the question that matters before any of these tools gets money.

## Which jobs this reaches, and which it doesn't

Backdoor starts from funding rounds, launches and hiring news rather than from a jobs board. A posted role is never required, which is the point: at a seed-stage company the founder often hires before the listing goes up, and a note that arrives that week reads differently from an application that arrives after 300 others.

The reverse is the limit. At a company large enough to run a recruiting team, the founder isn't reading the inbox and the portal is the only door. Nothing in Backdoor's terms or its published comparisons claims coverage of LinkedIn, Indeed or Glassdoor either, so treat it as a complement to board coverage, not a replacement.

The tools built the other way round have the opposite profile. applypack runs 33 kinds of source, including 12 ATS vendors and 20 aggregators, up to eight searches at once, and states plainly that it will never support LinkedIn, Indeed, Glassdoor, Workday or Wellfound because it only uses official APIs and RSS. HireSignal ships a directory of 37,000 company boards across 14 ATS platforms. Both reach far more posted roles, and both hand the sending back to you.

## Who should not buy a pass

**You want volume at posted roles.** Advant's first 25 tailored applications are free, and it submits to Greenhouse, Lever and Ashby itself. That is a better first stop if your list is full of job posts rather than companies.

**You already pay for Claude or ChatGPT and don't mind a terminal.** applypack's own numbers put an Anthropic API bill at about $2–10 a month, with a resume score that caps at 30 when there's no core-stack overlap and treats Vue as not-React. A $99 pass is 10 to 50 months of that, so the open-source route wins on cost if you'll do the setup and click Submit yourself.

**You need interview preparation.** Vela generates 8–10 role-specific questions per job, covering system design, coding and behavioral rounds. Backdoor doesn't do that.

**Your targets are enterprises, or you'd rather not have mail sent from your own Gmail.** Both are structural, not fixable with a bigger pass.

**You can't reply to a daily message.** The product runs on a SEND, EDIT or SKIP loop. If you won't check WhatsApp, iMessage or the dashboard most mornings, the daily cap becomes a backlog.

## Questions engineers ask before buying

**Will it invent experience I don't have?**
The draft is built from what you share and is only sent after you approve it, so the review step is the safeguard. Every tool in this category makes a version of the same claim: Leap says it won't add languages, frameworks or results you haven't provided, Vela says no invented skills ever, and applypack runs a fact gate so a number missing from your resume never reaches the cover letter. None of those claims has independent verification, which is why the approval step matters more than the marketing line.

**Can it apply to a Workday posting?**
No. Backdoor doesn't submit applications anywhere. If a Workday application is unavoidable, an assisted-fill tool that opens the real form in your browser and stops before Submit is the closest thing to help that exists.

**Where does my data go?**
Backdoor connects to your Google account to send mail and reads the context you give it, per its terms. If keeping everything local is a requirement, HireSignal and applypack both run on your own machine with a local database.

**What happens when a pass expires?**
Nothing renews and nothing is charged. The pipeline and dashboard stay as they are, and outreach stops until you buy another pass, which you can do at any point without losing the days you already paid for.

**Is 7 days enough?**
At 10 new founders a day, a week is up to 70 first emails, plus the follow-ups that come after. It's enough to learn whether founders reply to your framing. If they do, the 30-day pass costs about $2.63 a day against $4.14, so the second purchase should usually be the month.

## How to decide

Aiming at startups, and the bottleneck is that nobody knows you exist → start free, buy the **$79 month** once a draft reads well, move to the **$99 quarter** if the search will run longer than a month.

Applying to posted roles at scale, with Workday and Greenhouse in the mix → Advant's free 25 applications first, then decide about Pro.

Comfortable in a terminal, already paying for an AI subscription, and you'd rather own the data → applypack, at a token bill measured in single-digit dollars.

Two things to confirm on the site before you pay: that the founder addresses Backdoor surfaces are the kind you're willing to write to (it will show you the note and the address before anything sends), and that the daily cap of 10 fits the number of startups you actually want to talk to. If your list is 12 companies deep, a pass is overkill and the free sample search plus your own Gmail will do.

👉 [Start with the free tier, then pick the pass that matches your search length](https://backdoorai.app/with/cash)
