---
title: "China's Biggest Banks Just Brought Back Manual Payment Checks. Every Automated Business Should Pay Attention."
date: "2026-12-30"
excerpt: "China's largest banks resumed manual checks on corporate payments after attackers breached companies' ERP and office systems and pushed transfers straight through automated bank connections. Speed without an out-of-band human check turns efficiency into a single point of failure."
---

Every operator wants less friction in accounts payable. Nobody wants to log into three portals to approve routine vendor wires. A breaking story out of Beijing this morning shows what happens when you automate payment rails all the way to the bank without keeping a human circuit breaker in the middle.

On December 30, [Reuters reported](https://www.straitstimes.com/asia/east-asia/chinese-banks-tighten-payment-controls-after-ai-powered-cyberattacks-sources-say) (following earlier coverage by Caixin and also carried by [The Business Times](https://www.businesstimes.com.sg/companies-markets/banking-finance/chinese-banks-tighten-payment-controls-after-ai-powered-cyberattacks-sources-say)) that China's four largest state-owned lenders and several joint-stock banks are bringing back manual checks on corporate payments and tightening scrutiny of third-party payment connections. The reason was a wave of attacks in late December that siphoned millions of yuan from corporate settlement accounts linked to dozens of third-party payment firms.

Read the mechanism closely. The attackers did not crack the banks' core networks. According to people familiar with the incidents cited by Reuters, they broke into the **businesses' own ERP and office automation systems**, planted malware, and sent fraudulent payment orders through direct bank-enterprise interfaces that execute automatically when an instruction carries valid corporate credentials. Major enterprise software vendor Kingdee has already urged clients to require a second confirmation before transfers go through.

I am Justin Pennington, founder of [Infraxio](https://www.infraxio.com) in Ponte Vedra. We build custom operational software and run platforms like [IFX Hub](https://ifxhub.io) and [DockOps](https://dockops.app) for growing businesses across Northeast Florida and beyond. Whether or not AI did the heavy lifting inside those attacks (sources described them as AI-assisted, though Reuters noted it could not independently verify AI's exact role), the architectural lesson applies to every small and mid-size company connecting its accounting, ERP, or back-office tools to live bank accounts.

## Valid Credentials Are Not Valid Intent

Automated bank-to-ERP links are designed to trust a valid API token or signed certificate from your corporate system. Once an attacker gets inside your office automation software or steals an integration credential, the bank sees a properly formatted order from an authorized business. As NYU Law adjunct professor Winston Ma told Reuters, payment orders went straight from company software to the bank with no person in between, and large or unusual transfers need a real person confirming through a separate channel.

China's Ministry of Public Security added a second warning every business owner knows firsthand: attackers deliberately strike at night, on weekends, and during holidays when finance teams are offline and recovery takes longer.

## Where Automation Should Stop

Automation belongs on data entry, invoice matching, reconciliation, and exception flagging. It should **not** have unilateral authority to move meaningful cash out of your operating account.

Four rules we recommend to operators automating finance and back-office workflows:

- **Keep out-of-band approval on irreversible money movement.** Any wire, ACH batch, or vendor bank-detail change above a set dollar threshold should require a second confirmation outside the ERP that initiated it.
- **Lock down off-hours execution.** If your business does not normally release large payments on Saturday night or Christmas Eve, block or hold automated transfers outside business hours until a human clears them.
- **Audit every third-party connector with payment scope.** List every ERP, payroll tool, and middleware app that can initiate transfers, and downgrade any integration that only needs read-only bank feeds.
- **Separate who sets up a vendor from who releases the funds.** Single-system convenience is great for draft invoices and terrible for treasury controls.

The goal of software is to eliminate repetitive busywork, not to eliminate accountability. If a single compromised back-office system can drain cash without a separate human confirmation, you did not build an efficient workflow. You removed the last guardrail between an IT breach and your bank balance.
