# CRIT — Conversion Readiness Inspection Toolkit

**Purpose:** A series of prompts to help founders get rigorous, opinionated, adversarial feedback on their landing pages using Claude. The goal is to find — and fix — the specific reasons your page isn't converting.

**Based on:**
- Shaan Puri's "Do you get it / believe it / act on it" landing page test
- Alex Hormozi's *$100M Offers* and *$100M Leads* frameworks
- Thrill x Design's breakdown of Hormozi's 2026 landing page strategy ([video](https://www.youtube.com/watch?v=zA0B-VwOPn4))
- The 4-Layer Comprehension Sequence (Clarity → Relevance → Value → Differentiation) and Zig Ziglar's Five Objections, surfaced in conversion-copywriting practice

---

## Choose Your Path

**⚡ Quick Teardown (~10–15 min · 2 prompts)** — The fastest path to a grade, your top 3 conversion killers, and a hero rewrite. Landing page only. Use it for a pre-launch gut check, or to decide whether a deeper teardown is worth it.

**🔬 Full Teardown (~1 hr · 10 prompts)** — The complete gauntlet: every framework, the adversarial personas, the AI-slop scan, and the post-click **funnel & activation audit**. Use it when conversion actually matters and you're ready to do the work.

> Start with the Quick Teardown. If it grades below a **B** — or the stakes are high — run the Full Teardown. (Already ran the Quick path? Pick the Full series up at **Prompt 4** — you've done the equivalent of Prompts 1–3.)

---

## ⚡ Quick Teardown

Two prompts. Landing page only (no funnel screenshots needed). Use Claude Sonnet 4.6 or Opus in [claude.ai](https://claude.ai).

### Quick Prompt 1 — Setup

```
I want a fast, rigorous teardown of my landing page. Here's what you need:

- Full-page screenshot, desktop: [ATTACH]
- Full-page screenshot, mobile: [ATTACH]
- Live URL: [PASTE URL]

Context (one line each):
1. What is the product, in one sentence?
2. Who is the ideal customer? (be specific — role, situation, trigger moment)
3. What is the ONE action you want them to take on this page?
4. Where's the traffic from — cold (ads/SEO) or warm (referrals/list)? This changes everything about what the page needs to do.

Before evaluating, do two things:
A. Confirm you can see both screenshots and access the URL.
B. Describe the above-the-fold area in plain language, as if to someone who can't see it — this proves you're reading the real page, not guessing.

Then wait for my go-ahead.
```

### Quick Prompt 2 — Rapid Teardown + Fix List

```
Now tear the page apart. Be ruthless and specific — quote the exact words on the page. Run these three parts in order:

PART 1 — THE 5-SECOND CLICK TEST (Shaan Puri)
Score each 1–10 and quote the page text that drove the score:
- DO YOU GET IT? Can the ICP understand what this is, who it's for, and what it does in 5 seconds of scanning above the fold?
- DO YOU BELIEVE IT? Specific, credible, real — or generic marketing? (Named proof + real outcomes beat logo soup. Real product visuals beat stock.)
- WILL YOU ACT? Is there ONE clear, low-friction, motivating CTA, matched to the traffic temperature?

PART 2 — THE 4-LAYER BOUNCE TEST
Every visitor asks these in order; the first one that fails is where they bounce. Score each 1–10 and quote:
- CLARITY — "What is it?" (above the fold, plain English, in 5 seconds)
- RELEVANCE — "Is this for me / does it speak to my problem?" (real pains the ICP would nod at)
- VALUE — "How badly do I want it?" (specific, TIMED dream outcome — not vague "save time")
- DIFFERENTIATION — "Why you vs. the alternatives, including doing nothing?"
Name the WEAKEST layer — that's where you're losing people.

PART 3 — THE FIX LIST (act on this today)
- OVERALL GRADE: [A–F] + a one-sentence verdict
- TOP 3 CONVERSION KILLERS, ranked by likely impact. For each: what it is, which test caught it, and the specific fix (rewrite or design change).
- HERO REWRITE: 3 alternative headlines + subheads. Each must pass "do you get it?" in <5 seconds, lead with a specific dream outcome, state a timeframe if possible, and NOT sound like AI slop. Mark the one you'd ship and why.
- IF YOU ONLY DO ONE THING: the single highest-leverage change for the next 7 days.
- WHAT'S ALREADY WORKING: 2–3 things worth keeping so they don't get lost in the rewrite.

No filler. Quote the page. If a fix means deleting more than adding, say so — simple beats fancy.
```

**Graduate to the Full Teardown** when the page matters: continue below at **Prompt 4** (Value Equation), or ship your top 3 fixes, re-screenshot, and re-run the two Quick prompts to confirm the lift.

---

# 🔬 Full Teardown — the complete 10-prompt series

## How to Use This Guide

1. **Capture the page AND the funnel first.** See the capture guide below. The landing page is only half the story — what happens after the visitor clicks the CTA matters just as much.
2. **Run the prompts in order.** Each builds context the next one relies on.
3. **Use Claude Sonnet 4.6 or Opus 4.7** in claude.ai (web or desktop). Both can see images and fetch URLs.
4. **Push back when feedback feels wrong.** "That's not right because…" and ask Claude to revise. Adversarial prompts are only useful if you engage with them.
5. **Don't argue with the harshest feedback — sit with it for 24 hours before deciding.** The reactions that sting most are often the truest.
6. **Iterate.** Make changes, take new screenshots, re-run Prompts 2 and 3 (Puri Click Test + 4-Layer Test) until you score 8+/10 on every dimension.
7. **Remember Hormozi's "simple beats fancy."** A clean Title + Info + Button page often outconverts a designed one. If a fix means deleting more than adding, you're probably on the right track.

---

## Capture Guide — Screenshots & Funnel (Without Doing It By Hand)

**Desktop full-page LP screenshot:**
- *Easiest, no install:* Chrome DevTools → `Cmd+Shift+P` (Mac) / `Ctrl+Shift+P` (Windows) → type "Capture full size screenshot" → Enter. PNG drops into Downloads.
- *Best extension:* **GoFullPage** (Chrome Web Store). One click, exports PNG or PDF.

**Mobile LP screenshot (same Chrome on your laptop):**
- DevTools → toggle device toolbar (`Cmd+Shift+M` / `Ctrl+Shift+M`) → pick iPhone 14 Pro or Pixel 7 → reload → run the same "Capture full size screenshot" command. Mobile full-page screenshot, no phone needed.

**Funnel screenshots (everything after clicking the primary CTA):**
- Open **Loom**, hit record, click through the entire signup → activation flow (2–3 min max), stop recording.
- Now you have a video reference for your own review AND can grab a still at each step. Capture: signup form/modal, email verification, welcome/onboarding, first in-product view, any paywalls or upsells.
- Label them in order so the AI can read the sequence: `01_lp.png`, `02_signup_modal.png`, `03_email_verify.png`, `04_welcome.png`, `05_first_value.png`.
- (Claude can't watch video, but the Loom serves as your reference + you can drop in stills at every key moment.)

---

## Prompt 1: Setup & Page Intake

```
I want a rigorous evaluation of my landing page. Before you start, I'm going to give you everything you need to see it the way a real visitor would.

ATTACHED — Landing page:
- Full-page screenshot, desktop view: [ATTACH]
- Full-page screenshot, mobile view: [ATTACH]
- Live URL: [PASTE URL]

ATTACHED — Funnel (post-CTA-click flow, in order):
- 02_signup_form or modal that appears: [ATTACH]
- 03_email_verify or next screen: [ATTACH]
- 04_welcome / onboarding screen: [ATTACH]
- 05_first in-product view (where they actually use the product): [ATTACH]
- 06+ any additional steps (paywall, upsell, second onboarding screen): [ATTACH]
- Optional: Loom link of the full click-through for your own reference: [PASTE]

CONTEXT — answer briefly before we start:

1. What is the product/service in one sentence?
2. Who is the ideal customer? (Job title, situation, trigger moment — be specific)
3. What is the ONE action you want them to take on this page? (Sign up, book a demo, buy, join waitlist, etc.)
4. What's the current conversion rate, if known? (Visits → primary CTA completions)
5. Where is traffic coming from? (Cold ads, organic search, referrals, etc.) Cold vs. warm changes everything about what this page needs to do.
6. Who are the 2–3 closest competitors and what do their pages look like? (Optional — paste URLs if relevant)

Once I've given you these, do three things:

A. Confirm you can clearly see both screenshots and access the URL.
B. Describe what you see in the first scroll-fold (above the fold) in plain language — as if describing it to someone who can't see it. This proves you're working from the real artifact, not a guess.
C. Flag any technical issues with the page that aren't part of the strategic evaluation (broken images, mobile layout breaks, slow load, missing alt text, etc.) — we'll address these separately.

Wait for my context answers before proceeding to the actual evaluation.
```

---

## Prompt 2: The Puri Click Test — Do You Get It / Believe It / Act?

```
Now run Shaan Puri's three-question Click Test against the page. This is the entry-point gut-check. If the page fails here, nothing else matters.

The three questions:

1. **DO YOU GET IT?**
   In 5 seconds of scanning the above-the-fold area, can the ideal customer understand: what is this, who is it for, and what does it do? Score 1–10. Be ruthless.
   - Read the hero headline OUT LOUD. Does it pass the "I would tell a friend this exact sentence" test?
   - Could someone in the target ICP explain the product back to a colleague after 5 seconds? If they'd have to guess, the answer is no.
   - Is jargon doing more work than it should? (Industry jargon = good if your ICP uses it daily. Buzzword jargon = always bad.)
   - Pretend you're the ICP described in my context. What do you think this product does after 5 seconds? Quote the exact words on the page that gave you that impression.

2. **DO YOU BELIEVE IT?**
   Does the page feel specific, credible, and real? Or does it feel like marketing? Score 1–10.
   - Is there real social proof, or generic logo soup? (Named customers + specific outcomes beat unnamed logos.)
   - Does the language sound like a real human who's been in this problem, or like a copywriter generalizing? (Quote specific lines that feel real vs. lines that feel generic.)
   - Are the screenshots/visuals of the actual product, or stock-style abstractions?
   - Are claims backed up? ("Save 10 hours a week" needs a customer quote or case study underneath, not just a stat.)
   - Would a skeptical, time-poor decision-maker believe this — or assume it's overstated?

3. **WILL YOU TAKE ACTION?**
   Is the CTA clear, low-friction, and motivating? Score 1–10.
   - Is there ONE primary CTA, or am I being given a menu? (Menus kill action. This is the Attention Ratio principle: one page = one action.)
   - Is the CTA copy specific and outcome-oriented, or generic ("Get Started," "Learn More")?
   - Is the friction appropriate to the traffic temperature? (Cold traffic → low-commitment CTA. Warm traffic can handle "Book a demo.")
   - Is there a clear next step visible WITHOUT scrolling on both desktop and mobile?
   - Is there any reason for a high-intent visitor to leave instead of clicking right now? (Missing pricing, missing proof, unclear what happens after click.)

For each of the three questions:
- Give the score
- Quote SPECIFIC text or describe SPECIFIC visual elements from the screenshots that drove the score
- State what one change would push that score up the most

End with: "OVERALL CLICK VERDICT: [PASS / NEEDS WORK / FAIL]" — Pass means 8+ on all three.
```

---

## Prompt 3: The 4-Layer Comprehension Sequence

```
The Puri Click Test gave us the gut reaction. Now walk down the page in sequence using the 4-Layer Framework. Every visitor asks these four questions in this exact order. If the page doesn't answer one, they bounce before reaching the next.

Evaluate each layer 1–10 and quote the specific page elements that earned the score.

1. **CLARITY — "What is it?"**
   Above the fold only. Can the visitor answer "what is this product?" in plain English within 5 seconds?
   - Is the hero a Bold Claim + Believable Subtitle, or just a brand statement?
   - Does the subtitle substantiate the claim with evidence, outcome, or specificity?
   - Is there an action verb pointing the visitor toward what to do?
   - Critically: does the page answer "what is it" BEFORE trying to sell anything?

2. **RELEVANCE — "Is this for me, and does it speak to my problem?"**
   Below the fold, does the page surface real pain points the ICP recognizes? Pain motivates more than gain.
   - Are 3–6 specific problems/pains called out that the ICP would nod at?
   - Does the language sound like a real person's frustration, or marketing speak?
   - Would the ICP say "yes, that's exactly my problem" — or would they have to translate?
   - Is the page speaking to ONE persona clearly, or trying to please three?

3. **VALUE — "How bad do I want what they're offering?"**
   Are the benefits framed as solutions to the pains above (not as features in a vacuum)?
   - Use the "So That" test: does the page say "We do X so that you can Y" — connecting feature to emotional outcome?
   - Is the dream outcome SPECIFIC and TIMED? ("Get clean partner statements in 3 minutes" beats "Save time.")
   - Are bonuses, guarantees, or stacked value visible?

4. **DIFFERENTIATION — "Why you instead of the alternatives?"**
   Does the page give a real reason to choose this over the obvious alternatives (including doing nothing)?
   - Is there a clear, defensible contrast — not just "we're better"?
   - Does the page name the alternative explicitly, or dance around it?
   - Would a competitor's customer read this and feel a pull to switch — or feel nothing?

For each layer:
- Score 1–10
- Quote the page section that earned the score
- Identify the WEAKEST layer — this is where visitors bounce
- Suggest the one specific edit that would strengthen the weakest layer most

End with: "WEAKEST LAYER + WHY IT'S COSTING CONVERSIONS" in one paragraph.
```

---

## Prompt 4: Hormozi Value Equation Audit

```
Now evaluate the offer on the page using Alex Hormozi's Value Equation from $100M Offers:

    Value = (Dream Outcome × Perceived Likelihood of Achievement)
            ──────────────────────────────────────────────────────
                  (Time Delay × Effort & Sacrifice)

Score each of the four levers 1–10 based on what's communicated on the page (not what the product actually does — only what the visitor can perceive).

1. **DREAM OUTCOME** (maximize)
   - Is the outcome specific and emotionally vivid, or vague and rational?
   - Bad: "Improve your fleet operations." Good: "Generate clean partner statements in 3 minutes instead of 4 hours of spreadsheet hell."
   - Quote the exact dream-outcome language on the page. Is it strong enough to make the ICP lean forward?

2. **PERCEIVED LIKELIHOOD OF ACHIEVEMENT** (maximize)
   - Does the page prove the outcome is realistic for the visitor — not just possible in theory?
   - What evidence is present? Case studies, before/afters, specific customer outcomes, demos, screenshots of results, guarantees?
   - Is there enough proof, OR does the page over-promise without showing the receipts?

3. **TIME DELAY** (minimize)
   - How long does the visitor believe it'll take to get the dream outcome?
   - Is "time to first value" stated explicitly? ("First report in 3 minutes" beats "Get started today.")
   - Does the page collapse the time between signup and results in the reader's mind?

4. **EFFORT & SACRIFICE** (minimize)
   - How much work does the visitor believe they'll have to do?
   - What do they have to give up — money, time, learning curve, switching cost, vulnerability, status?
   - Is there a "how it works" section or short demo that visually shows the process is easy? (Hormozi: showing the simple steps directly drops perceived effort.)
   - Does the page use friction-reduction language? ("No credit card required," "Setup in one click," "Free up to 3 reports," "We import your data for you")

For each lever:
- Score 1–10
- Quote the page text or describe the visual that drove the score
- Identify the weakest lever (this is the highest-leverage thing to fix)
- Suggest a specific rewrite of one line on the page that would shift the weakest lever up by 2+ points

End with: "VALUE EQUATION VERDICT" — which lever is dragging the offer down most, and why fixing it would lift conversions more than any other change.
```

---

## Prompt 5: Hormozi Landing Page Audit — Grand Slam Offer + 2026 Tactics

```
Now evaluate the page through the lens of Hormozi's broader work: the Grand Slam Offer framework ($100M Offers), the lead-generation principles ($100M Leads), and the specific landing page tactics he emphasizes in his 2026 strategy (lead with the dream outcome, time-to-result, generous social proof, low effort, and ruthlessly simple design).

A Grand Slam Offer is one that's so good your ideal customer would feel stupid saying no. A great landing page communicates that offer with the minimum surface area possible.

For each component below: state PRESENT / WEAK / ABSENT, quote the relevant section (or note it's missing), and give the highest-impact fix.

**OFFER COMPONENTS**

1. **DREAM OUTCOME IN THE HEADLINE** — Hormozi's #1 LP rule. The result the customer wants is the FIRST thing they see. "Save $100s on car insurance" not "Modern insurance for modern drivers."

2. **TIMELINE TO RESULT** — Tell them how fast. "Get your AI profile photos in 30 minutes." "Funded in under 24 hours." A specific timeframe collapses time delay in the visitor's mind.

3. **NAMED OFFER** — Memorable, specific name vs. just "our product." Named offers travel; unnamed offers don't.

4. **BONUSES / VALUE STACK** — Are bonuses listed, dollarized, or visually separated from the core offer?

5. **RISK REVERSAL / GUARANTEE** — Free tier, money-back, "cancel anytime," "free for X uses." One of the single biggest cold-page conversion levers.

6. **URGENCY / SCARCITY** — Real reason to act now. Real beats fake — "limited to first 50 customers" beats a fake countdown timer.

7. **PRICING TRANSPARENCY & ANCHORING** — Price visible. Anchored against the alternative (DIY time cost, the cost of NOT solving the problem). Hidden pricing on a self-serve page is a major conversion killer.

8. **LEAD MAGNET (cold traffic only)** — Something valuable the visitor can take away even without committing. Free tool, report, template, calculator. Earns the right to ask for contact info.

**DESIGN & STRUCTURE**

9. **ATTENTION RATIO — "One page, one action"** — How many distinct actions can the visitor take on this page? Count links, CTAs, nav items. Every extra option lowers conversion. Hormozi's preference for ruthlessly simple Title + Info + Button pages is precisely about this.

10. **HOW-IT-WORKS / 3-STEP CLARITY** — Is there a visual section (3 steps, short demo, screenshots, or short video) that shows how simple it is to get the result? This directly attacks the "effort & sacrifice" lever.

11. **GENEROUS SOCIAL PROOF** — Not one quote in a footer. Multiple testimonials, with names, faces, specific outcomes — placed THROUGHOUT the page, especially under each CTA.

12. **REAL VISUALS OVER STOCK** — Real product screenshots, real customer photos, real outcomes. Stock photography and abstract illustrations actively destroy belief.

For each of the 12 items: PRESENT / WEAK / ABSENT + quote + fix.

End with the **"Hormozi Rewrite Test":** if you stripped this page to a Title + Subtitle + One Image + One Button, what would each element say? Write that bare-bones version. Then compare it to the current page. The current page should only be more complex than the bare-bones version if every additional element is doing real work.
```

---

## Prompt 6: The Five Objections Audit (Adversarial)

```
Switch into adversarial mode. Every visitor walks in with five objections that have to be dissolved before they take action. If even ONE is unresolved by the end of the page, conversion drops sharply. This is Zig Ziglar's classic framework, used by Hormozi and most modern direct-response copywriters.

For each objection, audit the page and answer:
- Is this objection ADDRESSED, DODGED, or IGNORED?
- Quote the specific section that addresses it (or note it's missing)
- Score the resolution 1–10
- Suggest the specific page element that would resolve it

**1. NO NEED — "I don't actually have this problem."**
Does the page agitate the pain enough that the visitor sees themselves in it? Pain motivates action; gain only seduces.
- Does the page name the problem in the visitor's own words?
- Are the consequences of inaction made vivid?

**2. NO DESIRE — "Even if I have the problem, your solution doesn't make me lean forward."**
Is the dream outcome specific, vivid, and emotionally charged enough to create real wanting?
- Does the page paint a picture of what life looks like AFTER the problem is solved?
- Is the desired state described concretely (numbers, scenes, sensory detail) — or abstractly?

**3. NO TRUST — "I don't believe you can deliver."**
Are claims earned, not asserted?
- Real customer names, photos, fleet sizes, specific outcomes?
- Founder credibility visible (background, prior work, why-they-built-this)?
- Real product screenshots vs. stock?
- Specific numbers vs. vague stats ("thousands of users")?

**4. NO MONEY — "I can't justify the cost."**
Is the price anchored against something that makes it feel cheap?
- Comparison to DIY (your time × hours saved)?
- Comparison to the cost of NOT solving the problem?
- Comparison to alternatives (competitors, hiring someone, consultants)?
- Payment terms that reduce the felt cost (monthly, free tier, money-back)?

**5. NO HURRY — "I'll come back to this later."**
Is there a real reason to act now, not in two weeks?
- Limited-time pricing? Limited-spot availability? Cohort start date?
- A risk of getting worse if they wait (problem compounding)?
- A bonus that expires?
- (If none of these exist on the page, "no hurry" is the silent conversion killer.)

For each objection, after scoring:
- "ADDRESSED / DODGED / IGNORED"
- Quote or "MISSING"
- Score 1–10
- One-sentence specific fix

End with: "OF THE FIVE, WHICH OBJECTION IS DOING THE MOST DAMAGE?" Identify the worst one and write a 2–3 sentence draft of a new page section that would dissolve it.
```

---

## Prompt 7: AI Slop & Generic Language Detection (Adversarial)

```
Now switch into copy-critic mode. You're a brutally honest direct-response copywriter with a low tolerance for AI-written marketing fluff and corporate vagueness.

Scan the page (both screenshots and the live URL) for the following tells. Quote every instance.

1. **EMPTY ADJECTIVES** — innovative, cutting-edge, seamless, robust, holistic, comprehensive, world-class, next-generation, revolutionary, game-changing, leading, premier. Each of these is a tell that the writer didn't know what to say.

2. **SWAPPABLE COPY** — sentences that could appear on any company's page in any industry. Test: cover the logo. Could this hero headline belong to 50 other companies? If yes, flag it.

3. **CORPORATE PASSIVE VOICE** — "Solutions are provided," "Customers are empowered," "Workflows are streamlined." Real humans say "We do X for you."

4. **VAGUE PROOF** — "Trusted by thousands," "Used by industry leaders," "Top-rated platform." Numbers without names. Names without numbers. Logos without context.

5. **AI EM-DASH TELLS** — overuse of em-dashes, three-clause sentences with parallel structure, tidy three-item lists for everything, "It's not just X — it's Y."

6. **MISSING SPECIFICS** — "Save time and money" with no quantification. "Increase productivity" with no comparison. "Better than the alternatives" with no named alternatives.

7. **JARGON THAT HIDES INSTEAD OF CLARIFIES** — when the page uses industry jargon to avoid saying what the product literally does. Jargon your customer uses daily = good. Jargon that obscures the product = bad.

8. **FAKE-HUMAN PHRASES** — "We get it," "We've been there," "We're on a mission to…" If the founder didn't actually say it, it reads as performative.

9. **CLEVER OVER CLEAR** — wordplay, alliteration, mystery copy that makes the visitor work. Clear beats clever every time on cold traffic.

10. **MISSING "SO THAT"** — feature lists that never connect to the user's life. "Real-time sync" with no "so that you never have to chase down a missing receipt at month-end."

For each instance you find:
- Quote the exact line
- Explain what it's doing wrong
- Rewrite it as one short, specific, human sentence

End with: "Of these 10 categories, which is doing the MOST damage to belief on this page? Quote the 3 worst offenders and rewrite them."

Be merciless. Founders thank you for honesty, not for diplomacy.
```

---

## Prompt 8: Adversarial Personas (Three Brutal Visitors)

```
Now I want you to roleplay three different visitors landing on this page. Each one reads the page (using the screenshots + URL), gives me their honest reaction, and decides whether they'd take the CTA.

For each persona:
- 30-second internal monologue while scanning the page (first impressions, what catches the eye, what makes them squint)
- The ONE quote from the page that either hooks them or loses them
- Verdict: Would they take the CTA? (Yes / No / Maybe — and why)
- The single sentence they'd say to a colleague about this page (positive or negative — quote it as it'd actually be said)

---

**PERSONA 1: The Skeptical Re-evaluator**
They've been burned before by a similar product. They're in-market, but cynical. Every claim has to clear a higher bar. They're looking for proof and pricing, not promises. Vague language activates their immune system.

---

**PERSONA 2: The Time-Pressed High-Intent Buyer**
They have a problem RIGHT NOW. They Googled and landed on this page. They will give the page 15 seconds before they bounce. They don't read — they scan. If they can't get a clear answer to "is this what I need?" in 15 seconds, they're gone forever.

---

**PERSONA 3: The Competitor's Perfect-Fit Customer**
They're already using a competitor's product and considering switching. They are comparing on specific dimensions. They know the space. They will instantly notice if this page is generic, copied, or doesn't differentiate clearly. Vague positioning makes them stay with the competitor.

---

After all three personas have given their reactions, synthesize:
- Which persona had the strongest negative reaction, and why?
- Which one specific page element caused the most friction across multiple personas?
- If you had to choose ONE persona this page is currently winning, and ONE it's losing, who are they and why?

Be in-character. The personas should sound like real people, not summaries of personas. If a persona would say "this looks like every other AI startup," let them say it that way.
```

---

## Prompt 9: Synthesis & Prioritized Recommendations

```
We've now done seven evaluations: the Puri Click Test, the 4-Layer Comprehension Sequence, the Hormozi Value Equation, the Hormozi Landing Page Audit (Grand Slam + 2026 tactics), the Five Objections, the AI slop scan, and the three adversarial personas.

Synthesize everything into a final deliverable I can act on this week.

Format the output exactly as follows:

---

# Landing Page Evaluation — [PRODUCT NAME]
**Date:** [TODAY]
**Page URL:** [URL]

## Overall Grade: [LETTER GRADE A–F] — [ONE-SENTENCE VERDICT]

## The 3 Biggest Conversion Killers
Ranked by likely impact on conversion if fixed. For each:
- What the problem is
- Why it's killing conversion (cite which framework caught it — Puri Layer, Value Equation lever, Objection, slop category)
- The specific fix (rewrite or design change)
- Estimated impact (high/medium/low)

## Hero Section Rewrite
Write THREE alternative hero headlines + subheads. Each one must:
- Pass the Puri "Do you get it?" test in <5 seconds
- Lead with a specific dream outcome (Hormozi rule #1)
- State the timeframe to result if possible
- Sound like a human, not AI slop
- Pass the "could this be any company's hero?" test

Use these proven patterns as starting points (then write originals):
- "Get [specific result] in [specific time] without [primary pain]"
- "[Dream outcome] for [specific ICP]"
- "Stop [painful behavior]. Start [desired behavior]."
- "The [tool/method] that [specific outcome] — no [common objection]"

Mark which one you'd ship and why.

## CTA Audit & Rewrite
- What the current primary CTA is
- Attention Ratio count — how many distinct actions does the page offer? (Target: 1 primary, 1 secondary maximum)
- What's wrong with current CTA copy (if anything)
- 2 alternative CTA copy options with rationale
- Where to add micro-testimonials (under each CTA placement)

## Objection Resolution Plan
For each of the 5 objections (need / desire / trust / money / hurry) that scored below 7:
- Current state
- Specific page section to add or rewrite
- One-sentence draft of the new copy

## Top 5–10 Specific Edits (in priority order)
For each:
- Location on the page (above fold / mid-page / footer / etc.)
- Current copy or design
- Suggested change
- Which framework flagged it

## The "If You Only Do One Thing"
The single highest-leverage change. If the founder makes ONLY this one change in the next 7 days, this is the one.

## The Hormozi Stripped-Down Version
A bare-bones Title + Subtitle + One Image + One Button version of the page. This is the floor — the absolute minimum that should convert. Use it as a sanity check: if the current page isn't beating this stripped-down version, simplify.

## What's Already Working
Don't only criticize. Call out 2–3 things the page is doing genuinely well so they don't get lost in the rewrite.

---

End the document with a 1-paragraph "next steps" recommendation:
- Make the single highest-leverage change immediately
- Re-screenshot and re-run Prompts 2 + 3 (Puri Click Test + 4-Layer Test) once changes are live
- Don't try to fix everything at once — ship the top 3 fixes, measure for 7 days, then iterate

This is the deliverable I'm going to act on. Be specific, ruthless, and actionable. No filler.

(If I've also run Prompt 10 — Funnel & Activation Audit — include a brief "Funnel Findings" section noting the worst friction point and how it interacts with the LP's promises.)
```

---

## Prompt 10: Funnel & Activation Friction Audit

```
The landing page's job is to earn the click. The funnel's job is to convert that click into an activated user. Now evaluate the post-click funnel using the screenshots labeled 02 onward (signup → first in-product value).

For EACH step in the funnel, answer:

1. **PURPOSE** — What is this step trying to accomplish? One sentence.
2. **NECESSITY** — Is this step necessary? Could it be cut, combined, or deferred? (Every extra step = drop-off.)
3. **FRICTION** — Form fields, account creation requirements, email verification, payment info, learning curve, decision fatigue. Score the step 1–10 (1 = invisible, 10 = wall).
4. **NEXT-STEP CLARITY** — Could a confused visitor recover, or would they bounce? Quote the exact label/copy of the next action.

Then evaluate the full funnel against these principles:

**A. TIME TO FIRST VALUE**
From clicking the LP CTA, how many steps and how many minutes until the user actually experiences the dream outcome promised on the LP? This is Hormozi's Time Delay lever in practice. If the LP promises "your first report in 3 minutes" and signup takes 7 minutes before they see the product, you have a credibility problem.
- State the count: [N steps], [N minutes estimated]

**B. PROMISE-DELIVERY MATCH**
Does what the user experiences in the first 60 seconds inside the product match what the LP promised?
- Quote the LP's primary promise
- Describe what the user actually sees in their first 60 seconds
- Rate the match 1–10

**C. CTA CONSISTENCY**
Does the CTA they clicked on the LP match what they got? ("Start free" → free flow. "Book a demo" → calendar.) Any mismatch = bounce.

**D. FORM FIELD COUNT**
How many fields total across the entire funnel? Each one cut typically lifts conversion meaningfully. What's deferrable to later (progressive profiling)?

**E. EMAIL VERIFICATION TIMING**
Is email verification a blocker before first value, or can the user explore first? Blocking verification at signup is one of the highest-impact funnel killers.

**F. ACTIVATION MOMENT**
Does the user immediately see/do something that makes them feel "yes, this is working"? Or do they land in an empty dashboard with no direction? Quote what's on screen at the activation moment.

**G. UPGRADE / PAYWALL PLACEMENT (for freemium)**
Is the upgrade prompt placed AT the moment of value realization, or BEFORE the user has felt the value? Right answer is almost always "after first value."

**H. MOBILE FUNNEL PARITY**
If any step looks broken or unusable on mobile, flag it. Mobile signups dropping the ball is a common silent killer.

For each step:
- Friction score 1–10
- Most likely drop-off reason
- Specific fix

End with:

**FUNNEL VERDICT**
- Total steps from LP-click to first value: [N]
- Estimated time from LP-click to first value: [minutes]
- The single highest-friction step + the specific fix
- The single biggest promise-delivery gap (if any)
- The ONE change to the funnel that would lift activation most

**FUNNEL REWRITE**
Sketch the minimum-viable funnel: what's the fewest possible steps from LP-click to first value, given the product constraints? Compare to the current funnel. Each current step that's NOT in the minimum-viable version should justify its existence — or be cut.
```

---

## Example Output Quality

A strong Puri Click Test verdict looks like this:

> **DO YOU GET IT? — 4/10**
> The hero says "Modern Operations Intelligence for Forward-Thinking Operators." After 5 seconds I have no idea what this product does. Is it software? A consultancy? An AI agent? "Operations intelligence" could mean reporting, AI, dashboards, or automation. The word "modern" is doing zero work. A Turo host or fleet operator landing here wouldn't see themselves in this language. **Fix:** Replace with "Get clean Turo partner statements in 3 minutes — not 3 hours."
>
> **DO YOU BELIEVE IT? — 6/10**
> Three logos under the fold ("trusted by"), but no customer names, fleet sizes, or outcomes. The screenshot of the product looks like a generic dashboard, not the actual app. The testimonial at the bottom is uncredited. The credibility is *present* but not *stacked*. **Fix:** Replace the "trusted by" strip with one named customer quote that includes their fleet size + a specific outcome ("Cut my month-end close from 4 hrs to 20 min — Sarah, 32-vehicle fleet").
>
> **WILL YOU TAKE ACTION? — 7/10**
> CTA is "Start Free Trial." Clear, low-friction, visible above the fold. Good. But there's a secondary "Book a Demo" CTA right next to it that creates a fork (Attention Ratio of 2). Cold visitors will pick the easier option, but the menu still adds 1 second of decision friction. **Fix:** Remove the demo CTA from the hero; move it lower on the page for high-intent visitors who scroll.
>
> **OVERALL CLICK VERDICT: NEEDS WORK** — the page fails on "get it," which means most cold visitors will bounce before the credibility and CTA even get a chance.

---

## Key Frameworks Referenced

### The Puri Click Test (Shaan Puri)
A landing page "clicks" only if all three are true:
1. **Do you get it?** — Immediate comprehension by the ICP in <5 seconds.
2. **Do you believe it?** — Credibility from specifics: named customers, real outcomes, real visuals, language that sounds like a human in the problem.
3. **Will you take action?** — One clear, low-friction, motivating CTA matched to traffic temperature.

### The 4-Layer Comprehension Sequence
Every visitor asks these in this order. Skip a layer and they bounce.
1. **Clarity** — What is it?
2. **Relevance** — Is this for me / does it speak to my problem?
3. **Value** — How badly do I want it?
4. **Differentiation** — Why this over the alternatives (including doing nothing)?

### Hormozi Value Equation (*$100M Offers*)
    Value = (Dream Outcome × Perceived Likelihood) / (Time Delay × Effort & Sacrifice)
Maximize the numerator. Minimize the denominator. The weakest lever is the highest-leverage fix.

### Hormozi's Core Landing Page Tactics (2026)
From the Thrill x Design breakdown and Hormozi's broader work:
1. **Dream outcome in the headline** — it's the FIRST thing visitors see.
2. **Specific timeline to result** — "in 30 minutes," "in 24 hours" — collapses perceived time delay.
3. **Generous, specific social proof** — names + faces + outcomes, placed THROUGHOUT the page.
4. **Show low effort visually** — "how it works" section, short demo, simple screenshots.
5. **Simple beats fancy** — a Title + Info + Button page often outconverts a designed one.

### Grand Slam Offer Components (*$100M Offers*)
A "feel stupid saying no" offer typically has: named offer, specific dream outcome with timeframe, value-stacked bonuses, risk reversal/guarantee, real urgency or scarcity, transparent and anchored pricing.

### Lead Magnet Principle (*$100M Leads*)
On cold-traffic pages, give something valuable enough that the visitor would pay for it. This earns the right to ask for contact info or commitment.

### Zig Ziglar's Five Objections
Every visitor walks in with five objections. If any are unresolved by the end of the page, conversion drops sharply.
1. **No need** — they don't see the problem as theirs
2. **No desire** — the solution doesn't make them lean forward
3. **No trust** — they don't believe you can deliver
4. **No money** — they can't justify the cost
5. **No hurry** — they'll come back later (= never)

### The Attention Ratio Principle
"One ad = one page = one action." Every additional link, CTA, or navigation item lowers conversion. Count the distinct actions on the page; reduce them.

### The "So That" Test
Connect every feature to the visitor's life with "so that you can…" — "Real-time sync **so that** you never have to chase a missing receipt at month-end." Features alone don't sell; outcomes do.

### Adversarial Persona Method
Don't ask Claude to be neutral. Ask it to be the specific people most likely to bounce — the skeptic, the time-pressed, the comparison-shopper. Their objections are the page's real problems.

### Funnel Friction Principles
The LP earns the click; the funnel earns the activation. Key levers:
- **Time to first value** — minutes from CTA-click to dream outcome experienced. The LP's promised timeline must match the funnel's actual timeline.
- **Promise-delivery match** — what the LP promises must be what the user sees in their first 60 seconds inside the product.
- **Form field count** — every field cut typically lifts conversion. Defer everything to progressive profiling that doesn't block first value.
- **Activation moment** — the user must do or see something that makes them feel "yes, this is working" within the first session, ideally first minute.
- **Paywall placement** — for freemium, the upgrade prompt belongs AFTER the first-value moment, never before.

---

## Document History

| Version | Date | Notes |
|---------|------|-------|
| 1.0 | 2026-05-25 | Initial draft based on Puri Click Test + Hormozi $100M Offers/Leads |
| 1.1 | 2026-05-25 | Added 4-Layer Comprehension Sequence (new Prompt 3), Five Objections audit (new Prompt 6), and Hormozi's 2026 LP tactics (expanded Prompt 5) based on Thrill x Design video and related conversion-copy resources. Added Attention Ratio, "So That" test, and Hormozi "stripped-down version" to synthesis. |
| 1.2 | 2026-05-26 | Added Capture Guide (DevTools full-page screenshots + Loom for funnel). Expanded Prompt 1 to require post-CTA funnel screenshots. Added Prompt 10 — Funnel & Activation Friction Audit (time to first value, promise-delivery match, activation moment, paywall placement). |
