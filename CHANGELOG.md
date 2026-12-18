# ScanLive Sweep changelog

## 0.4.10

- New warning: SDR#'s Band Plan can change the mode and step by itself as the frequency moves (its options "Show on spectrum" and "Auto update radio settings", both on in a fresh SDR#). When a scan starts with both ticked, the side panel says "Band Plan auto-update is on"; hover it for what to untick.
- The scanner now applies a channel's mode again after tuning to it, so its mode wins over Band Plan's on every hit.
- Frequencies are shown in full, in MHz, in Scanner Channels and Scanner Log: 155.93125 instead of 155.9313. The side panel and the Scanner Activity read-out show the full frequency too. Nothing stored has changed: the lists used to round what they showed.
- Edit ranges: the Audio filter heading's tooltip now says what Off costs a voice recording (a DC offset and no de-emphasis, so AM sounds lopsided) and that Off suits DSD+ and other decoders.
- Corrected the 0.4.9 note below: the Snap tick did come back; it was not hidden.

## 0.4.9

- Fixed: after a scan, SDR#'s frequency could jump back to the step grid when you tuned by hand, even with Snap unticked. If Snap was on when Scan was pressed, the scanner ticked it again at Stop, also when you had unticked it in the meantime. With Snap ticked, SDR#'s up and down buttons snap the frequency to the step grid before they move it. The scanner now switches Snap off only for the instant it sets a frequency and leaves it as it found it.

## 0.4.8

- New: type a channel in by hand. In Scanner Channels the plus button now offers two choices: "Save the current frequency" (what it did before) and "Type a channel in...", which opens a small form for the frequency, name, mode, bandwidth, group and an optional sub-tone. A frequency that is already in the list is refused with a note.
- The Scanner Channels and Scanner Log tabs have the same new look as the Edit windows: the table sits in a rounded card, the headings are small capitals, the filter is a rounded box and the buttons use the graphite colour.
- In Scanner Channels the Enabled tick is now a switch (click it, or press Space), and the mode is a round pill in both tabs.
- Nothing about what the tabs do has changed: sorting, filtering, editing, right-click, import and export work as before.
- The right-click menu, and every drop-down list (Mode, Profile, the lists in Configure and in Edit ranges), are now round-cornered cards with a soft highlight and a drawn tick. They follow the dark theme too: the drop-down lists used to stay white.
- Scanner Channels shows step and bandwidth in kHz ("12.5 kHz"), the same as the Edit ranges window. Type a value in kHz; a whole number of Hz such as 12500 is still understood.
- The Scanner Activity toolbar matches the other two tabs: white button groups on the grey page.
- Configure > Detection: the Noise floor list now reads "Per channel" and "Per frame"; the longer text was cut off. The tooltip still explains both.
- The X (delete) icon is redrawn with the same line weight as the other toolbar icons.
- Fixed: in Scanner Channels, clicking the Bandwidth, Step, Frequency, Start, Stop or Hits heading sorts by value. They sorted as text, so 200 kHz came before 25 kHz.
- Fixed: a value that is refused in Scanner Channels keeps what you typed and its red note until you correct it. Both used to vanish within half a second.
- Fixed: the "Only for a tone" prompt accepts an empty box, as its caption says (empty = any signal).
- Fixed: in Edit ranges, two quick clicks on a switch now switch it twice; the second click was dropped.
- Tidied: code that nothing used any more has been removed, and the Edit ranges window shares its table drawing with the other windows.

## 0.4.7

- The Edit ranges window has a new look, matching Configure: a search box, a Show filter (all, switched on, switched off), labelled Import, Export, Add preset and New range buttons, and the ranges in one clean table.
- Each range has a switch, its frequencies as one "from – to" span in MHz, and its mode in a plain round pill.
- Step, Mode, Bandwidth and Audio filter have an arrow that lists the usual values, and you can still type your own: double click a value, or just start typing. Step and bandwidth are in kHz (12.5, 8.333); the frequency span is typed as 118 - 137.
- Hover a row for Duplicate and Delete. Delete now asks first.
- A value that cannot be used is refused and the range keeps what it had, with a note at the bottom of the window.
- The Edit profiles window has the same new look. Profiles are listed on the left, with a Startup pill on the one SDR# starts with. On the right are the chosen profile's name, scan mode, Trigger, Hyst, Detect and Wait, a "Start SDR# with this profile" switch, and its ranges with a switch each, a search box and a Show filter (all, in this profile, not in it).
- Ranges are now added, changed and deleted in one place: the Edit ranges button in the Edit profiles window opens the Edit ranges window.
- Double-clicking a range tile in the side panel opens the Edit ranges window with that range selected. The old single-range editor is gone.
- The small prompts (name a channel, save a profile, attenuation, tone) and the update window have the same new look. In the prompts, Enter is OK and Escape is Cancel.
- The Update button stays at the top of the side panel after you choose Later.

## 0.4.6

- While scanning, the frequency at the top of SDR# now behaves as it does in Frequency Scanner: it shows the middle of the slice of band being scanned, so every group of digits changes as the scan moves, and the tuning line stays in the middle of the spectrum. The 0.4.5 version, which crept along one channel at a time, is gone.
- It can be switched off: Configure > Display > While scanning. Off, the tuning line stays where the last channel left it and the kHz digits hardly move, as before 0.4.5.

## 0.4.5

- While scanning, the whole frequency at the top of SDR# now moves: the display steps through the channels being scanned. Before, only the MHz digits moved and the kHz digits stayed at the last channel stopped on. Detection is unaffected, and the scan is as fast as before (0.13 to 0.14 s per pass on the test set-up, before and after).
- The Update button stays at the top of the side panel after you choose Later, instead of disappearing until SDR# is restarted.

