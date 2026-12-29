# Zora for Omarchy

A native [Omarchy](https://omarchy.org/) bar widget (`laszukdawid.zora`) for
[Zora](https://github.com/laszukdawid/zora) hands-free voice commands. Displays
the animated **Sonic Dawn** status mark in the Omarchy bar, lets you pause or
resume listening and toggle spoken replies with a click, and shows live
executions and transcripts in a native popup card.

![Zora for Omarchy](preview.png)

## Features

- **Animated Sonic Dawn indicator**: follows your active Omarchy theme, accent,
  urgent color, font, spacing, reduced-motion setting, and language live.
  - **Paused / stopped**: sun sets below the horizon and bars dim and collapse.
  - **Idle**: sun rests above the horizon with calm reflection bars.
  - **Listening**: sun lights up in the theme accent and bars ripple live.
  - **Running**: smooth left-to-right wave sweep across the bars while your
    coding agent works.
  - **Failed / degraded**: sun half-dips in the theme urgent color.
- **Quick controls**: left-click opens the popup card; right-click toggles
  Pause/Resume immediately.
- **Live popup card**:
  - Green/yellow **On / Paused** toggle pill and **Pause for 1 Hour** action.
  - **Speak Replies** toggle (`On` / `Off` / `Unavailable`) backed by
    `zorad settings set`.
  - Live **Executions**, **Transcript** (with color-coded **Me** / **Them** /
    **Mixed** speaker badges once calibrated), and **Voice** tabs.
  - **Voice (Me vs Them) calibration & settings** right in the popup:
    - Guided **Calibrate My Voice** / **Recalibrate** flow (auto-downloads the
      local WeSpeaker ONNX model, pauses Zora while recording, displays a live
      mic meter and speech progress bar, and auto-calibrates the match
      threshold).
    - **Only My Voice** toggle (`voice.commands`: `owner` vs `anyone`),
      **Match Threshold** slider (`0.10`–`0.80`), **Block While Media Plays**
      toggle, and two-step **Forget** action.
  - Per-execution **Trace** button (`zorad jobs trace <id> --wait` in a new
    Omarchy terminal) to watch live agent traces while running or jump straight
    into the interactive Pi/Claude session once finished (automatically shown
    when your installed `zorad` supports `jobs trace`).
  - Per-execution **Stop** button on active executions backed by
    `zorad jobs cancel <id>` (supports `queued` jobs as well once `zorad` is
    updated past v0.4.0).
  - **Restart Zora** action (`systemctl --user --no-block restart zora.service`).
- **IPC / Keybinding support**: control the widget or Zora from Hyprland with
  `omarchy-shell laszukdawid.zora <action>`.

## External Dependencies

This plugin is the Omarchy bar frontend for
[Zora](https://github.com/laszukdawid/zora) on Linux:

- **`zorad` and `zora-desktop`** (required): install Zora on Linux by running
  `task install` (or `packaging/linux/install.sh`) from
  [laszukdawid/zora](https://github.com/laszukdawid/zora#linux-arch--omarchy-ubuntu-2404-fedora)
  and enable the user service (`systemctl --user enable --now zora`).
  `zora-desktop` writes the live atomic status file at
  `$XDG_STATE_HOME/zora/status.json` (`~/.local/state/zora/status.json` by
  default).
- **`zora-speak`** (optional): enables the **Speak Replies** toggle with local
  Kokoro neural TTS (`zora-speak setup`).

To avoid a duplicate tray icon alongside this bar widget while keeping desktop
notifications, set `"tray": false` under `plugins.desktop.config` in
`~/.config/zora/config.json` (or `config.yaml`).

## Install

```bash
omarchy plugin add https://github.com/laszukdawid/omarchy-zora.git --enable
```

The widget defaults to the `right` bar section. Move it anywhere — including
into the tray drawer — with `omarchy bar move`:

```bash
omarchy bar move laszukdawid.zora --section tray
omarchy bar move laszukdawid.zora --section right
```

## Update

```bash
omarchy plugin update laszukdawid.zora
```

## Remove

```bash
omarchy plugin remove laszukdawid.zora
```

Removing the plugin leaves your `~/.config/zora/` configuration, models, and
`zora.service` untouched.

## Configuration

Per-widget options can be set with `omarchy bar set`:

```bash
omarchy bar set laszukdawid.zora statusFile "$HOME/.local/state/zora/status.json"
omarchy bar set laszukdawid.zora zorad "$HOME/.local/bin/zorad"
omarchy bar set laszukdawid.zora zoradConfig "$HOME/.config/zora/config.yaml"
```

| Option | Default | Description |
| --- | --- | --- |
| `statusFile` | `$XDG_STATE_HOME/zora/status.json` | Path to the atomic JSON status snapshot written by `zora-desktop` |
| `zorad` | `~/.local/bin/zorad` (or `PATH`) | Explicit path to the `zorad` binary |
| `zoradConfig` | `""` | Optional `--config` path passed to every `zorad` invocation |

### Background Activity Disclosure

- **Zero network access**: this plugin never makes network requests.
- **Event-driven status**: watches the local `status.json` file via Quickshell's
  `FileView` (with a 10s retry timer only while the file does not yet exist).
- **Popup-only history refresh**: while the popup card is open, runs
  `zorad commands --since 24h --json` and
  `zorad transcript --since 1h --last 15 --json` every 2 seconds. No history
  polling occurs while the popup is closed.

## IPC

```bash
omarchy-shell laszukdawid.zora toggle
omarchy-shell laszukdawid.zora open
omarchy-shell laszukdawid.zora close
omarchy-shell laszukdawid.zora pause
omarchy-shell laszukdawid.zora resume
omarchy-shell laszukdawid.zora togglePause
omarchy-shell laszukdawid.zora pauseHour
omarchy-shell laszukdawid.zora toggleSpeak
omarchy-shell laszukdawid.zora toggleOwnerOnly
omarchy-shell laszukdawid.zora setVoiceThreshold 0.40
omarchy-shell laszukdawid.zora calibrateVoice
omarchy-shell laszukdawid.zora cancelCalibration
omarchy-shell laszukdawid.zora forgetVoice
omarchy-shell laszukdawid.zora restart
omarchy-shell laszukdawid.zora trace <full-job-id>
omarchy-shell laszukdawid.zora cancel <full-job-id>
omarchy-shell laszukdawid.zora status
```

## Development & Testing

```bash
omarchy plugin validate .
node --test model_test.mjs
omarchy agent look plugin . --set previewState=idle
omarchy agent look plugin . --set previewState=listening
omarchy agent look plugin . --set previewState=paused
omarchy agent look plugin . --set previewState=failed
```

## License

[MIT](LICENSE) © Dawid Laszuk
