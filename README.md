# Treg pros and cons: what a lookup really costs, which routes charge for a miss, and when to skip it

Treg bills each call at the provider's own rate, adds no markup, and sells no subscription; in an independent October 2026 test, one usable mobile number worked out to 11 cents. What that price buys is a product still in early access. There is no uptime commitment, no support commitment, no published SOC 2 report or data processing agreement, and in October 2026 someone ran commands on Treg's production server without permission, after which Treg told customers to treat stored keys as exposed and reset every token.

The rest of this page is the arithmetic behind the decision: where the zero-markup claim survives a spot check, which lookup routes charge you when nothing is found, how many keyword lookups a month it takes to beat a $139 Semrush seat, and what the "4,200+ endpoints" headline is actually made of.

> **Who it fits:** agent builders and Claude Code users who want dozens of data vendors behind one key, run lookups in batches, and can retry when a provider is out of capacity.
> **How to start:** $1 of free credit once per verified account, then prepaid top-ups from $10. No subscription, no seats, 0% markup on metered calls.
> 👉 [Start with the $1 free credit on Treg](https://go.treg.to/frvps)

## What Treg actually does

Treg is a catalog of APIs for AI agents: one token and one prepaid balance in front of 4,200+ endpoints from 142 providers, on its own counts in early December 2026. You connect through an MCP server, a REST API, a CLI, a Claude Code plugin, or the `llms.txt` file, and your agent searches the catalog by task rather than by vendor.

Most endpoints are relays. Your call goes to the provider and that provider's response comes back unchanged, which is why there is no shared schema to learn and also no shared schema to rely on.

A handful of jobs work differently. Finding a work email or a phone number goes through a routed endpoint: providers are ranked by expected cost per hit, tried one at a time, and the first hit wins. The response names the provider that answered, everything tried before it, and what each attempt cost. That receipt is the most useful part of the product, and it is where the surprises show up.

## What you pay for

There are no tiers to compare, because Treg doesn't sell any. Every charge runs through one prepaid balance.

| What you pay for | Amount | Notes |
| --- | --- | --- |
| Free credit | $1 | Once per verified account |
| Prepaid balance | Top-ups from $10 | No subscription, no seats, no monthly minimum |
| Metered call | The provider's public entry price | 0% markup, written into the terms |
| Calls on your own key (BYOK) | $0 | Your key always wins and is never metered |
| Repeat answers served from storage | 10% of the price | Treg may reuse a stored answer for the same question |
| Per-call ceiling | $1 by default | Set with `X-Treg-Route-Max-Cost`; per call, not per loop |
| Provider errors, timeouts, Treg 503s | $0 | Not billed |
| Responses over 8 MiB that need settlement | $0 | Returns a 502 without charging |

Two rows in that table matter more than the rest. The 10% repeat-answer charge exists because Treg may keep an answer and serve it to other customers who ask the same question; an admin can switch that off. And an empty balance returns a 402 with a top-up link, while calls on your own keys keep working, so a drained balance doesn't take your whole agent offline.

The minimum top-up is $10, which is small enough to treat as a test budget rather than a commitment. 👉 [Open a Treg account and put the $1 credit against your own list first](https://go.treg.to/frvps)

## Price per job

Ranges below are the spread across every provider in a given route, which is wide enough that the cheap end and the expensive end are different products in practice.

| Job | Price per hit | Miss handling |
| --- | --- | --- |
| Find a work email (routed, 25 providers) | $0.000495–$0.15 | 1 of the 25 bills a miss |
| Find a phone number (routed, 15 providers) | $0.000495–$0.7488 | None bill a miss |
| Verify an email (routed, 13 providers) | $0–$0.024 | 5 of the 13 bill a miss |
| Google keyword volume (routed) | $0.00179–$0.09 | Both providers bill a miss |
| Backlinks list | $0.000179/result to $0.024/call | Per result or per call, by provider |
| Video generation | $0.28–$0.56 per success | Charged only on success |
| Hunter email finder (direct endpoint) | $0.0245/call | Matches Hunter Starter at $49 per 2,000 credits |
| Google Ads, Search Console, GA4 on your own account | Free | OAuth to your account |

## Pros: where the numbers hold up

**One token covers a catalog no single buyer would assemble.** 4,200+ endpoints across 142 providers on Treg's own pages in early December 2026, up from the 113 providers an October review recorded. Search, enrichment, SEO, social, ads, and generation sit behind the same key.

**Zero markup survives an outside check.** A reviewer compared Hunter's direct endpoint at $0.0245 per call against Hunter's own Starter plan at $49 for 2,000 credits and got a match. Prepaying through Treg cost the same as buying the entry tier yourself.

**Your own keys are never metered.** Register a team provider key and Treg uses it instead of the shared one, at $0 with the shared-key rate still shown on the receipt for comparison. If you already pay for Apollo, DataForSEO, or an Apify account, those calls are effectively free inside Treg.

**Price is visible before the call, and the ceiling is hard.** `treg catalog get <id>` shows the rate, `X-Treg-Cost-Micro` returns the actual charge in the response header, and `X-Treg-Route-Max-Cost` refuses anything above your limit before it is charged.

**Failure usually costs nothing.** Provider errors, timeouts, and Treg's own 503s settle at $0, and a miss on a per-success tool settles at $0.00. Not universal, as the next sections show, but the default direction is in your favor.

**The per-lead arithmetic holds up in a published receipt.** A 50-company run, filtered down to 20 verified deliverable leads, cost $2.33 metered, about $0.12 per usable lead. The same run without the filter spent $3.62 to keep 27 rows.

## Cons: the parts that decide whether you ship on it

### Early access is written into the contract

Treg's terms state there is no uptime commitment and no support commitment. For experiments that is honest and fine. For a nightly pipeline feeding a sales team, it means you own the fallback path, and you should build it before the first outage rather than after. The company's own published lead-list receipt shows a provider (Tomba) running out of capacity mid-run.

### Compliance paperwork doesn't exist yet

As of December 2026 there is no SOC 2 report, no ISO 27001 certificate, and no public DPA. The privacy policy has been read by more than one reviewer as self-contradictory: it says response bodies aren't stored, while answers are cached for teams. A GDPR question on Product Hunt drew no public answer on the page. If your buyer sends you a security questionnaire, this is where the deal stalls.

### The October 2026 security incident

Someone ran commands on Treg's production server without authorization. Treg's guidance to customers was to treat stored keys as exposed, and it reset every token. That is the correct response after the fact, and it also tells you what the pre-incident posture was. Any key you had registered before then should be considered burned, and anything you register now deserves a rotation schedule.

### A cached answer can be someone else's answer

Treg may store an answer and serve it to another customer asking the same question, charging 10% of the price for the repeat. An admin can disable it. For public data like a keyword volume, that's a feature. For anything client-specific, check the setting before your first production run.

### The license doesn't match the marketing

The footer says AGPL; the LICENSE file is Apache 2.0 plus added restrictions that block redistributing it as a competing hosted registry. Self-hosting and commercial internal use are allowed. It is source-available, and calling it open source will get you corrected by someone in the comments.

### The docs are catalog entries, not schemas

Each endpoint gets a catalog entry, an example call, and a link to the vendor's documentation, because what comes back is the vendor's raw JSON. Across thousands of endpoints that means thousands of response shapes for your team to model, and no guarantee that two providers in the same route return the same fields.

### Found emails are unverified by default

A found email is not a verified email. Verification is a separate routed call, and that route is one of the ones where more than a third of providers bill for a miss (5 of 13). Budget for it if the output goes anywhere near a sending domain.

## The real cost, and where the seat math breaks

Semrush lists at $139 a month. Google keyword volume through Treg runs about $0.0018 per keyword. Divide one by the other and you need roughly 77,000 keyword lookups a month before paying per call costs more than the seat.

Almost nobody runs 77,000 keyword lookups a month. A team checking 50 keywords a week is doing about 200 a month, which is $0.36 against $139. The catch is that the seat includes a UI, historical charts, competitor tracking, and reports that nobody on your team has to build, while the $0.36 buys numbers in a JSON response. If your agent is the only consumer, the per-call price wins by an order of magnitude. If a human has to look at the data, you are still buying Semrush.

Treg's own homepage comparison deserves the same scrutiny. The "$371/mo of seats to cents per call" panel adds up Semrush, Moz, Crunchbase, and Hunter seats, but in the live catalog Semrush and Crunchbase only run on your own key, and Hunter's own email find is $0.0245, not $0.004. The cheap numbers come from different providers doing a similar job. That is a legitimate way to save money. It is not a like-for-like substitution, and if your team trusts Semrush's specific index, you will keep paying for Semrush either way.

There is a second ceiling worth knowing: metered calls price at each provider's entry tier. If one provider does 90% of your volume, its own committed-use discount will beat Treg's pass-through rate.

## Which routes charge you for "not found"

This is the detail that turns a cheap test into an expensive month, and it varies by job:

- **Find a phone number:** none of the 15 providers bills a miss.
- **Find a work email:** 1 of 25 bills a miss.
- **Verify an email:** 5 of 13 bill a miss.
- **Google keyword volume:** both providers in the route bill a miss.

The published receipt shows the difference in one run: Hunter, Kitt, and LeadMagic settled every miss at $0.00, while Findymail billed all 27 calls at list rate, 7 misses included. Same job, same run, different bill.

Before a batch of any size, run 20 to 30 lookups on the $1 credit and read the receipt line by line. You will see which provider answered, how many attempts it took, and whether the misses were charged. That single receipt tells you more about your real cost per usable row than any pricing page.

## Accuracy and speed: what a 97–120 record test found

The numbers here come from one independent test run live on 17 October 2026 with Treg's default routing on a 97 to 120 record sample. It is the only reproducible test published so far, so treat it as a strong signal and not gospel.

Coverage looked good. Treg returned a mobile number for 94 of 97 people and a work email for 103 of 120. Then the review removed answers that were clearly wrong: 12 of the 94 mobile numbers were unusable (invalid, missing a country code, or a landline), and 8 of the 103 work emails were private Gmail or Outlook addresses presented as work mail. That left 85% usable mobiles against the 94% the competing waterfall returned on the same people.

Agreement with premium sources was middling. Treg's mobile numbers matched Amplemarket 72% of the time, roughly typical for the category, but matched Surfe only 69%, where most providers tested hit 77% or better. The reviewer's conclusion was that nothing in Treg's price-ranked routing pulls answers toward the more reliable sources, which is exactly what you would expect when the sort key is cost per hit.

Speed follows the same logic. The first provider usually answers in about a second. Each failed attempt adds the next provider's latency, some of it asynchronous, and lookups that fell through five or more providers averaged 47 seconds. Seven of the 120 email lookups blew past two minutes; phone lookups averaged 7.1 seconds.

That profile fits background batch jobs and enrichment runs with retries. It does not fit a form where a user is waiting for a result.

## What's inside "4,200+ endpoints"

The headline is real and also misleading, in the way that any all-in-one catalog number is. An October count of the platform pages found 1,685 endpoints of roughly 3,558 were social data, with Douyin alone at 286, followed by TikTok, Instagram, YouTube and X. SEO and AEO data accounted for 549, advertising 317, AI generation 184, e-commerce 100.

Enrichment, the category people searching for "find email" actually want, was 4 platforms and 515 endpoints, split between people and contact data at 262, company data at 239, creators at 13, and Crunchbase at 1.

Quality varies inside the long tail too. All 106 Google Tag Manager endpoints carried no verification stamp, and Google Business Profile showed as Paused. The headline counts themselves disagree across Treg's own pages: one October read found 4,000+ on the homepage, 4,041 with 116 providers on the catalog page, and 3,558 endpoints across 113 platform pages in the catalog API. Use the number as a sense of scale, not a spec.

## Who should skip Treg

- **Companies that need SOC 2 or a signed DPA before onboarding a vendor.** There is neither, and no public timeline for either.
- **Teams that push found emails straight into outbound without a verification step.** The default output is unverified, and the verification route bills some misses.
- **Anyone whose integration can't handle per-provider response shapes.** This is where a data-model layer earns its money: pipe0 returns typed fields in the same shape whichever provider answered, orders its waterfall by quality rather than price, and returned usable mobiles for 94% of people against Treg's 85% in the same test, at 14 to 18 cents per usable number against Treg's 11.
- **Scenarios where your policy rules out data processed by staff in mainland China.** Treg's LinkedIn page lists two of four people in Nanjing; hosting is on Render in Oregon, the operating entity is Superdesign Dev Pty Ltd in Australia, and the terms run under Delaware law.
- **Anyone who only needs an email finder.** Hunter starts at $34 a month billed yearly with 50 free credits a month; RocketReach starts at $19 a month billed yearly with 700M+ profiles. Both are simpler than routing through a gateway.
- **Small-volume buyers who mainly want a cheaper per-call gateway.** Monid covers 1,700+ APIs from about $0.0013 per call with a $1 credit of its own.
- **LinkedIn outreach sequences.** RouterGrowth bundles invites, messages, and cold email from $99 to $499 a month, with correspondingly higher risk to your LinkedIn account.

## FAQ

**Is Treg free?**
No. You get $1 of credit once per verified account, then you prepay, with top-ups starting at $10. Calls on your own provider keys are never metered.

**Does Treg charge for missed lookups?**
Sometimes. Phone lookups: no provider bills a miss. Email find: 1 of 25. Email verification: 5 of 13. Google keyword volume: both providers do.

**Is Treg SOC 2 compliant?**
No report is published, and there is no ISO 27001 certificate or public DPA as of December 2026. The service is described as early access in its own terms.

**How many providers does Treg have?**
Its pages said 4,200+ endpoints from 142 providers in early December 2026. Reviews from October recorded 113 to 116 providers, and the catalog API reports fewer endpoints than the homepage, so treat all of these as moving numbers.

**Can I use my own API keys?**
Yes. Your key takes priority, the call is not metered, and the receipt still shows the shared-key rate for comparison. The provider's own quotas and terms still apply to those calls.

## How to decide

Three rules cover most readers of this page.

If you want to test several vendors against your own list, spend the $1 credit first, set `X-Treg-Route-Max-Cost` per call, and read the receipt before you top up. A $10 balance buys hundreds of lookups at the cheap end of these routes.

If this is going into a production pipeline, settle the SLA and DPA question first, and rotate any key registered before October 2026. Build the fallback path now, not after the first 503.

If you already hold provider keys for the vendors you trust, register them and run through Treg unmetered. You keep the rate you negotiated and get the catalog on top.

Two things to confirm before a large top-up: whether unused prepaid credit is refundable, since the public pages don't spell that out, and whether cached answers are switched off for your team if client data is involved.

👉 [Start on Treg with the $1 credit and price one real lookup before you commit](https://go.treg.to/frvps)
