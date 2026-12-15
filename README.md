# lease-takeover

An [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) for Claude that walks you through handing your apartment lease to someone else before you move out: lease takeover, lease transfer, or sublease.

It was written after doing one for real (a student apartment, about three weeks from first post to a signed agreement) and generalizes what actually mattered.

## What it helps with

1. **Facts first:** reads your lease, compares it with your real bill, and checks the building's current price for the same unit.
2. **Written approval** from the landlord or property manager, with the questions to ask (takeover vs. sublease, fees, deposit, written release from the lease).
3. **A project folder** with a README, checklist and dated progress log.
4. **Listings:** a main post, a short repost, a native-language version and a Craigslist version, plus Facebook formatting tricks and photo ordering.
5. **Choosing where to post:** ranking Facebook housing groups by activity, school housing sites, Craigslist, Marketplace.
6. **Candidates:** per-candidate logs, waitlists, signing deadlines.
7. **An interim agreement** between you and your replacement for when the landlord's paperwork is slow, as a fill-in HTML template you render to PDF and e-sign.
8. **Wrap-up:** deposit, landlord paperwork, deleting every listing (and confirming it's gone), and move-out.

It also has a few guardrails built in: emails stay drafts until you approve them, no automating Facebook Messenger (it can get your account locked), material facts in listings stay accurate, and no false information on landlord applications.

## Install

**Claude Code**

```bash
git clone https://github.com/1q2w027/lease-takeover-skill.git
cp -R lease-takeover-skill/lease-takeover ~/.claude/skills/
```

**Claude app (claude.ai / desktop):** zip the `lease-takeover` folder and upload it under Settings → Capabilities → Skills (if your plan supports skills).

Then just say something like *"I need someone to take over my lease"* and attach your lease PDF.

## Files

```
lease-takeover/
├── SKILL.md                          the workflow
├── references/
│   ├── listing-and-channels.md       listing templates, platform tips, choosing channels
│   └── interim-agreement.md          how to fill in and sign the agreement
└── assets/
    ├── agreement_template.html       interim agreement with {{PLACEHOLDERS}}
    └── README_template.md            project README / checklist / progress log
```

## Disclaimer

This is not legal advice. The agreement template is a starting point drafted for a U.S. (California) residential lease. Landlord-tenant law differs by state and country; if the amounts are large or a dispute seems possible, have someone qualified (e.g., student legal services or a tenant union) look at it.

## License

MIT
