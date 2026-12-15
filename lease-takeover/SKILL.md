---
name: lease-takeover
description: Guides a tenant through handing their apartment lease to someone else before moving out (lease takeover, lease transfer, sublease, sublet, replacement tenant), end to end. Covers reading the lease, written landlord approval, listings for Facebook groups, Craigslist, Marketplace and school housing sites, choosing where to post, candidates and tours, an interim agreement between the two tenants (PDF, e-signature), the deposit, landlord paperwork, deleting listings and move-out. Use it whenever the user says things like "I need someone to take over my lease", "write a sublet post", "looking for a replacement tenant", "moving out early, need a subletter", "리스 넘겨야 해", "서브리스 구해야 해", or shares a lease PDF or room photos while looking for someone to take the place. Also use it when a replacement is already found and only the agreement, deposit, a landlord email or a move-out checklist is needed.
---

# Handing Off an Apartment Lease (Lease Takeover / Sublease)

Help the user pass the rest of their lease to someone else and leave cleanly. This skill generalizes a real takeover that went from listing to signed agreement in about three weeks: posts in housing groups, ten-plus inquiries, a tour, an interim agreement signed while the property manager's system was down, the deposit received, and every listing taken down.

In practice, the listing text is rarely what goes wrong. These three things are:
- **Did the user's responsibility actually end?** Even after a replacement moves in, if there is nothing in writing that removes the user from the lease, late rent and damage can still come back to them.
- **Do the numbers match?** The listing, the lease and the real monthly bill can disagree. In the real case the listing said $9 more rent than the lease, and the lease said a $200 amenity fee while the actual bill was $150. When a candidate asks to read the lease, gaps like these turn into trust problems.
- **The landlord is slow, or changes.** In the real case the property management company changed mid-process and the leasing system was frozen for weeks. That is why an agreement between the two tenants was needed.

Talk with the user in the user's language. Write listings, emails and agreements in the language their audience reads (usually English).

## 0. Start: collect the facts

Check what you can from the material you were given before asking anything.

