# Nook

<p align="center">
  <img src="Sources/NookApp/Resources/AppIcon.png" alt="Nook" width="128">
</p>

<p align="center">
  <strong>Break reminders in the macOS menu bar</strong>
</p>

There’s a small difficulty with writing an application to remind me to get up from my desk. I’m quite capable of getting up from my desk without being reminded.

Suppose I get back from lunch and the first thing I see on my Mac is a suggestion that I take a break. What have I just been doing?

Nook is my attempt at a break timer which gives me credit for the breaks I take of my own accord. The setting I’d try first is the idle reset.

> Nook is in early alpha. You’ll need to build it from source, and the interface and setup instructions may change.

[Quick Start](#quick-start) · [What Nook Is](#what-nook-is) · [Why Nook Exists](#why-nook-exists) · [What It Feels Like](#what-it-feels-like) · [Current Capabilities](#current-capabilities) · [Repository Map](#repository-map) · [Contributing](#contributing) · [Support](#support)

## What Nook Is

It’s a SwiftUI app in the menu bar. I can ask for a little notice before the break window comes up. I generally want enough time to finish the sentence I’m in the middle of.

## Why Nook Exists

It seems a bit much to have to open an account, take out a subscription or tell a server when I last got up from my chair in order to be reminded to do it again. I can keep the necessary information on the Mac.

## What It Feels Like

It occurs to me that in the course of demonstrating Nook to somebody I’m quite likely to put the application I’m showing them in full screen. If I’ve asked Nook to wait until I come out of full screen, I’m in for a fairly uneventful demonstration. Have a look at the smart pause setting if you’re wondering where your reminder’s got to.

## Current Capabilities

| When | What I can do |
| --- | --- |
| At login | Start Nook automatically and set office hours. |
| Before a short or long break | Get a heads-up, put the break off or skip it. |
| During a break | End it early. |
| Between breaks | Pause and resume the clock from the menu bar. |

The part that works out when I’m next due a break is in `NookKit`. The settings are versioned JSON.

## Quick Start

I haven’t put together a release you can download yet. To try the app you’ll need a Mac running macOS 13 or later and a current Swift toolchain. I’d install the full Xcode if you intend to run the tests as well.

From the directory with the Swift package, build Nook with

```bash
swift build
```

Run the app:

```bash
swift run Nook
```

Force starter setup during local development:

```bash
NOOK_FORCE_ONBOARDING=1 swift run Nook
```

Run tests:

```bash
swift test
```

`swift test` currently expects a full Xcode installation in this repository's setup.

## Known Limitations

In case the presence of a `packaging/` directory has sent you looking for a download, I haven’t got that far yet. There’s no packaged release, notarized build or Homebrew formula. You’ll have to build from source. I’ve yet to put screenshots in here and there’s some tidying up to do on the tests for contributors.

## Repository Map

- `Sources/NookApp/`: macOS app shell, menu bar UI, windows, and app coordination
- `Sources/NookKit/`: scheduler, models, persistence, and platform integration
- `Tests/`: scheduler, persistence, and app test coverage
- `docs/`: release and supporting project docs
- `packaging/`: macOS packaging assets and helper scripts

## Contributing

For a bug in the timer I’d be grateful for two figures in the GitHub issue, how long you were away and how long you’d set the idle reset for. Feature requests go there too.

[Contributing to the scheduler, the Mac app and the docs](CONTRIBUTING.md)

## Support

[SUPPORT.md](SUPPORT.md)

## Privacy

Settings stay in Application Support on your Mac. Nook sends nothing to a server.

## Roadmap

| When | What I’d like to get to |
| --- | --- |
| Near term | Keyboard access, labels, the reminder and break windows, timing and a simpler way to contribute |
| Later | Pause during meetings and videos, AppleScript or Shortcuts, Focus Filters and a notarized download |

## License

Nook is available under the [MIT License](LICENSE).
