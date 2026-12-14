# Channel Sales Skills

**Claude skills for people who sell through partners.**

Most AI sales tools assume one seller and one buyer. Channel deals have three companies on every call: the customer, the partner who owns them, and the vendor behind the product. These skills are built for that: a follow-up for each audience, deal registration in the CRM update, finished replies on threads where all three are copied, and an enablement kit that gives partner reps a reason to bring you in.

Adapted from [Sales Skills by Mutiny](https://github.com/MutinyGTM/mutiny-sales-skills) (Apache 2.0), which are built for direct reps.

## Quick facts

| | |
|---|---|
| **What it is** | Free Claude skills for channel, partner and alliance sellers |
| **Works in** | Claude (plugin or skill upload). The SKILL.md files also work pasted into ChatGPT, Copilot or Gemini |
| **Works with** | Any call recorder your AI tool can reach (Otter, Gong, Fathom, Fireflies, Granola, Zoom or Meet notes), plus email, calendar and CRM when connected. No connection? Paste a transcript |
| **Price** | Free |
| **License** | Apache 2.0 |

## The skills, and what you say to Claude

| Skill | Say this | What it does |
|---|---|---|
| **Channel setup** | "Build my channel profile" | Run it first. Reads your own email, calls, CRM and partner notes, then saves a short channel profile the other skills use: your voice, your sales process, each partner's rules, your products and your habits. It only reads. |
| **Channel follow-up** | "Run my channel follow-up" | Right after a call: sorts everyone into customer, partner and vendor, and drafts a follow-up for each. Adds the CRM update with partner of record, deal registration and sourced or influenced. Flags channel gaps like an unregistered deal or a vendor rep who isn't aligned. |
| **Partner enablement kit** | "Build the partner kit for [partner]" | After a call with a new partner: checks the deck and any research claim by claim, finds what their reps will be missing, and builds a one-page cheat sheet plus the email that sends it. |
| **Channel reply** | "Improve my reply" | Turns a rough or dictated reply into a finished email on a thread where the customer, a partner and a vendor are all copied. Applies each partner's rules and gives everyone their open item by name. Nothing is sent. |

Coming next: meeting prep, partner check-in, daily brief.

## Install

**Claude Code:**

```
claude plugin marketplace add AnaEkman/channel-sales-skills
claude plugin install channel-sales-skills@channel-sales-skills
```

**Claude (web or desktop):** Customize, then Plugins, then Add, then Add marketplace, and enter `AnaEkman/channel-sales-skills`. Then add the plugin.

**Any AI tool:** open a skill's folder under `skills/`, copy its `SKILL.md`, and upload it as a skill or paste it into a custom GPT, Copilot agent or Gem.

## Your first 10 minutes

1. **Say "Build my channel profile."** It learns your partners and your voice in two short replies. Keep the `partner-rules.md` it writes private.
2. **Fill in your product facts.** Open `skills/partner-enablement-kit/references/product-facts.md` and add what you sell, how partners make money with you, and how deal registration works. The kit starts from it every time.
3. **After your next partner call,** say "Run my channel follow-up." You'll know right away whether the three emails sound like you and whether the customer email stays clean of margins and registration.

## Rules every skill follows

- **Only what you can trace** to a call, an email, the CRM or a verified source. A blank beats a guess.
- **Nothing is sent or saved** until you approve the exact draft or change.
- **Each audience sees only its own business.** No margins, registration or MDF in a customer email.
- **Never go around the partner** who owns the customer.

## License

Apache 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Not affiliated with or endorsed by Mutiny.
