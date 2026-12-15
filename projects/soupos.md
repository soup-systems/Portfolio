# SoupOS | My daily-use Android launcher

I built SoupOS in Kotlin and Jetpack Compose to control things I do dozens of times a day: finding apps, arranging widgets, controlling music, and checking my schedule. I use it on my own phone, so an extra tap or an awkward transition is a real cost.

## Architecture

```mermaid
flowchart LR
    A["Android app, widget and media APIs"] --> B["Launcher state"]
    C["Layout and preferences"] <--> B
    B --> D["Compose home, widgets and search"]
    D -->|User actions| B
```

[More detailed architecture, Dec 7 baseline](soupos-architecture.md)

## Evidence and live demo

On a development branch, search across 600 app labels went from 42.8 to 18.9 microseconds in a host benchmark. Mixed-script normalization regressed from 142 to 208 nanoseconds. Neither result measures responsiveness on the phone. The live demo uses the installed build: launch through search, return Home, and check music or the schedule without opening another app.

## Milestones

- Put the launcher into daily use on my phone.
- Built a maintainability-focused refactor on a separate branch. One checkpoint reported 1,416 passing host tests and both APK builds; not an on-device benchmark or a release.

## Three-month objectives

Keep the version I like stable. Fix regressions I encounter in daily use rather than adding features to hit a milestone. On the phone, verify preset schedules, animation smoothness, and interactions such as filters during transitions.
