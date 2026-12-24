# Volleyball Stats

A single-file volleyball stat tracker that works fully offline. No analytics. By default your
stats never leave the device they were entered on; optionally, a small coaching staff can sign
in to [shared data](#shared-data-optional) and record into one live copy together.

**On the Mac:** double-click `index.html`.

**On the iPhone:** <https://volleyball-statistics.github.io/Volleyball-Stats/> → Share → Add to Home Screen.

**Try it with sample data:** <https://volleyball-statistics.github.io/Volleyball-Stats/?demo>
opens five made-up matches (the last two tracked rally by rally). The demo keeps its own storage — it never reads or overwrites
real stats on that device — and shared-data sync is off inside it, so sample data can't
reach a team's shared copy. **Reset** restores the sample; **Exit demo** returns to the
real app. The sample is `demo.json` (fictional teams; first names only for one team).

## Installing on the iPhone

1. Open <https://volleyball-statistics.github.io/Volleyball-Stats/> in **Safari** (must be Safari — Chrome
   on iOS can't install home-screen apps).
2. Tap the **Share** button, scroll down, tap **Add to Home Screen**, then **Add**.
3. Launch it from the icon at least once while still on Wi-Fi. That first launch lets the
   service worker cache the app.
4. Put the phone in airplane mode and open it again to confirm it works offline.

After step 3 it never needs the network again. The page is loaded from cache, and there is
no server to talk to — the site hosts a program, not your data.

> **Installed before 2026-10-07?** The app moved from `wghackl.github.io` to the address
> above, and the old one no longer loads or updates. Saved stats belong to the address they
> were entered at, so on the old install use **Matches → Export all data (JSON)**, then
> install from the new address and **Import JSON**.

### What is and isn't on the internet

| | Where it lives |
|---|---|
| The app (HTML/JS/icons) | Public GitHub repo, served by GitHub Pages |
| **Your teams, rosters, matches and stats** | **Your phone's local storage** — and, only if you sign in to shared data, the team's Supabase project, readable only by the accounts on its list |

Without signing in, nothing you type is ever uploaded. The hosted copy is byte-identical
for everyone and contains no data.

### Updating the app

Push a change to `main` and Pages redeploys within a minute or two. **Bump `VERSION` in
`sw.js` whenever `index.html` changes** — otherwise installed phones keep serving the old
cached copy forever. On the next launch the new worker takes over and the page reloads
itself once.

## Where your data lives

In `localStorage` (key `vbstats.v1`) — **not** in this folder, and not in the repo. Which
means:

- Unless you sign in to shared data, the Mac copy and the phone copy are **separate stores
  with no sync**. Same app, two sets of stats. Move data between them with the JSON export.
- Opening `index.html` in a different browser or profile shows an empty app.
- Clearing site data — or deleting the home-screen icon on iOS — erases the stats.
- iOS Safari evicts `localStorage` for ordinary sites after 7 days of no visits.
  Home-screen apps get their own storage container and aren't subject to that, which is
  another reason to install it properly rather than just bookmarking the URL.

The **Matches** tab shows a dot and a **Back up now** button when stats exist that no export
has (not when signed in to shared data, which is already a second copy). The app also asks the
browser not to clear its data, which the browser may refuse.

Use **Matches → Export all data (JSON)** to back up. On a phone this is the only thing
standing between you and losing a season.

## Shared data (optional)

Lets the owner and a fixed, small group (e.g. two assistants) record into one live copy.
Every device keeps its own full copy and keeps working with no signal; changes upload when
the connection is back, and other devices see each tap within about a second.

**Who can get in.** Two locks, both controlled by the owner:

1. **Sign-ups are off** in the Supabase project, so the only accounts that exist are the
   ones the owner creates (Authentication → Users → Add user → Create new user, with
   **Auto Confirm User** ticked). One account per person — never a shared login.
2. **The database only answers emails on `public.allowed_emails`**, even for a signed-in
   account. The publishable key in `index.html` is public by design and grants nothing on
   its own. Never put the secret / `service_role` key anywhere in the app.

**One-time setup** (owner): open `supabase/schema.sql`, replace the three placeholder emails
with the real ones (lower-case), and run it in the Supabase dashboard → SQL Editor. It is
safe to re-run.

**Adding or removing someone:** add/delete their row in `allowed_emails` (Table Editor) and
create/delete their user. Taking an email off the list blocks it on its very next request;
the next time that device connects, its copy is wiped and it's signed out.

**Forgotten password:** delete the user and create it again with a new one. Stats belong
to the team, not to the account, so nothing is lost.

**Using it.** Matches → **Shared data** → email + password → **Sign in**. A pill next to the
app name shows *Synced*, *Uploading…*, *Offline · N changes waiting* or *Can't reach server*.

- The first sign-in on a device that already has data asks whether to **add it to the
  shared data** or **use only the shared data**. Pick the second for test or practice data.
- **Undo** takes back *your* last tap, never one recorded on someone else's phone. To fix
  anyone's stat, tap it in **Recent**.
- Two people editing the *same* stat at the same moment: the last save wins. Separate
  taps never collide.
- Filters, which match you're recording into, and your remembered take-off spots stay on
  each device.
- While signed in, **Import adds** a file's teams and matches and never removes anything.
  **Delete match** and **Erase everything** affect everyone, and say so. Erase everything
  asks twice, and the second time you have to **type ERASE** — with an **Export a backup
  first** button on the same screen.
- **Sign out** clears this device's copy (everything stays in the shared data). If changes
  are still waiting to upload, it warns first.

**What goes in it.** Players are 16–18, so rosters hold **first names and jersey numbers
only** — no surnames, birthdays, contact details or photos.

**Free-plan notes.** A free Supabase project pauses after about a week with no activity
(say, the off-season). Nothing is lost; un-pause it from the dashboard.

## Getting started

1. **Teams** → add your team, add players. A jersey number *or* a name is enough — neither
   is individually required.
2. **Teams** → add an opponent and its roster. For a team that won't give you names, type
   the numbers straight into the # box (`4, 9, 15, 22`) and they're added as separate
   players in one go. Rosters are reused across matches, so you build each opponent once.
3. **Matches** → pick the two teams and a date → Create.
4. **Match** → pick a player, tap stats, tap the team that won the rally. The **Set** button
   between the scores starts a new set.
5. **Box Score** → full table for both teams, filterable by set, exportable to CSV. The
   **Match** picker at the top shows any past match (or use **Box Score** next to a match on
   the Matches tab) without changing which match the Match tab records into.

## Phone layout

The same file reflows below 700px into a phone-first tally screen. To see it on your Mac,
just narrow the browser window (or use Safari → Develop → Enter Responsive Design Mode).

The Match tab is built so **a whole rally can be scored without scrolling**:

- **Score tiles:** tap a team's tile when they win the rally.
- **Every player is visible at once**, in a grid instead of a sideways strip.
- **All 17 stats are one tap away**, a row each for attack, serve, pass and block. Each shows
  its count for the set. There is no "More stats" to open.
- **The action bar** above the tabs shows what you just recorded, with **Undo** that doesn't
  time out. After a stat that ends a rally it offers **+1** for the team that won it. It only
  offers: the score never changes by itself.
- **Set button** (between the scores): switch or start sets, fix the score, first server, lineups.
- The screen stays on while you score, until 10 minutes after your last tap (installed iPhone
  apps need iOS 18.4 or later).
- The mic and camera are icons beside the serving line. The mic opens the voice box.
- The title bar hides while scoring, and the sync status returns if something hasn't uploaded.
- The shot chart, recent stats and help are below the buttons. The chart follows the selected
  player; **Whole team** (or selecting Team) shows everyone.
- Tabs sit in a bottom bar. **Box Score** shows one team at a time under a shared match report.
- In wide tables the names stay put while the numbers scroll.
- Controls you tap while scoring are at least 44px, and no text is smaller than 11px.

Nothing is duplicated in the data model; it's one app with two layouts.

**Light or dark.** The app follows the phone's light/dark setting until you tap the ☀︎ / ☾
button in the header; after that your choice sticks on that device (it isn't shared with
anyone else's).

This layout is what you get on the installed home-screen app — see
[Installing on the iPhone](#installing-on-the-iphone) above.

## Sideout, rotations and the match report

The score is still entered by hand. Nothing works it out from the stats, because many points
come from opponent errors nobody charges to a player. Tapping a team's score also logs who won that
rally, and that is enough for the numbers that track winning most closely.

1. At the start of a set, answer **Who served first?** Later sets fill it in by alternating;
   for a deciding set, check it, since that serve is a fresh toss.
2. Optional: **Add lineup**. Tap the six in position order 1 to 6. This adds rotations and the
   server's name (tap it to select them). Lineups are per team, for the team on the tab.
3. After each rally, enter its stats, then tap the winning team's score, or **+1** in the action
   bar (`,` / `.` on a keyboard).

The bar under the score shows who is serving, the rotation, live sideout %, a run of three or
more, and a button for the next set when one finishes. **Undo** takes back your last tap, stat or point. To fix an
older score, use the **Set** button; removing a point there drops that side's latest one.

| Number | Definition |
|---|---|
| Sideout % | rallies won when receiving ÷ rallies received |
| Points on serve % | rallies won when serving ÷ rallies served. Always 100% minus the opponent's sideout % |
| Earned sideout % | sideout %, leaving out rallies where the opponent missed the serve |
| First-ball kill % | rallies won by a kill on the receiving team's first attack ÷ rallies received |
| Good pass % | receptions graded 2 or 3 ÷ all receptions, aces included |
| Points earned | kills + aces + blocks. The rest of the score is opponent errors |
| Rotation +/− | rallies won minus rallies lost in that rotation |

- **Rotations are named by where the setter is** (position `S` in Teams). In a 6-2, that is the
  first setter in the lineup. Without a setter, they are named by who is in position 1.
- Swaps made in [Fast mode](#fast-mode) update who is serving. Swaps you don't enter leave the
  replaced player shown. Neither changes the rotation number.
- A set counts only if every point on the scoreboard was logged and the first server is known.
  Older matches show no sideout numbers instead of wrong ones.
- Stats go to the rally whose point comes next. A deciding stat entered within 8 seconds *after*
  the point still goes to the rally that just ended.
- First-ball kill % needs both teams' attacks, including **Kept in Play**, or it reads high.
- Two people can record stats at once, but have **one person tap the score**.

**Season** adds up every match for a team: record, match-by-match results, per-set player
numbers (tap a heading to sort, or export CSV), and rotations over all tracked sets. "Sets"
means sets where a player has at least one stat, since substitutions aren't tracked.

### Scouting an opponent

**Season → Scouting**, or **Scout** on any match, pulls together everything recorded about a
team across all its matches: a short plan (who to serve, who to stop, where to dig them, their
weakest rotation, their toughest server), then the passers, each hitter's shot chart, servers
and rotations behind it. **Print / PDF** makes a copy for the bench.

- It needs no extra entry, but it only knows what was recorded: log *their* passes and attacks.
- A player isn't named in the plan on fewer than 10 passes, 12 swings or 10 serves. A zone is
  only named when at least 35% of a hitter's located swings land in it.
- Pick your own team to see what opponents would see.

### One player's season

Tap a name in **Season** for that player's matches, shot chart, and last three matches against
their own earlier ones. It leaves out ranks and team-mates on purpose, so it can be shown to the
player.

### Fast mode

Tap **Fast** beside the serving line to keep up live. One tap records the player and the result
together, so a pass and a kill is **pass, kill, +1**: three taps instead of eight. It tracks one
team; **Track … instead** switches.

- The grid follows the rally: pass grades when you receive, hitters after a pass or when you serve.
  The Pass / Attack / Defence tabs jump anywhere.
- With a lineup it lists who is on court, plus the libero, and fills in two things: a **serve in
  play** once another touch shows the serve was in, and the setter's **assist** on a kill. Both
  are part of the same Undo, and tapping the text in the action bar changes the assist.
- Players keep the same row on every tab. A sub takes the row of the player they replaced, and
  the libero is last.
- **Lost track** marks a rally you couldn't keep up with; keep tapping the score. Marked rallies
  are listed under **Fill in** by the score at the time. Tap one and the grid goes back to who
  was on court and serving then. **Done** clears the mark; **Later** keeps it. Filling in never
  changes the score.
- Starting a new set offers the last set's six: **Save** keeps them.
- **Subs:** tap the bench player, then who comes out. They keep that place in the serving order,
  and Undo takes the swap back.
- **Spot** adds where an attack landed. It's optional, so shot charts only show the ones you add.
- The opponent's stats are mostly not recorded, so their side of the report and scouting will be thin.
- The score still changes only when you tap it.

## Attack placement (where the ball went)

Optional. Every attack still counts whether or not you locate it.

**Recording.** Tap Kill / Att Error / In Play (or press `K` / `E` / `A`) and a popup asks
where it landed:

1. **Hit** or **Tip** (defaults to Hit every time; `H` / `T` on the keyboard).
2. **Where the hitter took off** — Power, Middle, Right side or Back row, drawn on their
   side of the net (`P` / `M` / `R` / `B`). It's remembered per player, and pre-filled from
   position the first time (OH → Power, MB → Middle, OPP → Right side), so usually you skip
   straight to the landing spot. The power side is the hitter's left, so it appears on the
   right of the drawing, as you see it across the net.
3. **Middle set type (optional).** When the take-off is Middle, **30 / 51 / 60** buttons
   appear beside Hit / Tip (`3` / `5` / `6` on the keyboard). It isn't remembered between attacks, since a
   middle's set changes play to play. Leave it blank and the attack still counts. The list is
   `MIDDLE_PLAYS` in `index.html`.

   Calls use the standard two-digit system: the **first digit is the 1 m slot along the net**
   the ball is hit from, counted from the hitter's left (power-side) antenna, 1–9; the second
   is set height / tempo. So a **30 is hit about 2.5 m in from the power side — off-centre,
   not from the middle**; a 51 is at the centre; a 60 about 1 m right of centre. The popup
   marks each slot on the net (tap the dot or the button), and the shot chart starts each
   middle attack's line at its slot. Any call you add is positioned from its first digit.
4. **Dug by (optional, In Play only).** The other team's numbers appear; tap the defender
   who dug it and a Dig is logged for them too. It saves switching team tabs mid-rally, and
   you stay on the attacking team. Pick it *before* the landing spot.
5. **Tap where it landed** on the court. That records the attack and closes the popup.

The confirmation that follows has an **Undo** button for about four seconds. It removes
exactly that attack (and its dig), even if you've tapped something since.

**Skip location** still records the attack, just without a spot. **Cancel** (or `Esc`, or
tapping outside) records nothing. Only in-court landings can be tapped — skip for balls
that went out or into the net.

**Shot chart.** Each located attack is a line from take-off to landing. **Colour = where
the hitter took off: red = power (left side), yellow = middle, blue = right side, grey =
back row** (or an older attack with no take-off). **Circle = hit, diamond = tip. Solid =
kill, dashed = not a kill.** The three colours were checked to stay distinct from each other
for colour-blind viewers, in both light and dark mode. The Match tab shows a live chart for whichever team
you're recording; it's open by default on a desktop and closed on a phone, and your toggle
sticks. Attacks recorded before exact spots existed are drawn as landing marks only,
scattered inside their zone.

**Zones** are the positions of the team *being attacked*, drawn like a rotation sheet with
the net at the top:

```
        ——— NET ———
     4      3      2      front row
     5      6      1      back row
```

The zone is derived from the tapped spot: columns are 3 m wide and the front row is
everything inside the 3 m line.

**Reading it.** The Box Score gets an *attack placement* panel per team: pick a player (or
all), filter to hits or tips, and you get the shot chart (with an **All attacks / Kills
only** switch) beside the zone grid, where each zone shows attacks, kills and hitting % for
that selection. "Kills only" filters the shot chart, not the zone counts. Once any middle
attack has a middle set, a **Middle sets** table shows attacks, kills, errors and hitting %
for 30 / 51 / 60, with untyped middle attacks on their own row. **Tap a row** (or use the
**Middle set: All / 30 / 51 / 60** filter) to narrow the whole panel — shot chart, zone grid
and summary — to that middle set; tap it again to clear. It combines with the player and
Shot filters. The table itself always shows every middle set so you can compare them, with
the selected one highlighted. The app always says "middle set" in full, because "set" on
its own means Set 1 / Set 2 of the match. Cell shading is a single-hue ramp on attack volume — the count is printed in
every cell too, so it reads fine in greyscale. **Export CSV** gives long format, one row per
player × shot × zone, easy to pivot.

Attacks recorded without a zone are counted and called out explicitly under the court
rather than silently dropped — otherwise the chart would look complete when it wasn't.

## Voice entry (Match tab)

The bar under the score takes a spoken or typed line: **jersey number, then the stat**.
Tap the mic once and it keeps listening until you tap it again (or leave the Match tab).
Each line records straight away, with the same **Undo** toast as a tap, and the line under
the box shows what was heard and where it went.

| Say | Records |
|---|---|
| `7 kill` · `12 ace` · `5 dig` · `23 block` · `9 block assist` | that stat for that number |
| `3 pass 2` · `3 pass 0` · `perfect pass` | reception, graded 3/2/1/0 |
| `16 attack error` · `7 serve error` · `5 handling error` · `9 dig error` | the matching error (a bare "error" is refused: say which) |
| `14 in play dug by 12` | kept-in-play attack plus the other team's dig |
| `7 kill 1 deep` · `7 kill 4 short` · `7 kill tip` · `14 kill 51` | attack with zone, short/deep, tip, middle set |
| `Lakeside 12 ace` | a stat for the named team; the tab stays where it is |
| `switch` … / `other side` … | flips the default team tab, until switched back |
| `team ace` · `kill` (no number) | Team / unassigned · the player already selected |
| `undo` · `scratch that` | takes back your last stat |

**Which team.** Stats go to the team on the tab, shown as **→ Team** at the end of the box.
Leave the tab on your own team and say the opponent's name for their stats. A number that
isn't on that team's roster is refused rather than guessed.

**A whole rally in one breath.** One line can hold several plays:
`Lakeside 12 serve Ridgeview 11 pass 2 2 assist 7 kill 1 deep` records four stats. A new
play starts at each number followed by a stat. A team name covers the plays after it **in
that line**, until another team is named; the next line starts from the tab again. In a
line with several plays every play needs its number (or `team`). Plays that read cleanly
are recorded, any that don't are listed in red, and one **Undo** takes back the whole
line. A zone and a following stat can collide: `9 kill 5 dig` is #9's kill plus #5's dig,
not a kill into zone 5. Say `9 kill zone 5 deep` or pause between plays.

**Location** is optional, as with taps. A zone 1–6 after an attack places it in that zone.
*Short* puts it toward the net and *deep* toward the end line. With neither, it goes in the
middle of the zone. Spoken spots are zone-level, not the exact point a tap gives.

**Where it works.** The mic uses the browser's speech recognition (Safari on iPhone,
Chrome on the Mac). Safari and Chrome may send the audio to Apple or Google to transcribe,
and it needs a connection. Offline, or anywhere the mic button says voice is unavailable,
tap the box and use the **keyboard's dictation mic**. Recent iPhones dictate on-device, and
Return records the line. Typing works too (`7 k` uses the keyboard-shortcut letters).

## Film mode (stats from a video)

Tap the **camera button** beside the mic on the Match tab and pick a match video from the
device. It plays beside the stat pad (above it on a phone), and you enter stats as usual, by
tap or voice. The app doesn't read stats from the video by itself.

- **Every stat remembers its moment.** While a video is loaded, **Recent** lists the whole
  match, and **▶ 12:34** on a row replays that play from 5 seconds before the tap.
- **Controls:** −10s / −5s / +5s, ¼× to 2× speed, `Space` to play or pause, `←` `→` to skip 5s.
- The video pauses while the shot-placement popup is open, then carries on.
- **The video never leaves the device** and isn't saved in the app, so pick the file again
  each time; it picks up where you left off. Only the time and an id for the file are saved
  with the stat. Those do sync to shared data.
- **One match can use several files.** A stat only plays against the file it came from,
  matched on file name and length, so renaming or trimming a file breaks its links. Another
  coach needs a copy of the same file to watch the plays.
- MP4 (H.264) works everywhere. Links (YouTube, Hudl) don't work, only files. On an iPhone,
  choosing a long video from Photos can take a while, because iOS prepares a copy first.

## Fixing a mistake

- **Undo** (the button, or `Z`) takes back your last tap, stat or point. Pressed again, it keeps
  going back through this device's stats.
- **Tap any row in Recent** to change its player or stat, or delete it (Delete asks for a
  second tap). Changing an attack to a non-attack stat drops its placement, since a dig has
  no landing spot.

## Keyboard shortcuts (Match tab)

| Key | Stat | | Key | Stat |
|---|---|---|---|---|
| `K` | Kill              | | `T` | Assist |
| `E` | Attack error      | | `Y` | Ball handling error |
| `A` | Kept in play (neither) | | `B` | Block solo |
| `S` | Ace               | | `N` | Block assist |
| `X` | Service error     | | `M` | Block error |
| `W` | Serve in play     | | `D` | Dig |
| `3` `2` `1` `0` | Pass rating / reception error | | `F` | Dig error |
| `,` `.` | Point for the left / right team | | | |
| `Z` | Undo last tap    | | `Space` `←` `→` | Film: play / pause, skip 5s |

Select a player first — shortcuts record against whoever is highlighted.

## One tap per swing

There is no separate "attempt" button, and you never need one. Attempts are derived:

```
Total Attempts = Kills + Attack Errors + Kept in Play
Hitting %      = (Kills − Attack Errors) / Total Attempts
```

A kill counts itself as an attempt. An error counts itself as an attempt. **`Kept in Play`
(`A`) is only for the third case** — a swing that terminated nothing, because it got dug or
blocked back up. Pressing it alongside a kill would inflate the denominator and understate
the player.

Serves work the same way: `Ace` and `Serve Error` are self-counting, `Serve in Play` is the
remainder.

The readout above the buttons shows the selected player's K / E / attempts / hit% for the
match, updating on every tap, so you can watch attempts climb without recording them.

Hitting % can be negative — more errors than kills — and is shown as `-.083`, red below
zero and green at or above it.
