# SoupOS | Architecture detail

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
