# What is new on the test channel

For everybody with **Get Test Versions** on. The version is in Help > About. Test versions are for trying out: keep a copy of a regatta file before you open it with one.

## December 31, 2026

All five programs, version 4.0.0.202612311922.

**Update all computers of a regatta together, and its servers first.** If the regatta is shared, the collaboration server has to be updated before the laptops: an older one can refuse what this version sends. An older version of a program or of the Live Results Server can't open a regatta file once you have changed how rowers are named in it.

### All five programs

- **Report a Problem** also notices when the program froze or crashed.

### Results Manager

New since 4.0.0.202612302140:

- **Tools > Finish Regatta** sends the final results to Rowtown once the regatta is over, by club and without rowers. It lists what is missing first, such as races that aren't official. Needs Rowtown's release 35.
- **Tools > Show in Rowtown** shows a regatta that takes its entries elsewhere in Rowtown too: events, clubs, crews and bow numbers, never rowers. After that it is sent again when it changes. Needs Rowtown's release 35.
- **Tools > Rowers' Names Online** chooses how rowers are named on the public pages: full name, first initial and last name, initials, or not at all. You choose once for adults and once for juniors. Until you do, juniors are shown by initials. Needs an updated Live Results Server.
- **Tools > Import Rankings** ranks the crews by how their clubs did in a past regatta.
- **Synchronizing** large shared regattas is much faster.

Please try: finishing a regatta that is over, or a copy of one, and importing rankings from last year's file. Look at the public pages before and after you change how rowers are named.

### Live Capture, Sprint Race Timer, Media Hub and Timer Simulator

New since 4.0.0.202612302140: only what is under *All five programs*. They can open regatta files from the new Results Manager.

## December 30, 2026

All five programs, version 4.0.0.202612302140.

**Update all computers of a regatta together.** An older version can't open a regatta file that has clubs' blades in it, or ids from a second registrar. If the regatta is shared, the collaboration server has to be updated first.

### All five programs

- **Help > Report a Problem...** collects what is needed to look into a problem. You see all of it, can leave any part out, and save or copy it. The program sends nothing by itself. In Results Manager a copy of the regatta can go with it, with invented names and private details unless you choose the real ones. Live Capture and the Sprint Race Timer don't bother you with an error while a race is being timed.
- Sharper icons.

### Results Manager

New since 4.0.0.202612301053:

- **OpenRegatta files**, an open format for exchanging regattas with other programs, described at https://openregatta.org (draft 0.9). Tools > Export as OpenRegatta writes one, File > New starts a regatta from one, and Tools > Import Entries, From a File takes one that a registrar made. Rowers are left out unless you tick them. The format may still change, so don't keep your only copy of a regatta in it.
- **Publish Settings, Downloads:** let everybody download the published regatta as such a file, without rowers. Off at first. It needs an updated Live Results Server.
- **Import, match and post with more than one registrar.** Tools > Match with Registrar links a regatta's clubs, events and crews to those of another registrar.
- **Publish Settings, Registrars:** the Live Results Server can post official results to RegattaCentral, and tries again by itself if RegattaCentral doesn't answer. This needs a Live Results Server that is set up for it. Posting from Results Manager works as before.

Please try: exporting a regatta you know well as OpenRegatta and starting a new one from the file, publishing as you usually do, and Report a Problem on purpose.

### Live Capture

New since 4.0.0.202612250320:

- **All stations share one clock.** Crossings are timed by the collaboration server's clock instead of the laptop's. Capturing never waits for it, and an official time never changes by itself. The status bar says how the clock is.

Please try: a laptop whose clock is a minute wrong, and pulling the network cable while timing.

### Sprint Race Timer

New since 4.0.0.202612250320: only what is under *All five programs*. Please try a whole race anyway.

### Media Hub

New since 4.0.0.202612250320: only what is under *All five programs*.

### Timer Simulator

New since 4.0.0.202612250320:

- **Wrong clocks.** In Setup, a station can have clock restarts: each says when, and how far the clock is off from then on. That shows how Results Manager's split checker finds a station whose clock is wrong.

## Known

- Windows warns that the programs come from an unknown publisher, and updates ask whether to trust unsigned content. They aren't signed yet.
- Blades, sharing and the new dialogs have been tried on Linux only so far.
