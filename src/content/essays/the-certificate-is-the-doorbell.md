---
title: "The Certificate Is the Doorbell"
description: "A credential-theft campaign used public certificate logs to find targets, then put stolen AI keys to work. Patching the app leaves the bill and the backdoor."
pubDate: 2026-12-08T13:04:01-08:00
kind: "essay"
tags: [ai, security, internet]
---

A new certificate for a domain goes into an append-only log that [anyone can query](https://certificate.transparency.dev/howctworks/). That is the whole announcement. Nobody has to be told the site exists.

A campaign that [CloudSEK](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft) named React2Keys read those announcements. CloudSEK says the actor polled six public Certificate Transparency logs every three minutes, so that "a new TLS certificate can become a scan target within minutes of deployment." The scanner fingerprinted domains for Next.js. Roughly 3% passed; it targeted those with a single unauthenticated POST. The server's own production error handling carried the answer back, inside the digest field of a thrown Error. The tally CloudSEK gives: more than 50,000 credentials from over 19,000 victims at more than 400 organizations, in a window [BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/) dates from November 9 to 19, 2026.

For anyone running one of these apps, the consequence reaches past the website: stolen credentials can keep authorizing work after the code is fixed.

Certificate Transparency was built for a different job. [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962), written by Google engineers in 2013, logs certificates so anyone can "audit certificate authority (CA) activity and notice the issuance of suspect certificates." A ledger open to every auditor is open to every burglar too, and the bell rings for both at once.

## The bug had a calendar

The flaw the scanner used was almost a year old. The React team [received the report on 29 November 2025 and published the fix on 3 December](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components), CVSS 10.0. CISA listed it with a [due date of 12 December 2025](https://nvd.nist.gov/vuln/detail/CVE-2025-55182). BleepingComputer reports that China-linked hackers began exploiting it within hours of disclosure.

From the fix to the first day of this campaign is 341 days: a three-minute poll against an eleven-month-old fix.

## The loot spends itself

CloudSEK describes a pipeline that puts the stolen credentials straight to work. Its triage step "ranks secrets by monetary value, probes each against its provider and caches the verdict."

The AI rows are the plainest. For Claude Code, the report says the actor steals a victim's own login tokens, refreshes them, and runs inference billed to the victim's subscription. For OpenAI Codex, it says the tool validates stolen API keys with real requests from inside the victim's own network, so the check never touches the actor's infrastructure. I read that table the way a locksmith reads a burglary report.

My reading: the important thing about this loot is how little separates theft from use. An AI key needs a prompt, and the meter runs on someone else's account. The same operation can steal the key, check the balance, and start spending it.

Then the proceeds go back into the machine. The actor deploys the scan worker as an AWS Lambda in a stolen-credential account, and CloudSEK's line for that row is the one to put on a wall: "Victims fund the campaign that hit them." Of nine live Telegram bot tokens in the actor's kit, CloudSEK says eight traced back to victims.

## "Just patch"

Patching closes the entry point. It is the necessary first move.

For a server already breached, recovery has to reach beyond the app. CloudSEK's remediation guidance says: "Because stolen credentials work independently of the vulnerable app, patching alone is insufficient." Its first instruction after patching is to assume every environment variable and secret file on the host is compromised, and rotate. The report also describes the actor appending its own SSH public key to a compromised account's authorized_keys, so access outlasts the bug.

The report makes a comfortable escape route look worse too: removing static keys. Its cloud-identity section describes the actor stealing temporary AWS credentials and Azure managed-identity tokens. A secrets-manager credential readable by the app let it pull the vault's contents. My objection is to giving an internet-facing process so much authority that one breach opens the rest of the estate. CloudSEK recommends tightly scoped roles, per-app secrets and isolation between applications.

I would keep the public logs. The feed that helps this actor find domains also lets domain owners watch for unauthorized certificates. Concealing the announcement would leave the vulnerable app, its readable secrets and its cloud permissions in place.

## Where to look today

If your internet-facing app was vulnerable to CVE-2025-55182 during November 2026, follow the report's recovery guidance: patch, assume its environment variables and secret files are compromised, and rotate exposed credentials. Audit cloud identities and AI-platform usage as well as authorized_keys. The bill and the backdoor can survive the software update.

CloudSEK published the comment on the key the actor reused across victims: "bluelocale-foothold." A cheerful little name, sitting in a text file until someone greps for it.
