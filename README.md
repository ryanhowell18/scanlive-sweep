# ScanLive Sweep

A fast scanner plugin for [SDR#](https://airspy.com/download/). It checks every channel inside an 8 MHz block at once from one spectrum frame, then hops to the next block, so a wide band is covered in a few hops instead of one channel at a time.

![The side panel, light and dark](docs/side-panel.png)

## What it does

- Scans your own ranges, on and off with one click each, also while scanning.
- Stops on a signal, opens the audio, waits for a reply, then moves on.
- Logs every hit and can record each one to its own WAV file, named the way you choose.
- Lockouts, temporary or permanent, from the graph, the log or a hotkey.
- Attenuation per frequency, for a channel that sits next to a strong neighbour.
- Profiles: whole set-ups, saved and recalled.
- 8.33 kHz airband grid, CTCSS tone lockout, alerts with a sound or a webhook.
- Updates itself: it checks here for a newer release when SDR# starts.

![The Configure window](docs/configure.png)

## What you need

| Item | Requirement |
| --- | --- |
| PC | Windows 10 or 11, 64-bit |
| SDR# | The 64-bit "next" build, 1922 or newer (the .NET 10 one) |
| Receiver | Airspy R2 or Airspy Mini. Others that SDR# supports should work but are untested. |

## Install

1. Download the latest `ScanLive-Sweep-x.y.z.zip` from [Releases](../../releases/latest).
2. Close SDR#.
3. Copy the `Plugins\SDRSharp.Scanner` folder from the zip into your SDR# folder.
4. Start SDR# and choose **Plugins > Navigation : ScanLive Sweep** from the main menu.

The full guide, from a PC with nothing installed to a working scan, is in the [user manual (PDF)](docs/ScanLive-Sweep-user-manual.pdf).

## Updating

From 0.3.7 the plugin updates itself. When a newer release is out, an **Update** button appears at the top of the side panel. Click it to see what is new and choose Update now, Later or Skip this version. Updating closes SDR#, replaces the plugin and starts SDR# again. From 0.4.0, Configure > Updates can also put the previous version back. Your ranges, channels, lockouts, profiles and settings are kept.

The check can be switched off in **Configure > Updates**, and nothing is installed without your click.

## What's new

See the [changelog](CHANGELOG.md).

## Feedback

Tell us what works and what you'd like next: [feedback form](https://docs.google.com/forms/d/e/1FAIpQLScaVsh2w4sru00JWNGEfw3WvNECvU2cB_KfID09W_gYNao8VA/viewform).
