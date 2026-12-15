# Interim Agreement (Lease Takeover Agreement, Interim)

An agreement between the outgoing tenant and the incoming tenant only. It does not bind the landlord; it fixes dates, money and responsibility until the landlord's official paperwork is done. It is a template, not legal advice.

## When to use it
- The landlord's paperwork will not be ready within a few days (management change, system outage, staff turnover)
- A replacement is chosen, but the user needs a binding commitment before letting other candidates go
- The deposit is being paid between the two tenants

If the landlord processes the official takeover right away, it may not be needed. Discuss with the user.

## Filling it in

1. Copy `assets/agreement_template.html` into the working folder (`01_Lease_Documents/Takeover_Agreement/agreement_source.html`).
2. Fill in every `{{PLACEHOLDER}}`. Confirm none are left with `grep -o "{{[A-Z_]*}}"`.

| Placeholder | Value | Where to find it |
|---|---|---|
| BUILDING_NAME, STREET_AND_UNIT, CITY_STATE_ZIP | Building name, "123 Main St, Unit 4, Room B", "City, ST 00000" | Lease |
| PREMISES_SHORT | Short name used in the text (e.g., "Room B", "the Premises") | |
| PREMISES_DESCRIPTION | "a private bedroom with a private bathroom within a two-bedroom unit" | Lease, reality |
| CURRENT_TENANT_*, INCOMING_TENANT_* | Name, phone, email | User, replacement |
| AGREEMENT_DATE | "November 18, 2026" style | |
| LANDLORD_ENTITY | The landlord's legal entity on the lease (may differ from the property manager) | Lease, first page |
| LEASE_SIGNED_DATE, LEASE_START_DATE, LEASE_END_DATE | MM/DD/YYYY | Lease |
| TAKEOVER_START_DATE | Date the incoming tenant becomes responsible | Agreed |
| CURRENT_TENANT_LAST_DAY | The day before | Agreed |
| EARLY_MOVE_IN_WINDOW | "late December 2026", etc. | Agreed |
| MONTHLY_RENT, FEE_DESCRIPTION, FEE_AMOUNT | Based on the real bill | Bill, portal |
| INSURANCE_MIN_LIABILITY, INSURANCE_AMOUNT | Insurance addendum requirement, and the charge if no proof is submitted | Lease insurance addendum |
| LATE_FEE_TERMS | "6% of rent after the fifth (5th) day", etc. | Lease late-fee clause |
| DEPOSIT_AMOUNT | Security deposit | Lease |
| APPROVAL_DATE, APPROVER | Date and sender of the written approval (e.g., "the Landlord's property manager, ABC Realty") | Approval email |
| GOVERNING_STATE | State | |

3. Adjust clauses to the situation:
   - **Without written approval,** do not leave section 2.4 (operating as a sublease) as is; it could breach the lease. Get approval first, or remove that item and explain the risk to the user.
   - **If the deposit is refunded to the user,** change section 2.5 so the incoming tenant pays the landlord directly, and remove the tenant-to-tenant payment.
   - **Without early move-in,** delete the first item of section 2.2.
   - **If fees or insurance differ,** edit the table in section 2.3.
   - Keep section 3.5, which counts changes agreed by message (text, social-media messaging, email) as written. It was useful in practice when dates moved.
4. Render to PDF. With headless Chrome:
   ```bash
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu \
     --no-pdf-header-footer --print-to-pdf="YYYY-MM-DD_lease_takeover_agreement_interim.pdf" agreement_source.html
   ```
   (On Linux the binary is usually `google-chrome` or `chromium`.) Open the PDF, or render its pages to images, and check that tables are not cut off and initial and signature blocks are not split across pages.
5. Show the user a one-line summary per section and get their approval.

## Signing
- Send it through an e-signature service (Dropbox Sign, DocuSign, etc.). Signing order: **incoming tenant → outgoing tenant.** The user signs only after seeing the other signature, so the user is never bound alone.
- Before sending, explain to the incoming tenant by message that there are two documents (① this interim agreement between the two of them, ② the official lease with the landlord later) and why ① comes first.
- If the incoming tenant asks to read the original lease, share it.
- When done, save the signed copy and audit trail as `01_Lease_Documents/Takeover_Agreement/YYYY-MM-DD_..._signed.pdf`, confirm any money due under the agreement (such as the deposit) has arrived, and save the receipt.

## Double-check
- Do the agreement's numbers match what the listing and messages said? If not, tell the incoming tenant before they sign (real case: listing $1,799, lease $1,790 → told them it is $9 cheaper before signing).
- When the landlord's paperwork arrives, is it handled within the deadline in section 2.1 (sign within N days of receipt)?
- Once the official takeover is complete, get **written confirmation from the landlord that the outgoing tenant has been removed from the lease.**
