---
title: "Fed Up With Scattered Dev News, I Built One Source of Truth — and Shipped It to All Platforms"
date: 2026-12-03
description: "Skimbyte — a daily, skimmable developer-news brief — is live on Google Play and the App Store from a single Compose Multiplatform codebase that also runs on desktop and the web. The demo mode that makes a fresh clone run with zero setup, the runnable design system, and what store review actually taught me."
image: /img/blog/skimbyte-one-codebase-two-stores.svg
image_alt: "Skimbyte banner — a feed of daily developer-news summaries beside chips for the five targets one shared Compose UI ships to: Android, iOS, desktop, web as Wasm and JS"
author: Akshay Sharma
repo: RedigitSoft/Skimbyte
repo_cta: "If **Skimbyte** becomes part of your morning coffee — or the codebase helps you ship your own Compose Multiplatform app — a star on GitHub is the easiest way to say thanks."
tags:
  - kotlin multiplatform
  - compose
  - android
  - ios
  - open source
  - side project
keywords:
  - kotlin multiplatform app store
  - compose multiplatform production app
  - developer news app
  - roborazzi screenshot testing
  - kmp demo mode
  - navigation 3 adaptive layout
---

Keeping up with developer news had become its own job: forty open tabs, three newsletters I skim the subject lines of, and release notes I find out about a month late. I wanted the opposite — one short brief a day, written to be *skimmed*, with a link to the source when something earns a deeper read. So I built [Skimbyte](https://skimbyte.com), and as of late November it's live on [Google Play](https://play.google.com/store/apps/details?id=io.redigit.skimbyte) and the [App Store](https://apps.apple.com/app/skimbyte/id6832336017) — Apache-2.0, with [the whole client on GitHub](https://github.com/RedigitSoft/Skimbyte).

The part I'm most pleased about isn't the app. It's that both store builds, the desktop installers, and the web app all come from one Kotlin codebase — and that you can read every line of it.

## One codebase, honestly

"Kotlin Multiplatform" demos usually share the business logic and quietly rewrite the UI per platform. Skimbyte doesn't: the screens themselves — onboarding, the feed, post detail, bookmarks, account, settings — live in `commonMain` as Compose Multiplatform code, and the same composables render on Android, iOS, desktop (JVM), and the web as both Wasm and plain JS. The platform directories are thin: an `expect`/`actual` here and there for things like opening a mail client, which genuinely is different on every platform (Android wants an `ACTION_SENDTO` intent; the JVM wants `Desktop.mail()`; a browser just needs `mailto:`).

Layout is where multiplatform UI goes to die, so the rule from day one was: no hardcoded breakpoints, ever. Every screen is built on the material3-adaptive APIs with Navigation 3's list-detail scene strategy, which means the same code that stacks into a single column on a phone spreads into list-plus-detail on a desktop window, a foldable, or a resized browser tab. Writing it this way from the start was maybe twenty percent more effort than phone-first. Retrofitting it would have been a rewrite.

## Demo mode, or: how to open-source half a system

The content service behind Skimbyte is closed-source, which poses a question for an open-source client: what does someone get when they clone it? The answer I settled on: everything. If no backend URL is configured, Koin swaps the network layer for a demo module backed by bundled sample data, and the entire app runs — every screen, every platform — on a fresh clone with zero setup. No API keys, no server, no `local.properties` scavenger hunt.

It started as a courtesy for contributors and turned into the thing I use most: UI work against instant, deterministic data, and previews and screenshot tests that never touch the network. If you're open-sourcing a client whose backend can't come along, I'd now call a first-class demo mode non-negotiable — a repo that only compiles is documentation; a repo that *runs* is a reference.

## A design system you can run

Skimbyte is meant to be a codebase people learn from, so the design system isn't a wiki page — it's a runnable module. `designsheet` is a catalog app (desktop and web) with an entry for every shared component and token, and the house rule is that no component changes without its catalog entry changing in the same commit. Roborazzi screenshot goldens sit on top, so a drift in a card's padding fails CI as loudly as a broken unit test.

The same discipline applies down the stack: every composable gets light and dark previews, state is hoisted into ViewModels exposing immutable `StateFlow`s, and the shared tests run on every target — JVM, Android, iOS simulator, and both web flavours. When the Play review asked for an in-app contact page, the ContactScreen went in with its catalog entry, previews, UI tests, and goldens in one change — the rule held even under deadline pressure, which is when rules earn their keep.

## What store review actually taught me

Both stores approved a Compose Multiplatform app without blinking — nobody cares what the UI is written in. What they do care about surprised me more:

- **Google Play rejected the first News-category build** for not having contact details *inside the app* and on the website. Fair, honestly. The fix — a contact screen with a visible email and a working "send email" button — meant implementing mail-client launching across all five platforms, which is how a policy rejection turned into the week's most multiplatform feature.
- **Account deletion is table stakes now.** Delete-my-data had to work end to end — not a settings deep-link, a real cascade — before either listing went live. Build it before review asks.
- **The App Store approved without Sign in with Apple**, which I'd been bracing for since the app offers Google and GitHub sign-in. I'm not counting on that holding for future updates.

## The quiet parts

No ads, no analytics, no tracking. Sign-in is optional — the feed works signed out; an account only exists to sync bookmarks across devices. The desktop apps (DMG, MSI, DEB) are packaged by the same CI that runs the tests, and the web build is just another target of the same Gradle project.

---

*Skimbyte is on [Google Play](https://play.google.com/store/apps/details?id=io.redigit.skimbyte) and the [App Store](https://apps.apple.com/app/skimbyte/id6832336017), the web and desktop builds are linked from [skimbyte.com](https://skimbyte.com), and the client source is at [github.com/RedigitSoft/Skimbyte](https://github.com/RedigitSoft/Skimbyte). Clone it with no setup and it runs on sample data — that's the point.*