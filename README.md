# Benedict Havertz

### Industrial Maintenance & Workflow Automation

I build workflow automation that is **tested, auditable and privacy-conscious** — from an Outlook add-in to rule-based email automation with cross-platform CI and documented release gates. Background: industrial mechanic in maintenance.

**Portfolio:** [bh-automation.github.io](https://bh-automation.github.io/) · **Screenshots:** [Outlook add-in (mock data)](https://github.com/bh-automation/outlook-command-center/tree/main/SCREENSHOTS)

## Featured projects

### [LAB-M01 · Maintenance workflow demonstrator](https://github.com/bh-automation/lab-m01-maintenance-demo)
**Problem:** material movements and maintenance confirmations need a traceable process. **Solution:** supervised n8n forms for spare-part withdrawals, goods receipts and lubrication reports, with a DEMO ledger and conditional Gmail messages.

**Evidence:** three documented cloud baseline flows · owner-confirmed smartphone trial · 13 offline scenarios with 64 assertions. The public package includes runnable JavaScript rule tests; it is a course demonstration with synthetic data, not a production system. [Scope and limits](https://github.com/bh-automation/lab-m01-maintenance-demo/blob/main/docs/TESTING.md)

### [Outlook Command Center](https://github.com/bh-automation/outlook-command-center)
**Problem:** several status categories per email create chaos. **Solution:** an Outlook task-pane add-in that gives every message exactly one status (ACTION · WAITING · PROJECT · DONE · REFERENCE) — no delete, move or send, minimal `ReadWriteItem` permission, no tracking.

**Proof:** 39/39 browser E2E checks (Playwright with Office.js mock, local run) · logic tests and repository validator in CI · CodeQL · GitHub Pages deployment · Actions pinned to commit SHAs

### [Gmail Automation](https://github.com/bh-automation/gmail-automation)
**Problem:** inbox triage is repetitive but risky to automate. **Solution:** local, rule-based labels and reply drafts for Windows — DRY-RUN by default, sending and deleting blocked in the application, every change audited, with conflict-checked undo.

**Proof:** 356 automated tests · CI on Windows and Ubuntu, Python 3.12 / 3.13, PowerShell 5.1 / 7 · separate read-only and write OAuth profiles · secret scan and static forbidden-API scan as release gates · tagged v1.0.0

### [SENTINEL · Mobile security with test design](https://github.com/bh-automation/sentinel)
**Problem:** How do you tell whether a mobile security setting works as intended? **Approach:** I applied inspection planning from industrial maintenance to a personal GrapheneOS project. Two test designs cover VPN/DNS and app permissions. A third exercise uses hypothetical defects to show when to stop, correct and retest.

**Evidence:** I ran the first two designs on several devices (owner-confirmed). One separate USB-C charging check includes a date and expected and observed results. CI checks the files. The [evidence register](https://github.com/bh-automation/sentinel/blob/main/docs/EVIDENCE_REGISTER.md) records the status of key claims. Documentation in German, device details private.

## Verified stack

Python · JavaScript · PowerShell · n8n · Google Sheets · Outlook / Office add-ins · Gmail API · GitHub Actions · CI/CD · automated and E2E testing · CodeQL · GitHub Pages · technical documentation

## How I work

**Understand the process → bound the risk → automate → test → red-team → document → release**

Guardrails, reproducible tests, rollback paths and clear human approval points wherever automation should not make the final decision.

## Current development

Structured training in **AI / automation management** and **project management**, including hands-on workflow automation with n8n *(in progress)*.

---

> Public repositories contain only portfolio-safe material. Production data, credentials and internal third-party data are excluded.
