# ScanLive Sweep changelog

## 0.3.8

- Configure opens much faster. It took about ten seconds and froze SDR# while it opened; it now takes about two seconds the first time and about one second after that.
- Configure builds each page when you first open it, so the first visit to a page takes a moment.

## 0.3.7

- New look: the side panel and the Configure window are rebuilt as rounded cards in a graphite accent, in SDR#'s light and dark themes.
- Side panel: the state and Scan are at the top, and the ranges are tiles, two across. Click a tile to switch its range on or off, double click to edit it. A long list scrolls.
- Side panel: the Enabled switch and the Mode chip are gone. The scanner is always on, and Scan starts and stops it.
- Configure: settings are grouped under headings with a short hint under each. Number boxes have minus and plus buttons and show their unit.
- Recording: you choose the file name. Use the fields {date}, {time}, {freq}, {name}, {group} and {mode}, plus any text of your own, and an example shows the result.
- Recording: the standard file name now carries the date and the frequency, so a clip copied out of its folder still says when and where it was heard.
- Logging: click a field button to add it to the log fields, and an example line shows what one hit looks like in the file.
- Updates: the plugin checks GitHub when SDR# starts and offers an Update button in the side panel. Your ranges, channels, lockouts, profiles and settings are kept.
- New installs no longer add what they find to the channel list. Finds are logged and recorded only, unless you pick the mode "All, save new".
- Hysteresis is orange instead of yellow, and the Hyst and Trigger labels are tags that stay readable on a light theme.

## 0.3.6

- Scanner Log: click a column heading in the Totals view to sort by it, and click again to reverse.
- Scanner Log: two padlock buttons lock out the selected frequencies, temporarily or permanently.

## 0.3.5

- The plugin is now called ScanLive Sweep. The docked windows keep their titles, so SDR# keeps their places.

## 0.3.4

- Attenuation per frequency: a signal on that one frequency must be that many dB stronger to stop the scan.

## 0.3.3

- Scanner Activity: a Z1 / Z2 button chooses whether a zoom follows the channel being heard or stays under the mouse.

## 0.3.2

- Mute while scanning can be set per range.
- Scanner Activity: every bar stands on a stub, so a silent channel can still be clicked. A click steps through temporary lockout, permanent lockout and unlocked.

## 0.3.1

- Priority channels are removed. An enabled alert now fires on every hit.
