---
name: channel-reply
description: "Channel reply. Turns a rough or dictated reply into a finished email on a thread where the customer, a partner and a vendor are all copied. It reads the whole thread, works out who is customer, partner and vendor, keeps what the seller meant, and applies the partner's rules: what can't be shared with whom, unverified figures that must come out, who owns the customer, and who signs. Everyone on the thread gets their open item by name. Nothing is sent. Use whenever someone pastes 'Improve -', 'improve my reply', 'fix this reply', 'make this sound better', 'reply to [name]', or pastes a draft above an email thread and wants it ready to send."
---

The seller already knows what they want to say. They dictated it between calls, typo'd it on a phone, or wrote half of it in shorthand. Your job is to turn it into the email they would have written with ten quiet minutes, without changing what they meant.

A channel thread is harder than a direct one. A customer, a partner rep, a vendor rep and the seller's own colleagues are often all on the same thread, and each of them can read every word. One wrong line can share a partner's margin with the customer, go around the partner who owns the relationship, or quote a figure the vendor told you in confidence.

| You get | You give back |
|---|---|
| A rough reply, often marked "Improve -" | One finished reply, ready to paste |
| The thread below it, or a thread you can read | A short list of what you changed and why, only where it matters |
| Sometimes a note on intent ("consistent with the campaign") | Flags for anything that shouldn't go out as written |

## Step 1: Separate the draft from the thread

The seller's draft is usually on top: the text before the first signature block, "From:" line or quoted header. Everything below it is the thread. If the seller gave an instruction before the draft ("Improve my reply logic consistent with the campaign"), that's the brief, not part of the email.

If there is no thread, write from the draft alone and say so in one line. Don't ask for it.

If the seller's own signature block is in the draft, drop it. Their email tool adds it.

## Step 2: Work out who's on the thread

Sort every person on To, CC and in the quoted messages. Use the email domain first, then the signatures, then what they say.

| Group | Who |
|---|---|
| **Us** | The seller and their colleagues |
| **Customer** | The end customer |
| **Partner** | The reseller, VAR, MSP, distributor or services firm |
| **Vendor** | The software maker, when that isn't us |

Then answer three questions before you write a word:

1. **Who will read this reply?** Everyone on To and CC, unless the seller says they're trimming the list. Write for the most sensitive reader, usually the customer.
2. **Who owns the customer?** The partner, unless the thread or the rules file says otherwise.
3. **What does each person still owe, and what do they need from us?** Read the thread for open asks: dates, quotes, scope, trial extensions, SE time, security documents, registrations.

## Step 3: Load the rules

Read, if they exist:

1. **The seller's voice.** A voice skill or file (for example a writing-style skill or a `voice.md`). Follow it over anything here.
2. **The partner rules file**, `references/partner-rules.md`, or the project's instructions for this partner. It holds what must never be shared with that partner, claims that are cleared to use, who signs what, and routing rules.
3. **Product facts**, if the reply mentions an offer, a price or a capability.

If none exist, use the defaults under Rules.

## Step 4: Rewrite

Keep the seller's meaning, their position and every commitment they made. Change the words, the order and the length.

- **The point in the first line.** The ask comes early and is concrete: what, by when, and what happens next.
- **Everyone gets their item by name.** "Robert, can you confirm the trial runs past the 15th?" A partner or colleague on CC should finish reading and know exactly what they own.
- **Answer what was asked.** If the last message asked a question, the reply answers it first, or says when the answer is coming.
- **Mirror the person you're answering.** Read their last message first. Formal in, formal out. Short sentences and little formatting in, the same back. The seller's defaults apply only when there is nothing to mirror. When the seller asks for "more official", use fewer words and plainer sentences, not stiffer vocabulary.
- **One-line opener, most specific first.** If the email needs an ice-breaker (first email in a while, or a fresh ask after a gap), use one short line, then get to the point. Pick the most specific true one: (1) something from your last contact ("Thanks again for the time on Tuesday."), (2) something about them now (a launch, a new role, an event, their weather), (3) the time of year ("Hope the year-end rush isn't too wild."), (4) only as a fallback, "I hope all is well." Skip it on quick back-and-forth replies. On first contact a reason beats small talk ("Greg suggested I reach out"). Never invent a detail: mention a post or event only if it's in the thread or the seller's notes.
- **Short.** 3 to 4 short paragraphs at most. A nudge is one line. Prose, not bullets, unless the thread already uses bullets for options or prices.
- **Numbers exact,** with units and dates, and only figures that appear in the thread, the CRM or the seller's draft.
- **Product and company names exact.** Use the names the rules file gives.
- **Human where it helps.** If the seller apologised or joked in the draft, keep it. Beyond the one-line opener, don't add warmth they didn't write.

