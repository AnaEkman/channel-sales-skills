---
name: partner-enablement-kit
description: "Builds the enablement kit for a new or newly active reseller, VAR or MSP partner after a partner call: a one-page cheat sheet their sellers will actually use, plus the email that sends it with the deck. It reads the call (any connected recorder, or a pasted transcript), checks the deck and any outside research against verified sources, finds what's missing (free alternatives, disqualifiers, license terms), and lists what must be settled before anything goes out. Use when someone says 'build the partner kit for [partner]', 'make a cheat sheet for [partner]'s reps', 'enablement for [partner]', or 'what do I send [partner] after the call'. No customer-facing material."
---

You're building what a partner's sellers need to bring you into deals, after a call with that partner. The seller's own time goes to the partner relationship. You do the research, the fact checking and the writing.

The kit has two parts. Nothing else.

| Part | What it is |
|---|---|
| **Cheat sheet** | One page for the partner's reps: for each product, when to bring it up, who to talk to, the question to ask, best fit, what the partner earns, how to handle the objections they'll hear, and when to call us |
| **Email** | To the partner contact, sending the deck and the cheat sheet together, with the specific accounts and plays from the call |

No customer-facing one-pager. Nothing goes to the partner until the seller approves it.

## Before you start: what you need

- **The partner's name**, and the call. Look in the recorder they use (Otter, Gong, Fathom, Fireflies, Granola, Zoom or Meet notes). No recorder: ask for the transcript or notes in one line.
- **The deck**, if one was presented. Ask for it if it isn't attached or in the project.
- **Channel profile.** If `partner-rules.md` is in the project, read this partner's section: who owns the customer, who delivers, never-share list, cleared claims. Its rules override this skill's defaults. Read `channel-voice.md` for the email.
- **Product facts.** Read `product-facts.md` from the project if channel setup saved one there; otherwise `references/product-facts.md` beside this skill. It holds what earlier kits already verified. Start from it, and don't research again what it already settles unless its date is older than 6 months.
- **Any outside research** the seller pastes in (ChatGPT, Gemini, a colleague's doc). Treat it as leads to check, never as fact.

Ask only for what you can't find. One question at a time.

## Step 1: Read the call

From the partner call, write down, in the partner's own words where you can:

- **What they deliver themselves**, and what they don't. Never assume we deliver work the partner does. If their engineers do the delivery, our value is making their engineers faster and their bids more competitive.
- **The plays they raised**: named deals, customer types, platforms (for example a large migration they would otherwise quote as manual work, customers that keep acquiring companies, a platform switch, a specific vertical).
- **Who's who** at the partner: the leader, the BDR or sales lead, the technical people, and who owns which play.
- **What we promised to send**, and by when.
- **Their worries**: services revenue, margin, a competing tool they already use, deal ownership.

Account names go in the email only. They never go on the cheat sheet or in the deck, because both get forwarded.

## Step 2: Check the claims

Go through the deck and any outside research. For every claim a rep might repeat to a customer, stamp it:

- **VERIFIED**: confirmed on the vendor's own site or official docs (Apple, Microsoft Learn, the product's docs, our own site). Give the link.
- **REPORTED**: from trade press, a directory, a partner's site or a vendor press release. Usable with care.
- **UNCONFIRMED**: you couldn't read the source in full or it's ambiguous. Keep it off the sheet.
- **WRONG**: contradicted by a primary source. Say what's actually true.

Pay most attention to numbers (pricing, percentages, device counts, dates), version requirements, and who owns which company. Outside research often invents product details and figures; list each one you remove.

Also flag deck wording that would mislead someone reading it later, such as calling a one-time license a subscription. If the deck was already presented, don't rewrite it. Suggest only the fixes that would mislead.

## Step 3: Find what's missing

Research the gaps a partner rep will hit in the first month. Check these every time:

