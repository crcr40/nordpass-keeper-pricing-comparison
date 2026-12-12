# NordPass vs Keeper: which is cheaper after year one, what do the free plans really allow, and who actually needs Keeper's CLI and FedRAMP? (plan and price tables)

NordPass Premium is the cheaper answer for most people. NordPass lists it at **$35.88 a year**, discounts the first term below that, and the plan covers unlimited devices, a breach scanner, a built-in authenticator and email masking. Keeper Personal runs $3.58 a month, and the gap widens once you add what NordPass includes by default: dark-web monitoring for vault entries costs another $24 per user per year.

Keeper wins a different argument. At $6 per user per month on Enterprise it bundles a command-line interface, secrets management, privileged session recording and a FedRAMP High authorization that NordPass does not hold. If your procurement office asks for FedRAMP or FIPS 140-3, the comparison ends there.

The rest of this covers what each plan costs in year one and after renewal, what the free tiers actually permit, and the handful of features that decide the call.

## The 30-second version

> **Personal, family, or a small team that mostly shares passwords:** NordPass. Premium is $35.88 a year at list price, Family covers six accounts for $71.88, and the extras most people end up paying Keeper for (breach alerts, an authenticator, email masking) are already in the base plan.
>
> **Developers, DevOps, or anyone with a compliance questionnaire:** Keeper. CLI access, secrets in pipelines, session recording and federal certifications are Keeper territory, and NordPass sells none of it.

