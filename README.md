# Wivy AI AWS Marketplace: Two Separate Listings, No Published Price, and the Approval Loop That Decides Whether It Fits

Wivy is the AI FinOps agent built by Wiv.ai, and it sits on AWS Marketplace as its own listing, separate from the company's main Wiv platform listing. Wiv.ai was awarded the AWS Generative AI Competency on September 25, 2025, and its solution is sold through AWS Marketplace. What neither public listing page gives you is a price: no tiers, no per-account rate, no trial length, no refund terms. Billing terms appear inside the listing itself or in a private offer negotiated through your AWS account team, so plan one extra step before you can put a number in front of your finance team.

Below is what each listing actually sells, the three AWS actions Wivy executes, how approvals and audit logging work, what the competency certifies and what it doesn't, and the questions worth asking before you click Subscribe.

> **Best fit:** FinOps, DevOps and CloudOps teams already running on AWS who have cost findings piling up but no reliable way to execute the fix and prove it later. Budget for a quote, since nothing is priced publicly.
> 👉 [Open the Wivy listing and check the current billing terms](https://wivy.ai/?ref=likk)

## What's actually on the Marketplace shelf

There are two Wiv.ai listings on AWS Marketplace, and they are not interchangeable. The main Wiv listing is described as a FinOps workspace. The Wivy listing is described as an agent that takes action. Same vendor, different entry point.

| Listing | What it emphasizes | Best fit | Pricing shown publicly | Where to go |
| --- | --- | --- | --- | --- |
| **Wiv – Your Ultimate FinOps Workspace** | Customizable recommendations, grouping by tags or accounts, business logic embedded in workflows, alert automation and approval management, evaluation through implementation | Teams building a repeatable FinOps process with ownership and case tracking | None published; shown inside the listing or via quote | [View the Wiv listing](https://wivy.ai/?ref=likk) |
| **Wivy – The FinOps Agent that takes action** | Plain-English requests converted into CLI-level AWS actions: EC2 inventory, resizing instances, unattached volumes | AWS teams that want execution rather than another report | None published; shown inside the listing or via quote | [View the Wivy listing](https://wivy.ai/?ref=likk) |
| **Wiv Air** (AI tool spend) | Visibility, budgets and enforcement for AI tools such as Cursor and Claude Code, down to individual employees, with no gateway and no agent in the request path | Companies paying for AI coding tools and needing per-team attribution | None published; confirm Marketplace availability with the vendor | [Check availability and terms](https://wivy.ai/?ref=likk) |

The vendor's site also presents Wiv for AI cost, Wiv Anomaly and FinOps automation as capabilities inside the platform, and none of them carries a published price of its own. If only one of those matters to you, name it when you ask for a quote so it lands inside the scope of the agreement rather than outside it.

## What Wivy actually executes

The Marketplace copy names three task types. Wivy retrieves EC2 inventory, resizes instances, and manages unattached volumes. It does this through CLI-level automation, and the pitch is explicitly "no code, no tickets."

That is a narrow, concrete list, which is useful. You can check it against your own backlog in about a minute. If your recurring waste sits in idle EC2 capacity and orphaned EBS volumes, the described scope covers the work. If your savings live in commitment purchases, architecture changes or storage tiering, the listing copy doesn't describe those, so ask directly rather than assuming the agent generalizes.

On the vendor's own product page, Wivy is described as understanding your tagging rules, workloads and policies, working inside Slack, and logging every action for auditability. The tagging piece matters more than it sounds. Recommendations grouped by tags or accounts are the difference between an engineer opening a ticket that says "save $4,000" and one that says "your team's QA stack in us-east-1 is oversized, here is the change."

## The approval loop is the part that decides whether it fits

Wiv.ai's platform routes human-in-the-loop approvals through Slack, Microsoft Teams and email, with the stated goal of turning cloud cost findings into "completed, auditable actions instead of dashboards and tickets."

This is where most FinOps tool evaluations actually fail. A resize in production needs a named approver, a timestamp, and a record you can hand to an auditor six months later. If your approval chain runs through ServiceNow and nothing else, ask whether email and Teams coverage is enough for your governance model. The vendor's own documentation also lists Jira, ServiceNow and webhooks among workflow destinations, which is worth confirming in writing for your specific setup.

The technical foundation is public: Wiv.ai is built on AWS and uses foundation models through Amazon Bedrock, and the platform "can execute autonomously where appropriate, while keeping humans in the loop when timing, governance, or business context require it." That sentence is the honest version of how these agents work in practice. Full autonomy on every action is not what any serious team wants on a production account.

👉 [See how Wivy's approvals and audit trail are described on the listing](https://wivy.ai/?ref=likk)

## Wiv or Wivy: pick by the problem you have

The Wiv listing reads like a process product. Its emphasis is on refining recommendations to match your business context, grouping them intelligently by tags or accounts, embedding your own business logic into workflows, and carrying a finding from evaluation through to implementation. Alert automation and approval management are named as part of that.

The Wivy listing reads like an execution product. The language is about turning plain-English requests into CLI-level actions, aimed at AWS teams.

A practical test: if your complaint is "we get four hundred recommendations a month and nothing ever happens," the Wivy listing is closer to your problem. If your complaint is "our FinOps process lives in spreadsheets, Slack threads and one person's memory," the Wiv platform listing is closer. In practice you may end up wanting both, which is a scoping conversation rather than a self-serve purchase.

One thing to watch: search results around this product surface a third, similarly named entry alongside the two listings above. The relationship between the entries isn't explained anywhere public. Before you subscribe, confirm on the procurement page that the seller is Wiv.ai and that the delivery method matches what you expect.

## What the AWS Generative AI Competency is worth to a buyer

Wiv.ai announced the competency on September 25, 2025, from New York, through PR Newswire and its own press page. AWS defines the designation as recognizing partners with technical proficiency and customer success in building generative AI solutions using services such as Amazon Bedrock, Amazon SageMaker and Amazon EC2.

Two things that tells you. AWS reviewed the technical build against named services, and the company had to show customer success, not just a working demo. It tells you nothing about price, contract length, or whether the tool handles your account structure. Treat it as a filter that removes some risk, not as a substitute for a pilot.

Roni Karp, CEO and co-founder, put the positioning this way: "Anyone can spin up a GenAI product. Building one that truly works at scale and is enterprise-ready is something else entirely." The company was founded by Roni and Gil, who previously led Pileus through its acquisition by Anodot.

## Pricing: nothing public, and what to ask instead

No page I could reach publishes a plan name, a price, a currency, a billing period, a trial length or a refund policy for Wiv or Wivy. Neither Marketplace listing shows a rate on its public product page.

Two mechanical points are worth knowing. AWS Marketplace SaaS products are billed through your AWS account, which is the main administrative reason teams buy tools this way: the charge lands on an invoice you already process. And AWS Marketplace does host free trials for some SaaS products, marked with a Free trial badge on the procurement page and with the trial length and post-trial pricing shown before you subscribe. Look for that badge rather than assuming a trial exists, and read what happens at conversion, because trial types differ: some convert automatically to paid, some simply expire.

If you need a number before an internal conversation, a private offer through your AWS account team is the standard route for Marketplace software with custom pricing. Come with your account count, monthly cloud spend and the number of people who'd need approval rights; those are the variables that usually drive the quote.

👉 [Start from the Wivy listing to see what billing detail is exposed](https://wivy.ai/?ref=likk)

## Who this fits, and who should skip it

It fits organizations that already have cost visibility sorted. You're on AWS, you have Cost Explorer or a CUR pipeline, you run a FinOps cadence, and the bottleneck is execution and record-keeping. Managed service providers are a specific fit: the vendor describes repeatable customer-specific workflows, approvals, multi-tenant portfolio visibility and outcome reporting, which is the shape of an MSP's actual problem.

It does not fit three groups. Teams that only want a better dashboard should not buy an execution platform. Buyers who need public list pricing to shortlist before talking to anyone will find this frustrating, and that's a fair reason to look elsewhere first. And teams running significant Azure or Google Cloud workloads should ask a direct question before assuming parity: the Wiv platform is described as connecting to all three clouds, but Wivy's Marketplace copy is written for AWS teams and names AWS services specifically.

Worth noting on the reference side: the vendor lists Check Point, Scality, Cyera, CloudZone, CommIT and MidLink Cloud as case studies. Those are names on a page, not published outcome figures.

## One confusion worth clearing up

There is an unrelated product also called Wivy: an AI video, image and audio generation tool run by a different company, Cinnamon Technology Limited, sold on its own subscription and pay-as-you-go pricing. It has no connection to Wiv.ai's FinOps agent. If your research turns up per-month creator plans, you've found the other Wivy.

## FAQ

**Is Wivy free?**
No free tier is published anywhere I could verify, on the site or on the Marketplace listings. If a trial exists, AWS Marketplace shows it as a badge with the duration and post-trial price on the procurement page before you subscribe.

**What's the difference between Wiv and Wivy?**
Wiv is the platform: workflow engine, case management, approvals, dashboards, multi-tenant visibility. Wivy is the agent inside that story, aimed at turning a plain-English request into an AWS action. They're sold as two separate Marketplace listings.

**Does Wivy only work with AWS?**
The listing copy is AWS-specific, naming EC2 inventory, instance resizing and unattached volumes with CLI-level automation. The broader Wiv platform is described as connecting to AWS, Azure and Google Cloud. Confirm multi-cloud depth in writing if Azure or GCP matters to you.

**Do I need to write code?**
No. The listing states "no code, no tickets," and execution happens through CLI-level automation the agent runs on your behalf. You will still need to decide who holds the AWS permissions it acts with, which isn't documented publicly.

**Does it replace our dashboards?**
No. It's positioned against dashboards and tickets, as the layer that produces completed, auditable actions. You still need a source of cost truth feeding it.

## Before you subscribe

Match the listing to the problem: findings without execution points to the Wivy listing; process sprawl points to the Wiv platform listing; AI coding tool spend points to Wiv Air.

Then confirm four things inside the procurement page or with the vendor: the contract type and billing terms, since nothing is public; whether approvals reach the Slack or Teams workspace your team actually uses; which AWS permissions and cross-account access Wivy requires, because that determines your security review timeline; and whether the specific modules you care about are in scope of the quote rather than assumed to be included.

If a public price tag is a hard requirement before you'll take a meeting, this listing won't give you one. If you already know the execution gap is your problem, the listing is worth opening.

👉 [Open the Wivy AWS Marketplace listing and verify price and terms before you commit](https://wivy.ai/?ref=likk)