1. **Read the lease (PDF)** and summarize it in a table: landlord (legal entity), property manager, address/unit/room, lease term, rent, amenity and utility fees, security deposit, insurance requirement, late fee, and the exact text of the **assignment/sublet clause**. Note whether it requires the landlord's written consent and whether there is a fee.
2. **Compare the lease numbers with a real bill or the portal.** If they differ, ask the user which is right, and use only confirmed numbers in the listing.
3. **Find the current market price** for the same unit type in the same building (the building's website usually lists it). If the user's rent is lower, that is the strongest line in the listing.

Then ask, in one AskUserQuestion call:
- **Type:** lease takeover (the lease moves into the new tenant's name and the user's responsibility ends) or sublease (the user stays on the lease and stays responsible). If the landlord allows a takeover, recommend it, because it ends the user's liability.
- **Dates:** when the user leaves, when the new tenant's responsibility starts (usually the 1st of a month), and whether early move-in is OK.
- **Incentive budget:** will the user cover the rest of their last month, or lower the rent? In the real case "move in early in late December, I'll cover the rest of December's rent" worked well.
- **Channels and languages:** does the user have a Facebook account, access to the school's off-campus housing site, and a native-language community to post in?

## 1. Get written approval from the landlord first

Before posting, ask the property manager by email. Anything said in person or by phone gets a same-day follow-up email ("Just confirming what we discussed today..."). If the company changes or the staff member leaves, spoken promises disappear.

Ask:
- Is a takeover allowed, or only a sublease? What application or screening does the new tenant go through?
- Is there a transfer fee?
- **After the takeover, will they confirm in writing that the user is released from the lease?**
- Is the deposit refunded to the user, or does it stay with the lease and pass to the new tenant?
- How do applicants without an SSN (for example international students) apply?

Write emails as drafts only. **Do not send any email until the user approves that specific email.** Emails about a housing contract cannot be taken back. If a mail connector is available, save it as a draft and say where it is.

Copy the approval email verbatim into the project folder (sender, date, Message-ID). The listing may say "the leasing office has approved the takeover" only if this written approval exists.

## 2. Set up a project folder

If the user wants one, create a working folder. This takes weeks and involves candidates, the landlord and money, and sooner or later someone will need to look up who said what and when. Copy `assets/README_template.md` and fill it in.

```
01_Lease_Documents/      original lease, interim agreement (signed)
02_Communications/       landlord emails, one log per candidate
03_Replacement_Tenant/   confirmed replacement's details
04_Payments_Receipts/    deposit and rent receipts
05_Move_Out/             move-out photos/videos, key return
06_Utilities_Insurance/  utilities, renters insurance
07_Listings_Ads/         listing drafts, channel list, Photos/
README.md                key facts, checklist, dated progress log
```

Name files `YYYY-MM-DD_description.ext`. Add a line to the README progress log for every event. If the user uses git, a commit per event works well.

## 3. Write the listing

Read `references/listing-and-channels.md` for templates and platform-specific tips. The essentials:

- **Make several versions:** A (main, Facebook groups), B (short repost), C (native-language community), D (Craigslist).
- **Put the deciding facts in the first two lines:** the title carries the type (Lease Takeover/Sublease), the room type and the building; the second line carries the incentive and the lease end date. That is all a collapsed feed shows.
- **State the price against the market** ("$X/month, $Y less than what the building lists now").
- **Public posts say "DM me" only.** Give a phone number or email only to serious candidates.
- **State material facts accurately:** number of roommates, whether a room is shared, whether the bathroom connects to the bedroom, the real fees. In the real case the roommate line could be read differently from reality (the other bedroom was a shared double), and after signing the user had to assess whether that put the agreement at risk. Writing it accurately up front avoids that, and filters out people it would not suit before the tour. There is no need to highlight downsides, but never state something untrue.
- **Order the photos:** the hero shot (the most striking one) → the user's own space → views and shared spaces → appliances. Get consent from anyone who appears in a photo.

Save drafts in `07_Listings_Ads/` and post only after the user has approved them.

## 4. Choose channels and post

Follow "Choosing channels" in `references/listing-and-channels.md`. In short: search Facebook for housing groups by school and city name, rank them by **posts last month, member count and the quality of recent posts**, split them into first and second tier, and post to the first tier first. Also use the school's off-campus housing site, Craigslist (sublets & temporary), Marketplace and native-language communities.

**Protecting the user's accounts comes first.** In the real case, automating Facebook Messenger got the account locked. A locked account cuts off every conversation with candidates.
- Do not automate Facebook Messenger. The user sends messages to candidates; you write the text. If a conversation needs to be recorded, ask the user for screenshots and transcribe them.
- When helping post to groups through a browser, do not post to many groups in quick succession. It is safer for the user to post while you prepare a per-group checklist and the text.
- Record every post in a table: group, status (live / pending approval / declined), link. You will need this table to delete everything later.

## 5. Handle candidates

- **Keep one log file per candidate** (`02_Communications/Candidates/YYYY-MM-DD_name_log.md`). Transcribe messages verbatim with dates and times. Bold any promised terms (move-in date, amounts).
- Telling candidates that **whoever reached out first gets the first chance** gets people moving. Pair it with a decision deadline after the tour.
- Tours can be in person or by video call. Show shared amenities like the rooftop too.
- Once a candidate is chosen, **keep the others on a waitlist.** Do not let anyone go until both the agreement is signed and the deposit is received. In the real case the first candidate put off signing for days while new inquiries kept coming; one message with a deadline ("Could you sign by Sunday? Someone else reached out and I've been asking people to wait") got it signed.
- If a candidate wants to read the original lease, share it. First explain any gap between the lease and the real bill (fees, for example) in one sentence, so it does not look like a surprise.
- **Never tell a candidate to put false information (such as a fake SSN) on the landlord's application.** For applicants without an SSN, ask the landlord how they handle it (see the questions in step 1).
- Once signed and paid, **tell everyone on the waitlist that the room is taken.**

## 6. Interim agreement (when the landlord's paperwork is slow)

If the landlord's paperwork is not coming right away, the two tenants sign an agreement between themselves. That way dates, money and responsibility are settled even if the candidate changes their mind or the landlord's timeline slips.

Read `references/interim-agreement.md` and fill in `assets/agreement_template.html`, then render it to PDF. The template covers: parties and premises; the commitment to take over and a deadline to sign the landlord's paperwork; early move-in and the date responsibility switches; a table of monthly charges; how it works as a sublease if the takeover is late; the deposit; transfer of responsibility and indemnification; settlement if the incoming tenant withdraws; signatures.

- Use only numbers and dates confirmed in step 0.
- Send it through an e-signature service (Dropbox Sign, DocuSign, etc.) with the signing order **incoming tenant first, then the user.**
- Save the signed copy and the audit trail in `01_Lease_Documents/`.
- This is a template for the user, not legal advice. Landlord-tenant law differs by state and country. Mention once that if the amounts are large or a dispute seems possible, the user can show it to student legal services or a local tenant union.

## 7. Landlord paperwork and the deposit

- Send the replacement's contact details to the landlord so they receive the application link. Check progress by email about once a week (draft → user approves → send).
- If there is no reply, check the inbox, spam and trash before writing a follow-up. Put the address and unit in the subject and narrow it to one question ("When will the paperwork be ready?"). If the user has a hard deadline, such as leaving the country, include the date.
- The deposit usually works one of two ways: (a) the landlord refunds the user and the new tenant pays a new deposit, or (b) the deposit stays with the lease and passes to the new tenant, who pays the user the same amount. For (b), the agreement should say that if the landlord later refunds the user anyway, the user pays it back to the new tenant (template section 2.5).
- Save a receipt for every payment received (a Zelle screenshot, for example) in `04_Payments_Receipts/`.
- When notices go up about a management change, portal outage or office closure, ask for a photo and transcribe it. Rent payment instructions often change at these times.

## 8. Wrap up

Follow the checklist in `assets/README_template.md`. Commonly missed:
- **Delete every listing, then confirm it is gone.** Reopen each link and check it says the content is unavailable; search each joined group, Marketplace, the profile and the activity log for leftovers. In the real case a post believed to be "declined and removed" by an admin was in fact still up.
- **Get written confirmation that the user is off the lease.** That is the real finish line.
- Dated move-out photos and video, keys, fobs and access apps returned or revoked, utilities and internet closed or transferred, renters insurance cancelled, mail forwarding (postal service, school, bank).

## How to work with the user along the way

- After each step, add a line to the README progress log and tell the user the one next thing to do.
- When the user shares a screenshot of a candidate's message: transcribe it to the log, summarize the situation in one line, and draft a reply (the user sends it).
- For decisions (who gets the room, changing dates, what to disclose), lay out the facts and risks, and let the user decide.
