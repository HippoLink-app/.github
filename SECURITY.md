# Security policy

HippoLink takes the security of our sellers' data and marketplace connections seriously. If you believe you have found a security vulnerability in HippoLink, please tell us privately so we can fix it before it is exploited.

## How to report

Email **security@hippolink.app**. The address reaches more than one person on our team.

Please include:

- What you found and where (URL, API endpoint, app or extension version)
- Steps to reproduce, or a proof of concept
- The impact as you understand it: what an attacker could read, change or take over
- Your name or handle, if you want credit

For [ng-collector-vision](https://github.com/HippoLink-app/ng-collector-vision), our public repository, you can also use GitHub's **Report a vulnerability** button on the repository's Security tab.

Please do not report security issues through public GitHub issues, Discord, social media or general support.

## What to expect

| Step | Target |
| --- | --- |
| We acknowledge your report | Within 3 business days |
| We confirm whether it is a vulnerability and tell you its severity | Within 10 business days |
| We fix it and tell you when it is fixed | As fast as severity allows; we will keep you updated at least every 2 weeks |

We ask that you give us 90 days from your report, or until a fix ships if that is sooner, before disclosing the issue publicly. We are happy to coordinate a disclosure date with you and to credit you, if you wish, once it is fixed.

We do not currently run a paid bug bounty program.

## Scope

**In scope**

- `hippolink.app` and its subdomains, including the HippoLink web app, storefronts, buylists and kiosks
- The HippoLink public API
- The HippoLink browser extension
- The HippoLink Shopify app
- Code in HippoLink-app repositories on GitHub

**Out of scope**

- Third-party marketplaces and services we connect to (TCGplayer, ManaPool, CardTrader, Shopify, Square, eBay and others). Report issues in their platforms to them directly.
- Social engineering, phishing or physical attacks against our staff, our sellers or their customers
- Denial of service, load testing, or anything that degrades the service for others
- Spam, or automated submission of forms
- Reports from automated scanners without a demonstrated, exploitable impact
- Missing best-practice headers or settings with no demonstrated impact

## Safe harbor

We will not pursue legal action against, or ask law enforcement to investigate, anyone who researches and reports a vulnerability in good faith under this policy. Good faith means you:

- Test only against accounts and stores you own, or have the owner's explicit permission to test
- Stop as soon as you reach data that is not yours, do not keep or share it, and tell us what you accessed
- Do not modify or delete data, or interrupt service, beyond the minimum needed to show the issue
- Do not use the vulnerability for any purpose other than reporting it to us
- Give us reasonable time to fix the issue before disclosing it

If you are unsure whether something you want to do is covered, ask us at security@hippolink.app first.

## How we handle reports

Every report is triaged under HippoLink's internal incident response plan. A report of a vulnerability being actively exploited, or of exposed customer data, is handled as a security incident at once.