## 0.4.4

- The Mute option on each range has been removed. There is one switch again, for everything: Configure > Scanning > Mute the audio while scanning. On: muted while scanning, opens on a signal. Off: never muted.
- The unmute delay applies to every range again.

## 0.4.3

- Mute follows the range being scanned: the audio is muted while the scanner is on a range with Mute ticked and open while it is on a range without. When both kinds are scanned together the audio opens and closes as the scanner moves between them, several times a second.
- A range with Mute off opens its audio the instant a signal is found, with no unmute delay, so a decoder such as DSD+ gets a short digital burst from its start. The unmute delay still applies to muted ranges.
- Moving from an open range to a muted one mutes at once. Before, the mute delay was longer than the time spent on each part of the band, so the mute never happened.

## 0.4.2

- A channel can be given a sub-tone (CTCSS). The scan then stays on it only when that tone is on the signal; a signal with another tone, or with none after about 2.5 seconds, is passed over and is not logged or recorded.
- Set it in the Channels tab (the new Tone column), or right-click a channel in Scanner Activity and choose "Only for a tone". If a tone is on the channel at that moment it is filled in for you.
- A typed tone becomes the nearest standard one (241 becomes 241.8). Leave it empty for any signal.
- Mute: each range's Mute option now works on its own. Before, it did nothing unless "Mute the audio while scanning" was also switched on in Configure. That switch now only covers channels that belong to no range.
- After a signal, the wait time follows that channel's own range.

## 0.4.1

- Dragging the ranges section taller or shorter is smooth: a line shows where the list will end and the panel is redrawn once when you let go. Before, the whole panel was laid out on every mouse movement and lagged seconds behind.
- When the Scanner Activity window is narrow, the card that stays is Full scan (the time per pass), not Hop.

## 0.4.0

Updates
- The Update button now opens a window that shows what is new and asks: Update now, Later, or Skip this version.
- Configure > Updates has a Go back button that puts back the version the last update replaced.
- An update that cannot work now says why instead of failing silently: SDR# in a protected folder such as Program Files, a download that stalls, SDR# that does not close.
- Updates work when the Windows user name or the SDR# folder has accents, a percent sign or other unusual characters.
- The downloaded files are removed after an update.
- The download shows its progress, and clicking the button again cancels it.
- Libraries an older version left behind are removed by the update.
- Two SDR# open at once no longer share one download.

Scanning
- A stopped or paused scan now costs almost nothing. Before, the plugin kept analysing the whole spectrum about 300 times a second with nobody reading the result.
- The scan steps as soon as each spectrum is ready instead of waiting for a low-priority Windows timer. This is aimed at the slow scan with the SDR# window maximised.
- Auto mode: a correct AM or NFM decision is no longer undone a moment later; a weak signal is tested again, up to four times, instead of once; the test no longer counts noise from a carrier that dropped, or samples from the previous channel.
- Auto mode no longer reads the previous band's spectrum when you step to a channel by hand.
- The plugin is on from the moment SDR# starts, so the scan hotkey works before the panel has been opened.
- Sample blocks that are going to be thrown away after a retune are no longer copied first.
- A spectrum is never read while it is being rewritten: the scan waits for the next one instead.
- Sub-tones 150.0 and 151.4 Hz can now be reported (they were too close together for the old test).
- None of this changes how a channel is judged active: the level, floor, Trigger, Hyst and Average maths are untouched.

Recording
- Two hits on one channel in the same second no longer share a file, and a very long channel name can no longer cut the time out of the file name (which made each hit overwrite the last).
- A disk that fills up or disconnects can no longer close SDR#.
- A hit too short to keep no longer leaves empty day, group and channel folders behind.

Files
- The lists are saved by a background thread, and only the ones that changed, so a slow disk or virus scanner cannot stall the scan.
- Imports cope with spreadsheet files that use semicolons and comma decimals (145,5;Tower).
- A range name containing | keeps its place in profiles, and a profile can be called Name.
- SDR# closes promptly when the log folder is on a network share that has gone away.
- Webhook alerts give up after 8 seconds and never queue up behind a dead address.

Screens
- Configure and the side panel are rebuilt on their own rounded controls. The old hidden controls that were kept in step behind them are gone, and so is the work the side panel did every half second for things no longer shown.
- Number boxes: Up and Down keys, the mouse wheel when the box has the focus, and hold minus or plus to repeat.
- Dropdowns: Up and Down keys change the choice.
- Range tiles: Tab to the list, arrows to move, Space to switch a range, Enter to edit it.
- A long note at the bottom of a card no longer pushes that card's number boxes out of line (the Audio page).
- The Channels filter fills the list once after you stop typing, not on every key.
- The levels strip scales on high-DPI screens.
- The Log window's Totals view updates its rows in place after a hit instead of rebuilding the whole list.
- The old hidden layout behind Configure and the side panel has been removed.

Other fixes
- Number boxes accept 12.5 and 12,5 on any PC, and store what they show.
- Clicking a range tile just after the range list changed no longer switches the wrong range.
- Switched-off buttons and switches in Configure now look switched off.
- Configure shows the current "follow zoom" state when reopened, and the keys page names the right shortcut in "same as".
- The lists are saved every 60 seconds by the clock, not by a count that slowed down with the scan.

## 0.3.9

- Configure: switching between pages is now quick. Going back to a page took up to two seconds; it now takes about a tenth of a second. The first visit to a page in a session still takes up to a second while it is built.
- Configure opens a little faster again.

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
