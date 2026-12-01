---
title: "The Six-Hour Wait"
description: "A six-hour hold kept a backdoor off WordPress sites in November, while a plugin with 5.5 million installs was attacked six days after its fix. Wait by default; earn speed."
pubDate: 2026-12-01T13:03:54-08:00
kind: "essay"
tags: [technology, security, software, policy]
---

Air WP Sync shipped four releases on 22 November, versions 2.9.1 through 2.9.4, and every one of them carried a backdoor. The code called a server at tascredit-pay.com and ran whatever PHP came back through `eval()`. Five more plugins from the same developer got the same treatment, and [Wordfence](https://www.wordfence.com/blog/2026/11/supply-chain-compromise-backdoors-six-wp-connect-plugins-blocked-by-wordpress-orgs-release-hold/) counts more than 3,600 active installations across the six.

The update system kept them back. The backdoored versions were "never released to sites," Wordfence says, and all six plugins were closed on WordPress.org that evening.

A waiting room did that. If you run auto-updates, the question worth asking is which of your updates sit in one, because the same week a plugin with 5.5 million installs was being exploited, and its fix had been public for six days.

## The room

In his [5 June announcement](https://wordpress.org/news/2026/06/pts/), Matt Mullenweg wrote: "Our update system currently distributes every plugin and theme release as soon as a developer presses the button." The fix was a cooldown, "up to 24 hours" at first. By 9 September the Plugins Team's [own post](https://make.wordpress.org/plugins/2026/09/09/automated-security-review-for-plugin-releases/) put it "currently at 6 hours," covering one-click updates from the dashboard. During the wait, several AI models and Jetpack Scan read each release, and a high risk score blocks it automatically.

Mullenweg named the bet in that June post: "I believe 2026 will be a year of tension between two approaches: updating as quickly as possible to stay secure, and holding back on updating to stay secure."

November was not the room's first catch. The September post describes a 28 July backdoor in a plugin with around 20,000 active installs. It never reached the update API, and the plugin was closed 26 minutes after Wordfence notified the team.

## The same week, outside it

On 25 November, [Patchstack's telemetry](https://patchstack.com/articles/critical-wp-rocket-rce-cve-2026-125812-under-active-attack/) logged the first attempt to exploit CVE-2026-125812, an unauthenticated remote code execution flaw in WP Rocket, a caching plugin Patchstack counts at 5.5 million installs or more. By 26 November the attempts had become automated campaigns, with tens of thousands blocked in a single day. The vendor identifies versions 3.15 through 3.24.1 as affected when either CSS-background lazy loading or self-hosted Google Fonts is enabled.

Version 3.24.2 was already out. WP Rocket's [own changelog](https://wp-rocket.me/changelog/) dates it 19 November: six calendar days before the first attack. The patch preceded the attack; this was no race in which the attacker beat its release.

And the patch went out under a quiet label. The whole security entry for 3.24.2 reads "Security: Improve validation of cached CSS, font and preconnect files." That entry names no CVE or severity. Even after you update, Patchstack warns, the fix "does not remove files an attacker already planted."

WP Rocket's [update guide](https://wp-rocket.me/docs/updating-wp-rocket/) describes its own update system and downloads from customer accounts. This is a vendor-run channel, outside the WordPress.org release review.

## When waiting costs

Waiting suits a suspicious package. A security fix is the opposite case, and every hour it waits is an hour the attacker holds the diff. A commenter on the Plugins Team's September post asked: "What is the reason for a 6-hour delay, even after the checks all pass?" The team itself says "the score measures risk, not intent." A low score is no guarantee that a release is safe.

Grant all of it. Six hours of exposure on a fix for an actively exploited bug is a real cost.

I favor keeping the hold because the WP connect case shows its benefit directly: the delay and automated block stopped distribution. WP Rocket shows a separate problem: attacks can arrive after a fix exists. The dates establish that sequence, but give no measure of patch uptake or why particular sites remained exposed. Removing the directory hold would not address a vendor-run channel.

## Who should hold the wait

Developers who run their own cooldown know the trade. pnpm's documentation says that "since malware is usually detected quickly, delaying updates by 24 hours will most likely prevent you from installing a bad version," and its [`minimumReleaseAge`](https://pnpm.io/supply-chain-security) defaults to 1,440 minutes. The registry "usually removes the affected versions within hours." That age rule treats a backdoor and a security fix alike.

WordPress.org already combines a delay with code review and a team that can investigate. I would put an expedited lane there: an author marks a security fix, automated checks screen it, and a reviewer can authorize early distribution. High-risk findings still block it. That is a proposal, with staffing costs and missed detections to reckon with; a security label alone should earn nothing.

For anyone running WordPress, the practical step is small. Find out which of your plugins come from the directory and which pull updates from a vendor's own server. Directory updates pass through the hold. Vendor updates follow the vendor's policy. For WP Rocket, use its [security advisory](https://wp-rocket.me/docs/wp-rocket-security-advisory-and-mitigation-steps-for-cve-2026-125812/) to check the installed version and affected settings; the advisory also explains what to do when a license has expired.

The changelog offers one sentence. The vendor's advisory now supplies what that sentence lacks: the affected settings, the fixed version, and a workaround.
