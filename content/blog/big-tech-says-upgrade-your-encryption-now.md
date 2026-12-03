---
title: "Big Tech Says Upgrade Your Encryption Now. Here's Where an Operator Starts."
date: "2026-12-03"
excerpt: "Eight of the biggest tech companies and the NSA say organizations should move to post-quantum encryption as soon as possible. You don't need to be a cryptographer to start. You need a list."
---

My feed this morning is full of one story, and it isn't the kind that usually leaves security circles.

Late Wednesday, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle put out a joint statement backing U.S. government guidance that organizations should move to the NIST post-quantum cryptography standards and "accelerate the migration as soon as possible." Earlier that day, the NSA, CISA and the White House Office of the National Cyber Director said AI companies had disclosed discoveries that "impact the security of some cryptography currently in use," while also saying those advances "do not present an immediate and widespread threat."

Cloudflare CEO Matthew Prince was more direct on X: "Do not ignore this. Do not underestimate it." He also wrote, "We're not doomed, the researchers have been responsible and we have time before any potential techniques are released, but this is no longer a drill." Asked what was affected, he said to assume anything that uses RSA or elliptic curve cryptography.

Nobody has published the details yet. But Cloudflare said this morning it is moving every system that depends on RSA or elliptic curve cryptography to post-quantum cryptography in 2027, two years sooner than planned, and that it will require critical vendors to use post-quantum cryptography to protect its data.

## Why it matters for operators

RSA and elliptic curves are the math behind most of what keeps business online today: the padlock on your website, logins, VPNs, signed software updates, the API connections between your tools.

If you run a 20-person or 200-person company, you are not going to rewrite any of that yourself. Most of it lives inside vendors: your website host, your email, your accounting system, your CRM, your payment processor, your phone system. So your exposure isn't really a crypto problem. It's an inventory problem.

Cloudflare's own post makes a point worth borrowing. Encryption protects what you send. Authentication proves who you're talking to. Someone can record encrypted traffic today and decrypt it later, so anything that has to stay private for years is the first priority.

## My take

Don't panic, and don't wait for the details. Here's what I'd do this month:

- **List every system that holds or moves sensitive data.** Customer records, contracts, payroll, banking, files, remote access. Include the integrations between them.
- **Ask each vendor one question in writing:** what is your post-quantum plan and timeline? A vendor that can't answer is telling you something.
- **Find what you run yourself.** Self-hosted servers, old VPNs, custom apps, SSH keys, certificates someone set up years ago. That's the part nobody will upgrade for you.
- **Decide what has to stay secret the longest** and move it first.
- **Plan for change, not a one-time fix.** If the standards keep moving, the businesses that know where their keys and certificates live will move fastest.

This is the same discipline we build into client systems at Infraxio, including IFX Hub: know what connects to what, who holds which credentials, and which vendor owns each piece. That list is boring right up until the day you need it.

The details will come. The list you can start today.

## Sources

- [Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle, Dec 2, 2026)
- [Project Quantum Leap: Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) (Cloudflare Blog, Dec 3, 2026)
- [Tech giants issue urgent call to advance encryption over AI advances](https://www.nbcnews.com/tech/tech-news/tech-giants-statement-upgrade-encryption-ai-advances-anthropic-nsa-rcna612556) (Alexander Smith, NBC News, Dec 3, 2026)
- [Big Tech sounds encryption alarm as AI fuels cryptosecurity fears](https://www.reuters.com/5f374b32b07b/business/retail-consumer/us-tech-companies-tell-organizations-migrate-advanced-encryption-as-soon-2026-12-03/) (Raphael Satter, Reuters, Dec 3, 2026)
- [Anthropic, Microsoft and others urge post-quantum encryption push](https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html) (CNBC, Dec 3, 2026)
- [NBC News on X](https://x.com/NBCNews/status/2128491978627191256)