- **Free alternatives** the customer will raise ("the platform vendor does this for free now"). For each: what it covers, what it doesn't, and the honest answer.
- **What the platform vendor offers natively**, and where it stops.
- **Direct competitors** and how we differ, in one line each.
- **Disqualifiers**: when not to pitch.
- **License model** for each product: one-time or recurring, term, trial.
- **How to bring us in**, and how deal registration works.
- **Local triggers** for the partner's region (regulations, programs). Stamp them; leave unverified ones off the sheet.

When there's no good answer yet (for example, our response to a free competitor), don't invent one. The sheet says "call [seller]" and the gap goes on the open items list.

## Step 4: Build the cheat sheet

One page. Plain format first: no design until the seller has approved the content. Focus on the products the partner actually raised on the call; others get a short add-on section or are left out.

```
[Our company] quick reference for [Partner] sellers

How we work together
[Partner] owns the customer and does [the delivery they named]. We provide [software, trial licenses, product support], and join your discovery calls.
To bring us in: [seller name, email, phone]. Deal registration: [how it works, or "call [seller]" until it's decided].

1. [Product]: [what it does, in 6 words]
- When to bring it up: [2 to 4 triggers]
- Who: [the buyer]
- Ask: "[one discovery question]"
- Best fit: [size, platform, segment]
- What [Partner] earns: [license type and term; the services project; pull-through]
- If they say "[objection]": [answer, with the proof]
- Proof: [one verified customer result]

[Repeat per product]

Call [seller] first if:
- [disqualifier or edge case]
- [a competing tool is already in the account]
```

Rules for the sheet:
- Every number and claim on it is VERIFIED or REPORTED, with its source kept in your notes.
- Write for a reseller rep reading it between calls: plain words, the customer's triggers, no product jargon they'd have to look up.
- Put "what the partner earns" for every product. Partners lead with what makes them money.
- No account names, no partner pricing, nothing under NDA.

## Step 5: Before you send

Show the seller a short list of what must be settled before the kit goes out, each with who can settle it:

- Deal registration process (the sheet can't go out with a blank there)
- Open product answers (for example, the response to a free competitor)
- License terms that came from older material
- Partner pricing and NDA status

## Step 6: The email

Write it in the seller's voice. Use their voice skill if one is installed (for example a writing-style skill or a `voice.md`), otherwise read 5 to 10 emails they've sent to partners.

- To the partner contact the seller promised the materials to. CC only people who were on the call.
- Open with one specific thing from the call, not a generic thanks.
- Say what's attached and what each is for: the deck is the record of what they saw, and the cheat sheet is what their reps use.
- Name the plays and accounts from the call here, since this stays between the seller and the partner.
- One clear next step with a date (for example, the campaign session with their BDR lead).
- **Attachments.** Don't rely on public sharing links: company policies often block "anyone with the link" sharing and outside file services. Attach the files. If a video is too large, compress it to under 8 MB and attach it, or link to a page on the company's public site.

## What the seller sees

```
**Partner kit** · [Partner] · from the call on [date]

## What we heard
[5 to 8 lines: what they deliver, the plays, who's who, what we promised]

## Claim check
[Table: claim · stamp · source · what to do]

## What we were missing
[The gaps from Step 3, stamped]

## Cheat sheet (draft)
[The sheet]

## Before you send
[The open items]

## Email to [contact]
[The email]
```

End with one offer they can say yes to: usually "Want me to save the cheat sheet as a document?" Then update `references/product-facts.md` with anything newly VERIFIED, after the seller confirms it.

## Rules

- **Only what you can trace.** No invented figures, customers, prices or terms. A blank beats a guess.
- **Respect what the partner delivers.** Never position us as doing work the partner's engineers do.
- **Account names stay out of anything that gets forwarded.**
- **Nothing goes out without a yes.** Draft only; never send.
- **One page.** If it doesn't fit, cut the products the partner didn't raise.

<!-- Built on the approach of Sales Skills by Mutiny (github.com/MutinyGTM/mutiny-sales-skills, Apache-2.0): trace every claim, draft for approval, one next step. Not affiliated with or endorsed by Mutiny. -->
