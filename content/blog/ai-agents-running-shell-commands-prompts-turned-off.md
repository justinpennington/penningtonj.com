---
title: "AI Agents Now Run Half the Shell Commands. Your Team Already Turned Off the Prompts."
date: "2026-12-15"
excerpt: "Bloom Security's data across 10,000+ endpoints shows AI agents run over half of shell commands, and nearly 1 in 3 non-technical sessions turn permission prompts off. Why guardrails have to live outside the agent."
---

Most leadership teams still talk about AI governance like they are deciding whether to approve a pilot. Meanwhile, their staff are already letting agents run commands on company laptops with the safety prompts turned off.

## What changed

On December 14, endpoint security startup Bloom Security published ["Bloom's Atlas: A Guide to the Uncharted Workspace"](https://siliconangle.com/2026/12/14/ai-agents-now-run-more-than-half-of-shell-commands-on-enterprise-endpoints-bloom-finds/), drawing on anonymized 2026 telemetry from more than 10,000 monitored enterprise endpoints (a single-vendor sample skewed toward companies actively monitoring AI tools, as Bloom notes). Even with that caveat, the numbers stand out:

- **More than half of all shell commands** on those protected endpoints are now executed by AI agents.
- **1 in 5 agent sessions** runs with permission prompts switched off. Among **nontechnical staff**, nearly **1 in 3 sessions** runs that way.
- On **1 in 14 endpoints** running agents, an agent wiped a directory, dropped a database, or force-pushed over shared code without anyone signing off.
- **60% of browser AI use** ran on personal accounts outside corporate identity. On **1 in 5 corporate endpoints**, agents themselves were signed into personal accounts, and a third of those sessions reached corporate repos or credentials.
- **64% of non-engineering endpoints** showed AI being used to build scripts, small apps, and automations.

Bloom's researchers summed up the shift in one line: every action on the workstation now "carries the user's name but not always the user's hand." That tracks with the broader [EY and Oxford Economics survey](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth) earlier this month of 1,754 senior leaders, where **99% of organizations** reported at least one AI agent issue or near miss over the past year, while only **6%** had monitoring, detection, and recovery across their agents.

## Why it matters if you run a business

Nobody turns off permission prompts because they want to break production. They turn them off because clicking "Approve" forty times an hour stops them from getting their job done. Non-technical operators (sales, ops, finance, project coordinators) feel that friction even faster than engineers, because they are already trying to ship scripts and automations without knowing which prompt actually matters.

If your safety plan is "remind people to read every prompt," you do not have a safety plan. Prompt fatigue always wins. Worse, when employees log into AI tools with personal accounts to move faster, your business loses both visibility and control over where company data and credentials go.

## My take

I run [Infraxio](https://www.infraxio.com) from Ponte Vedra, and the teams getting real leverage from AI agents right now are not the ones writing stricter memos. They are the ones putting boundaries in the system itself.

Four moves matter more than another policy slide:

1. **Enforce guardrails outside the agent.** Bloom's main recommendation is the right one: assume prompts will get clicked through or turned off. Put read-only scopes, approval gates, and destructive-action blocks at the API, database, and account layer, not inside the chat window.
2. **Replace personal logins with company accounts.** If you do not provide an approved, paid workspace account, your team will use their own Gmail and take your context with them. Give them a real corporate tool and cut off personal-account access to company repos and data.
3. **Separate sandbox from production.** Let ops and non-engineering staff build prototypes and scripts against staging data or read-only views. Make touching live customer records or billing require a separate, audited path.
4. **Log who (or what) changed the record.** When an action carries an employee's login but an agent ran it, troubleshooting gets messy fast. In [IFX Hub](https://ifxhub.io), we treat AI actions like any other team action: scoped to specific workflows with a visible record of what changed and why.

Your team is not going to stop using AI to get work done faster. Design your permissions assuming the confirmation box is already turned off.

## Sources

- Duncan Riley, SiliconANGLE, ["AI agents now run more than half of shell commands on enterprise endpoints, Bloom finds"](https://siliconangle.com/2026/12/14/ai-agents-now-run-more-than-half-of-shell-commands-on-enterprise-endpoints-bloom-finds/) (Dec 14, 2026)
- EY & Oxford Economics, ["Organizations with connected AI agent controls more likely to report greater savings and to reinvest in growth"](https://www.ey.com/en_gl/newsroom/2026/12/ey-survey-organizations-with-connected-ai-agent-controls-more-likely-to-report-greater-savings-and-to-reinvest-in-growth) (Dec 3, 2026)
