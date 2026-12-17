<p align="center">
  <img src="assets/wadenet-v04-cover.jpg" width="100%" alt="WadeNet: Pending QA. Patch holds a QA stamp in a late-night review room, with 30:00 on the terminal.">
</p>

# WadeNet: Pending QA

[![Windows x64 preview · Offline · Release pending QA](assets/v04-status.svg)](https://github.com/remicks/WadeNet/releases/tag/v0.4)

> **BUILD SUCCEEDED.**
>
> That was the easy part.

You have **30 minutes** to start the apocalypse. You have one terminal, 16 fake pull requests, and three human testers who were all told this was a quick favor.

**[Download the Windows demo](https://github.com/remicks/WadeNet/releases/download/v0.4/WadeNet-Pending-QA-v0.4-Windows-x64.zip)** · [Release notes and SHA-256](https://github.com/remicks/WadeNet/releases/tag/v0.4) · [Original browser edition](https://github.com/remicks/WadeNet/releases/tag/v0.3)

Extract the entire ZIP, keep the files together, run `WadeNet.exe`, then type `help`. No install, account, or internet. The Windows executable is unsigned. This is an early preview: the gameplay was exercised in cloud Chromium and the Windows package was verified, but native Windows launch has not been independently tested.

## What passes for a day at WadeHub

- **Make a case for the end of the world.** Pick a plan, get a build to go green, and decide which changes to put through review.
- **Embarrass a Git client.** `git status` and `gh pr list` work the way your fingers expect, against a completely fake repository. What you try changes what gets filed against you.
- **Survive three rounds of human QA.** Get done early and watch the tester feed find new definitions of “unexpected behavior.”
- **Read `patch-notes`.** Management would prefer you didn't.

![Actual v0.4 game showing the WadeHub terminal, a passed supporting check and the beginning of the human QA queue.](assets/wadenet-v04-gameplay.png)

## Internal reports nobody meant to commit

| Record | Excerpt |
|---|---|
| [Release gates](config/takeover-gates.yml) | The big red button is disabled for several excellent reasons. |
| [Incident 0001](incidents/0001-staging-down.md) | The 404 that saved the world. |
| [Incident 0125](incidents/0125-merge-complete.md) | The merge finished. So did the repository. |
| [QA report](qa/RELEASE-GATES.md) | The Cancel button still clips at 125%. |
| [Terminal capture](logs/staging-boot.txt) | Coffee: PASS. Everything depending on coffee: PENDING. |
| [Legal hold](legal/SIDE-EFFECTS.md) | Extremely fake correspondence about side effects. |
| [Changelog](CHANGELOG.md) | Stock was up until someone opened this file. |

![Illustration of Patch drinking coffee while testers examine an empty repo filing cabinet.](assets/wadenet-merge-incident.jpg)

*Illustration: Incident 0125, moments after somebody said “I think it’s safe to merge.”*

WadeNet is a fictional offline puzzle comedy. Nothing typed here executes real commands, connects to GitHub, or touches any actual repository. The scary part is how many of these meetings feel familiar.