👉 [See NordPass's current Premium price and first-term discount](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## NordPass plans and prices: all six tiers

| Plan | What you get | Price shown | Billing |
| --- | --- | --- | --- |
| **Free** | Unlimited password storage, syncs across devices, one active session at a time, no breach scanner or authenticator | $0 | — |
| **Premium** | Unlimited simultaneous devices, Data Breach Scanner, Password Health, authenticator, email masking, item sharing, file attachments, emergency access | $35.88/yr list, first term advertised at $1.39–$1.99/mo | 1 year, or $80.73 for two |
| **Family** | Everything in Premium for 6 separate accounts | $71.88/yr list | 1 year |
| **Teams** | Item-by-item sharing, sold as a 10-seat pack | $1.99/user/mo in a 10-seat pack ($19.90/mo) | Annual |
| **Business** | Adds folder and group sharing, Data Breach Scanner for one domain | $3.99/user/mo | Annual |
| **Enterprise** | SSO with Entra ID, Okta or ADFS, user provisioning, up to 10 scanned domains, SIEM export | $5.99/user/mo, 5-seat minimum | Annual |

All figures come from NordPass's plans pages as published in late 2026 and **exclude VAT**. Premium and Family show a pre-discount price with a cheaper introductory rate on top; the business tiers are quoted at discounted new-customer rates. NordPass applies default pricing at renewal and rotates promotions, so the checkout page is the only number worth budgeting against.

👉 [Compare NordPass plans before you commit to a term](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## What you pay in year one, and what you pay after

The $1.39–$1.99 a month on NordPass's banners is a first-term rate. The page's own pre-discount figure is $35.88 for a year, which works out to roughly **$2.99 a month**, and the two-year option is $80.73. NordPass does not publish renewal prices for Premium or Family; its terms say the plan's default pricing applies when the term renews. Budget the list price, treat anything lower as a first-year bonus.

Keeper Personal is $3.58 a month, or about **$42.96 a year**. That price does not include BreachWatch, which continuously matches vault credentials against dark-web leaks. Adding it brings the annual total to roughly **$66.96** — the point at which Keeper's coverage starts to resemble what NordPass Premium includes in its base price.

Team pricing flips the math:

- **5 users on Keeper Business Starter:** $2/user/month, about $120 a year.
- **5 users on NordPass Business:** $3.99/user/month, about $239 a year.
- **5 users on NordPass Teams:** the 10-seat pack at $19.90/month comes to about $239 a year as well, but you get ten seats and item-level sharing only. Folder sharing starts at Business.

Enterprise is close to parity. Keeper charges $6/user/month and NordPass $5.99, and Keeper's tier includes the CLI, a REST API and SCIM provisioning that NordPass's does not. The annualised figures above are arithmetic on published monthly rates, not vendor-published annual prices.

NordPass's personal refund window is 30 days from the initial purchase and applies to the first subscription only, so a renewal is not eligible. Business plans get 14 days, and the business terms exclude renewals, add-on purchases, and payments made by crypto, prepaid card or gift card.

## Free plans: what each one actually allows

NordPass Free stores unlimited passwords and syncs them across your devices, but it holds **one active session at a time**. You can install it on as many phones and laptops as you like; you just cannot be signed in on two simultaneously. That detail gets reported both ways online, and the distinction matters. Sync moves vault data between devices. The active-session rule limits concurrent use.

What Free lacks is the useful half: no authenticator, no Data Breach Scanner, no Password Health report, no email masking, no item sharing, no file attachments, no emergency access.

Keeper's free tier is a trial that never quite ends. After 30 days it drops to **one mobile device with a maximum of 10 records**, without sync, sharing, the browser extension or the web vault. Ten records is roughly a bank, an email account and a handful of shopping logins. It works as a way to keep testing the product, not as the place your passwords live.

For anyone who genuinely needs a $0 manager, NordPass Free is the usable one. Keeper's free tier is a demo with a record cap.

👉 [See exactly what NordPass Premium adds over the free plan](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)

## Encryption: two sound designs, different trade-offs

NordPass encrypts vaults with **XChaCha20-Poly1305-IETF** and derives keys with Argon2id plus a 16-byte salt. Keeper uses **AES-256-GCM** with separate keys per record and per folder, an ECC-256 device key on top, and PBKDF2 with 1,000,000 iterations. Both are zero-knowledge: neither company can read your vault.

Keeper's layered keys limit the damage of a single compromised key to a single entry. NordPass picked a cipher that performs well on hardware without AES acceleration, which is mostly a phone and low-power-device concern. Neither choice is a reason to pick one over the other.

On incidents, neither vendor has suffered a customer data breach. Keeper disclosed a browser-extension vulnerability found by a researcher in 2017, says it patched within 24 hours of confirming it, and states that no customer data was exposed. Keeper also published an advisory confirming it was unaffected by the October 2023 Okta breach because it does not use Okta internally.

## Compliance: where NordPass stops

NordPass holds **SOC 2 Type 2** (announced December 2023), **ISO/IEC 27001:2022** and **HIPAA**, and commissioned a Cure53 audit of NordPass Business published in October 2021. That audit listed 15 findings, one rated High, which NordPass reports as fixed.

Keeper's list is built for procurement: SOC 2 Type 2 issued March 2026, SOC 3, ISO 27001/27017/27018, **FIPS 140-3 validated** encryption, **FedRAMP High**, **GovRAMP High**, support for ITAR and FDA 21 CFR Part 11 programs, and six data-residency regions including a US government cloud on AWS GovCloud.

NordPass holds none of FedRAMP, GovRAMP or FIPS 140-3, and runs no government cloud. A US agency, a defense contractor, or a vendor that has to answer a FIPS question cannot buy NordPass for that work at any price. That is the clearest line in this comparison.

## The features that decide it

| Capability | NordPass | Keeper |
| --- | --- | --- |
| Email masking | Built in on paid plans | Not offered |
| Sharing with an expiry | Yes, 1 hour to 1 month | Yes, time limits available |
| Admin view of peer-to-peer shares | Owner role sees every shared folder and peer-to-peer item, and can revoke either | Shared folders only after assigning a Shared Folder Admin; peer-to-peer items stay outside admin visibility |
| Unshared data after an employee leaves | Recoverable and reassignable after the account is deleted | Requires Account Transfer to be set up and accepted before deletion |
| Viewing a stored TOTP code | Requires biometric or second-factor check | No re-authentication to view; enforcing re-auth is a paid add-on |
| Audit and SIEM | About 9 event types; Splunk and Sentinel export on Enterprise, vault logs only | Reporting module tracks 200+ events and feeds CrowdStrike, Microsoft Sentinel, Google Security Operations and Splunk |
| CLI, secrets, privileged access | None | Commander CLI/SDK, Secrets Manager, KeeperPAM with session recording and automated credential rotation |
| Directory sync | Entra ID and Okta provisioning on Enterprise; ADFS support being retired | SCIM and AD/LDAP sync on Enterprise |

Two rows deserve a note. NordPass's built-in authenticator asks for a second factor before it reveals a stored TOTP code; Keeper lets you read the code without one, and puts re-authentication behind a paid add-on. On the other side, NordPass's activity log covers roughly nine event types, while Keeper's reporting module tracks over 200 and is the one that plugs into a SOC.

Browser coverage is close. NordPass lists extensions for Chrome, Safari, Firefox, Opera, Brave, Vivaldi and Edge. Keeper covers the same majors but does not list Vivaldi.

## When Keeper is the right buy

Keeper stops being the pricier option and becomes the only option in a few specific situations:

- **You need privileged access management.** KeeperPAM does session recording, remote browser isolation and just-in-time elevation on Windows, Linux and macOS, plus automated rotation of cloud credentials. NordPass has no equivalent.
- **Credentials live in pipelines.** Secrets Manager handles API keys, SSH keys, certificates and CI/CD credentials with native Terraform, Kubernetes, GitHub Actions and Jenkins integrations. NordPass offers nothing here.
- **You have to sync identities from Active Directory.** SCIM and AD/LDAP sync on Enterprise, against Entra ID and Okta provisioning on NordPass.
- **Procurement requires federal certification.** FedRAMP High, GovRAMP High and FIPS 140-3 are Keeper only.
- **You want a human on the phone.** Keeper offers phone support; NordPass covers email, 24/7 chat and documentation.
- **Your family shares large files.** Keeper Family includes 10 GB of shared storage.

## How to choose

- **One person, several devices, ordinary budget:** NordPass Premium at $35.88 a year list.
- **Household of up to six:** NordPass Family at $71.88 a year list.
- **Team under ten that shares item by item:** NordPass Teams, 10-seat pack at $19.90 a month, or Keeper Business Starter at $2/user/month if the team is developer-heavy.
- **Team that shares by folder:** NordPass Business at $3.99/user/month.
- **Anything involving a terminal, a pipeline, session recording or a federal questionnaire:** Keeper Enterprise at $6/user/month.
- **No budget at all:** NordPass Free. Keeper's free tier caps at 10 records after the trial.

Three things to confirm before you enter card details. The advertised monthly rate is introductory and does not carry into renewal. **Prices exclude VAT**, so the total at checkout will be higher than the number on the plans page. And NordPass does not publish renewal pricing for Premium or Family, which means the default price on the day your term renews is the one you will pay.

👉 [Check NordPass's plans page and the price that applies at checkout](https://go.nordpass.io/aff_c?offer_id=488&aff_id=163098&url_id=9356)
