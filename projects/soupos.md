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

<details>
<summary>Detailed architecture (Dec 7 source baseline)</summary>

A logical view of the December 7 source baseline (`e0c3e2f`). The boxes are responsibilities within one app, not separate services. This does not cover unpushed v0.18.3 or Meridian.

```mermaid
flowchart TB
    USER["User / Android HOME events"]
    subgraph APP["SoupOS application · one Android module"]
        direction TB
        UI["MainActivity / Cascade() · Jetpack Compose<br/>Navigation, settings, Flavors, typography, wallpapers, window filters"]
        subgraph CORE["Feature systems"]
            direction LR
            MODEL["LauncherModel · AndroidViewModel<br/>App catalog, folders, favorites, launch history<br/>LauncherState / StateFlow"]
            PRESETS["PresetController<br/>Manual apply, page protection, schedules<br/>Battery rules and restoration"]
            TERM["Terminal runtime and session<br/>Resolution, validation, execution<br/>Aliases, macros, completion"]
            WIDGET["WidgetController<br/>Widget IDs, binding, lifecycle<br/>Grid, resize, touch"]
            MEDIA["CascadeNotifications<br/>Notification and media session flows"]
            READOUT["Foreground readout components<br/>Battery, network, coordinates"]
        end
        PREFS["LauncherPreferences<br/>Shared StateFlow of Preferences<br/>Sanitize, merge, persist"]
        PRESETSTORE[("LookPresetStore<br/>Atomic JSON: presets, schedules,<br/>battery state and overwrite undo")]
        CONFIG[("Private SharedPreferences<br/>cascade")]
        HISTORY[("Local usage and recent-app stores<br/>launch_usage / recent_apps.json")]
        WSTORE[("Private SharedPreferences<br/>widgets")]
        HOST["AndroidTerminalHost<br/>Application callbacks and adapters"]
        DEVICE["AndroidTerminalDevice / TerminalSensorStream<br/>Diagnostics, sensors, device controls"]
        UI <-->|"state / actions"| MODEL
        UI <-->|"rules / results"| PRESETS
        UI <-->|"command input / output"| TERM
        UI <-->|"host / layout"| WIDGET
        UI <-->|"session flows / controls"| MEDIA
        UI <-->|"live readouts"| READOUT
        MODEL <-->|"read / edit"| PREFS
        PRESETS -->|"commit protected preset"| PREFS
        PRESETS <-->|"load / save"| PRESETSTORE
        PREFS <-->|"read / persist"| CONFIG
        MODEL <-->|"record / restore"| HISTORY
        WIDGET <-->|"layout state"| WSTORE
        TERM <-->|"execute / return results"| HOST
        HOST -->|"preference edits"| MODEL
        HOST -->|"preset application"| PRESETS
        HOST <-->|"device calls"| DEVICE
    end
    subgraph OS["Android framework and other applications"]
        direction LR
        APPS["LauncherApps, UserManager,<br/>app / Clock intents, HOME integration"]
        EVENTS["AlarmManager, boot / time events,<br/>battery broadcasts, lifecycle"]
        SYS["Connectivity, Wi-Fi, sensors,<br/>audio, torch, Settings.System"]
        PROVIDERS["AppWidgetHost, AppWidgetManager,<br/>third-party widget providers"]
        SESSIONS["NotificationListener / MediaSession<br/>optional user grant"]
        SIGNALS["Battery, LocationManager, ConnectivityManager<br/>foreground location subject to user grant"]
        ACCESS["Optional accessibility services<br/>shade shortcut / stock-folder capture"]
    end
    USER --> UI
    MODEL <-->|"discover / launch"| APPS
    PRESETS <-->|"alarms / events"| EVENTS
    DEVICE <-->|"device I/O"| SYS
    WIDGET <-->|"host / bind"| PROVIDERS
    MEDIA <-->|"observe / control"| SESSIONS
    READOUT <-->|"observe"| SIGNALS
    UI <-->|"explicit optional actions"| ACCESS
    classDef ui fill:#E8F5F2,stroke:#167A75,color:#14282F
    classDef logic fill:#FFFFFF,stroke:#167A75,color:#14282F
    classDef state fill:#F2EEF8,stroke:#61518C,color:#14282F
    classDef terminal fill:#EAF2F8,stroke:#326B95,color:#14282F
    classDef platform fill:#E7EEF1,stroke:#71878E,color:#14282F
    classDef storage fill:#FCF3E3,stroke:#9B681F,color:#14282F
    class UI ui
    class MODEL,WIDGET,MEDIA,READOUT logic
    class PRESETS,PREFS state
    class TERM,HOST,DEVICE terminal
    class CONFIG,HISTORY,PRESETSTORE,WSTORE storage
    class APPS,EVENTS,SYS,PROVIDERS,SESSIONS,SIGNALS,ACCESS platform
```

</details>

## Evidence and live demo

On a development branch, search across 600 app labels went from 42.8 to 18.9 microseconds in a host benchmark. Mixed-script normalization regressed from 142 to 208 nanoseconds. Neither result measures responsiveness on the phone. The live demo uses the installed build: launch through search, return Home, and check music or the schedule without opening another app.

## Milestones

- Put the launcher into daily use on my phone.
- Built a maintainability-focused refactor on a separate branch. One checkpoint reported 1,416 passing host tests and both APK builds; not an on-device benchmark or a release.

## Three-month objectives

Keep the version I like stable. Fix regressions I encounter in daily use rather than adding features to hit a milestone. On the phone, verify preset schedules, animation smoothness, and interactions such as filters during transitions.