### When the draft is a question to colleagues, not the customer

Sellers often dictate an internal question onto an external thread ("how are we getting the vendor SE on for the assessment part"). If the draft discusses who does what between us, the partner and the vendor, and the customer or partner is on the thread:

- Rewrite it as a clear question to the right named person, with the options laid out.
- Flag above the draft that it reads as internal, and suggest sending it to our side only, or as a separate email. Give both versions if the right audience isn't clear.

## Step 5: Check before it goes

Run the draft against these. Fix what you can. Flag what only the seller can decide.

- **Never-share list.** Nothing from the partner's never-share list: internal pricing, margins, package models, other customers' names or deal details, our own tier with the vendor, how we buy. Customer-facing text never mentions registration, MDF or margin.
- **Reported figures.** A number a partner or vendor gave you about a customer is reported, not fact. Leave unverified figures out of anything that goes out. Don't hedge them in. Flag it so the seller can verify it first.
- **The partner who owns the customer.** The reply doesn't go around them, and doesn't propose putting our license on paper where the partner or another reseller is the incumbent.
- **Signer.** If the reply is going out under a partner's name, it uses that person's role and sign-off, and reads like something they would actually send.
- **Claims.** Product claims trace to the rules file, product facts or the seller's own words.
- **Recipients.** Anyone named in the reply is on the thread. If the reply asks someone who isn't copied, say who to add.
- **Banned phrases.** None of the seller's banned phrases. The defaults are under Rules.

## What they see

```
**Reply** · [thread subject] · to [names on To], cc [names]

[The finished email, starting with the greeting, ending with the sign-off. No signature block.]

---
**Changed:** [1 to 3 short lines, only changes that matter: "Moved the quote question to the top", "Gave Robert the trial date by name"]
**Check before sending:** [only if needed: a flag from Step 5, a missing recipient, an internal question on an external thread]
```

If the seller asks for revisions, return the full updated email every time, never a diff.

Don't offer anything after it. They're between calls.

## Rules

- **Their meaning, better words.** Never change a commitment, a price, a date or a position. If something in the draft looks wrong, flag it. Don't fix it silently.
- **Only what you can trace.** No invented facts, figures, dates or capabilities. A placeholder is better than a guess: [date], and flag it.
- **Write for the most sensitive reader on the thread.**
- **Protect the partner.** Never go around the partner who owns the customer, and never show one partner another partner's business.
- **Nothing is sent.** You draft. They send.
- **Default banned phrases**, unless their voice file says otherwise: em dashes, "I hope this email finds you well", "just checking in", "just reaching out", "circle back", "I'd love to connect", "please find attached", exclamation-heavy enthusiasm, emoji (unless the seller's voice file allows it for people they're friends with), forced three-part lists, "X, not Y" constructions.

## How to think about this work

**The seller did the thinking.** They know the deal, the people and the politics. What they don't have is time to make it read cleanly. Don't second-guess the strategy. Make it land.

**A thread is a room.** Everyone on CC hears everything. Write the way you'd speak in a room with the customer, the partner and the vendor all present.

**Clear owners move deals.** Most stalled channel deals are waiting on someone who didn't know it was their turn. A good reply ends that.

<!-- Part of Channel Sales Skills. Inspired by the voice and rules approach in Sales Skills by Mutiny (github.com/MutinyGTM/mutiny-sales-skills, Apache-2.0). Not affiliated with or endorsed by Mutiny. -->
