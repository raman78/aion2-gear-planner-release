# Changes

## v0.3.3 — 2026-12-14

- Windows: the tabs not on screen are worked out at a low priority in
  full, so the game keeps the processor; until now the heaviest part of
  that work ran at normal priority on every core, which after an update
  (when every tab is worked out again) could leave the computer barely
  responding for a minute or two.
- A traffic reader left running by an earlier version (after an update
  that could not close it) is closed when the reading starts, instead of
  running on beside the new one.

## v0.3.2 — 2026-12-14

- Windows: installing over a running program no longer stops at "Error
  opening file for writing" on the traffic reader; the installer closes
  the planner, the reading and the traffic reader first, and so does the
  uninstaller.

## v0.3.1 — 2026-12-13

- The reading of the game runs as a program of its own beside the
  planner: it goes on with the planner closed until Quit in the tray
  icon, and the planner starts it when it is not running. After an
  update the reading moves to the new version by itself within a
  minute, where until now the old version kept reading, and opening the
  planner again opened the old one. Quit in the tray stops the reading
  while the planner stays open; opening the planner again starts it
  again, as long as Read and share is on.
- The skill levels read from the game count only while the reading that
  read them still runs. After it stopped (Quit in the tray, the computer
  off), the levels are preset 1 from the armory again until the next
  zone entry, since levels could have changed unseen in the meantime.
  This replaces the note "read before the program started".
- Build shows the Now column, and ↑ / ↓ before the level to set, only
  with the preset in use read from the game; the armory shows only
  preset 1. The line over the skill icons says the source and the time
  as "Read: GAME" or "Read: ARMORY", the source in its own colour: with
  the game, the number of the preset read; with the armory, "only
  preset 1 visible".
- Send logs also sends the program's state: whether Read and share is on
  and the game is actually being read, and for each tab its settings,
  the skill levels read from the game and what the program chose. The
  logs note each skill preset read from the game.
- Windows: the traffic reader closes together with the reading, so an
  update can replace it.

## v0.3.0 — 2026-12-13

- Specializations, PvE+PvP: the options are chosen for the fights
  against players first, and the monsters decide only between options
  those fights value the same, so being ready to fight off an attack
  comes before damage on monsters (the DPS mode is there for that).
  Absorbs, stuns and healing cuts take slots that damage options held
  (Templar Judgment 20 and Punishment take their absorb). Gear lines,
  stigmas and skill levels still count the monsters 70% and players 30%;
  as the options a level opens changed, the Sorcerer's level 20 aim moves
  from Hellfire to Flame Arrow.
- Build, Specializations: the options in **Take** stand in the order to
  put them in the slots, the most important first; before, they stood
  by number (Judgment in PvP at 20 read 1 · 3 · 5, now 5 · 1 · 3).
- **Read and share** keeps reading with the planner closed: a new box,
  "Keep reading when the planner is closed", ticked unless unticked, in
  the first-start question and under ⚙. Closing the window then leaves
  the program reading, it starts with the system at login, and an icon
  in the system tray shows it, with **Open the planner** and **Quit**.
  Opening the planner while it reads opens the window in the program
  already running. While the window is closed, the tabs do not ask the
  armory. With **Read and share** already on, the box comes ticked: the
  reader starts at the next login, and unticking it under ⚙ keeps the
  old behaviour.
- **Read and share** also counts how fast players take the recorded
  character's HP in fights between players, and how often it falls,
  as a share of its maximum HP. This lets the PvP valuation measure how
  long characters of every class stay alive.
- Model, Boss: surviving counts for more. Shields were counted wrongly
  when measuring how long a character stays alive alone, which made the
  value of taking less damage look smaller than it is. Defensive skills
  and stigmas are now worth about a fifth more on a boss (Defiance,
  Nezekan's Shield, Taunt, Steel Barrier, Impeding Authority), and the
  Sorcerer's Flame Arrow takes its absorb.
- Model, PvP: measured on real fights between players. Healing and
  shields count for more than before: real Abyss fights take HP more
  slowly than the three-enemy fight the model assumed, so healing has
  more time to work, and "Absorbs X% HP" options heal as much as the
  fights show. Absorbs and "Restores HP" options take a place in more
  PvP sets; Judgment's absorb takes one at levels 12 and 20, replacing
  the certain critical hit. Skills whose options remove or shorten
  the cooldown are counted at the pace players actually cast them
  (Judgment about 26 times a minute, not 10).
- Chaotic Outer Reshanta, which raises every skill to 20 while there, no
  longer changes the skill and stigma levels the planner reads from the
  game, nor the points the character is counted to have. Free points
  typed in now correct the points kept whenever the game has sent the
  points spent; before, a total once counted too high could not be
  lowered.
- The log of a running program is no longer lost when the program is
  started a second time.
- Settings (⚙), **Absorbs on a boss**: "As in a party" (the default) or
  "As if alone" decides how the Boss mode counts "Absorbs X% HP" options.
  In a party, most of their healing lands at full HP, so they count for
  next to nothing. Alone, they count for the extra time alive, and they
  enter most Boss sets.
- Build: **How skill presets are read**, a button at the top of the line
  over the skill icons, opens a window with the steps that let the views
  show the skill preset in use while AION 2 runs on the same computer,
  and says that it works only for characters of the account logged into
  the game there. The window opens by itself the first time Build is
  shown, once.
- Gear, **By line**: every stat the worn items can roll, in the order of
  the priorities and under their headings; a row is dragged to move a
  stat. The new order is kept for the class and mode; an item that can
  roll both stats then wants the one moved up first, the rest of its
  lines as before. **Back to the data's order**, on the bar beside By
  item and By line, forgets the moves.
- Gear: the bar with By item and By line, and By item's column headings,
  stay at the top while the view scrolls.
- The priorities file keeps a list for each of the four modes; a list
  may hold the stats alone, the skills then following the data.
- Priorities: the stats are one list, no longer percent stats first.
  With the **Model** source the stats the model values are ranked by
  what one full line of them adds; a stat it does not value keeps the
  place top players give it. Gear Upgrades and the Daevanion layout
  follow the new order; the **Details** window no longer has the
  **Ranked by** column.
- Multi-hit Chance and Multi-hit Resist stand once in the priorities
  (they stood twice). A held Multi-hit line in Gear shows the model's
  value like the other lines, the Stats view counts Multi-hit from gear
  and the Daevanion boards in its own row, and a character worked out
  from those sums gets Multi-hit valued from what it holds.
- A **DPS** mode, first on the mode switch: the most damage, half on a
  boss and half on packs of monsters; survival, defences, healing and PvP
  count for nothing in gear lines, cards, skills, stigmas, specializations
  and the Daevanion layout.
- Times on screen use a 24-hour clock.
- A character without Multi-hit Chance on its stat sheet gets Multi-hit
  valued and its stigma worths shown as numbers (they read "NaN%"); its
  worked-out views are kept again between starts.
- A character with no pet summoned opens again: its tab stayed empty, the
  armory's answer being refused.
- Build: the Now column is back, with ↑ / ↓ before the level to set and
  ▲ / ▼ on the skill icons; a line over the icons says which skill preset
  they compare with and when it was read.
- With **Read and share** on, the skill preset in use is read from the
  game at every zone entry, preset switch and skill level set in the
  skill window, and the views follow it at
  once: levels, stigmas and the skill bar. The armory shows preset 1
  only, whichever is in use; without the option the views stay on it,
  and say so. The preset is kept on the computer and never sent. Its
  number (preset 1, 2 or 3) shows from the first preset switch.
- Build: with **Read and share** on, the Specializations table has a
  **Now** column with the options each skill holds in the preset in use,
  green when they are the ones in **Take**, amber when not; it follows
  every option chosen in game.
- With **Read and share** on, the skill and stigma points spent are the
  ones the game sends for the skill preset in use, at every level set,
  reset and preset switch, so **Free skill points** and **Free stigma
  points** follow the game at once; the total is still typed once when
  points are left free.
- Specializations, PvP and PvE+PvP: a skill that rushes to the target
  keeps its range option (Templar Shield Rush, Gladiator Rush Strike and
  Ruinous Blow), marked "taken to reach the target"; Debilitating Smash's
  Debilitate counts as landing as often as it does in PvP, which moves
  its options at 8 and 20.
- Arcana, All skills: the gear's skill lines are shown as From arcana
  is, in three columns: **From gear** (held now), **Needed** (what the
  build needs) and the state; lines held beyond the need read "spare",
  or "spare later" while the skill still needs them until the plan's
  cards are worn. The Chance now column is gone.
- Free skill and stigma points typed never lower the points the program
  saw before, unless the game has sent the points spent; a number that
  would is refused, with a note under the field saying the points spent
  are counted short and by how much.
- Build: after the program starts while the game is running, the line
  over the skill icons says that level changes are read from the next
  zone entry (until then the game does not say whose they are).
- Arcana: a card's main stat shows one total with the enchant included
  ("Time [Siel] 25" instead of "20 (+5)").
- Gear: a **By line** switch lists each line of the ideal gear in the
  order of the priorities, with the items that should carry it (highest
  possible roll first, ✓ where held) and the total now against the ideal.
- Servers: a new card lists every server the character's server has
  fought, newest first, with dates, wins – draws – losses and artifacts.
  Sieges are now kept after the siege tracker drops them from its list
  (it shows about six weeks); a line says how many older sieges are
  missing.
- Requests to the armory are kept within a pace shared by every copy of
  the program running; when the armory asks to slow down, the program
  waits as long as it asks and tries again, and the tab says so, where
  before the read failed.
- The tab on screen is worked out faster, up to about 40% on characters
  with many skills asked above what the cards reach.
- Tabs not on screen are worked out at a low priority, so the game and
  the tab on screen come first; after a new version, when every tab is
  worked out again, the game is no longer slowed by them.
- Arcana, Target, and Build: the gear skill lines are a table like the
  goals beside them: the lines the gear holds and the lines needed with
  the ideal cards, the held number green once it is enough.
- Arcana: a card's score is how much of the ideal card beside it the card
  holds, line by line (a card with three of the ideal's four skills at
  lower levels read close to 0 before); the arcana score at the top right
  counts the same over all cards.
- Arcana: the advised craft, and each card worth a craft later, say what
  the craft changes in the skills on average (raises Warding Strike +1.3,
  lowers Shield Rush −2.5), so the crafts can be compared.
- The character on screen is checked every two minutes instead of every
  minute, and each check reads its whole gear, so moved skill points show
  without a combat power change.
- A **Changed in game** button: the views go grey until the armory shows
  the change, read every minute meanwhile.
- Free skill and stigma points are remembered across restarts; the
  number goes down by itself when the points are spent in the game.
  Free stigma points spent after being typed no longer count twice.
- Arcana: a craft step says the card to aim for (the slot's ideal card),
  how to get it (a dungeon drop, or a craft choosing two of its skills),
  and a link to **Rate a card** to check the new card.
- Arcana: **Rate a card** scores a card that dropped or was crafted,
  before it is worn: its four skills and their levels are entered one
  under another, as on the card, and the enchant level is read from the
  levels. The answer shows how much of the ideal card each of the new and
  the current card holds, each with its enchant level, and marks **win**
  the card that does more today, with the gear and the other cards as
  they are; two cards worth the same are not shown as a win for either.
  A line under the answer lists the skill levels the swap moves and the
  breakpoints reached or lost, and when the card holding more of the
  ideal still loses, a line says which skills make the difference. The
  answer is worked out again at every change, when the mode is switched
  and when the gear is read again.
- Arcana: with Model there is one set of ideal cards, the same cards the
  Build view puts on each slot: they bring the goals to their levels with
  as few gear skill lines as possible, and spend the rest on what each
  skill level is worth. The card scores, the arcana score, Rate a card and
  the craft advice all count against them, in that build with every gear
  skill line it asks for, a line held back while the worn cards give the
  level included: a card that
  leaves a goal short scores well below 100, and a card with the right
  skills and a level moved where it changes nothing scores 100. Before,
  the Arcana view recommended one card and scored against another, so a
  card far from the recommended one could show 100.
- Build: a goal out of reach is cut to the highest rune breakpoint the
  build reaches (8, 12, 16 or 20) when the levels above it add nothing,
  and skill points no longer raise a skill between breakpoints toward a
  goal it cannot reach; those points, card levels and gear lines go to
  skills where every level adds (damage, healing, passives).
- Build: a skill at a rune breakpoint (8, 12, 16 or 20) whose options
  the program cannot value, and where most top players hold it, keeps
  that breakpoint, tagged **rune**, before any other goal; the levels
  that add go elsewhere only after it.
- Arcana: a card's score is shown as the card stands now, without a guess
  of the score once fully enchanted; the ideal and best cards show their
  enchant level on the icon instead of in words.
- Arcana: where the worn card's lines are as good as any, the ideal card
  shows those lines instead of others worth the same.
- Build: with Model the goals are reached in their order; two later goals
  no longer push an earlier one below its level.
- Arcana: the Target lists, instead of its cards (shown further down), the
  levels the cards add to each skill, most important first, beside the
  goals and the gear skill lines.

## v0.2.0 — 2026-12-06

- Windows: no console window opens beside the program any more.
- Windows: the character's portrait shows again.
- Windows comes as one installer, the `-setup.exe`. The `.msi` of 0.1.0
  and 0.1.1 installed a second copy, and the Start menu could keep
  opening the old one; the manual says how to remove it.
- The program keeps a log of what it does, this run's and the previous
  one's. Send logs in Settings sends their end to the developer and
  shows a report number to quote with the problem.
- Spiritmaster, Model: Element Unification is valued with its stacks
  (up to 5, held at about 4.5 in boss fights). It counted as one stack,
  so it was aimed at 0 and Gear Upgrades advised rerolling its gear
  lines; it is aimed at 20 now.

## v0.1.1 — 2026-12-06

- Sharing combat data now sends: version 0.1.0 counted the fights but
  had nowhere to send them yet. The parts counted since it was turned on
  waited on the computer and go with the first send.
- A "Version … is out" button at the right end of the tab bar when a
  newer version is on the download page; it opens that page.

## v0.1.0 — 2026-12-06

The first version open to everyone.

- Reads any character from the official armory by name, in tabs like a
  web browser, and follows each one: a change made in the game (a Sync,
  an enchant, a new item, a Daevanion node) shows up a few minutes later.
- Three goals to plan for: Boss, PvP (mass fights) and PvE+PvP (1 vs 1),
  and two sources of advice: the program's own valuation (Model) or what
  the strongest players of the class do (Players).
- Gear Upgrades: which gear lines to reroll, the chance of each try and
  the order to do them in, with an upgrade order across all views.
- Arcana: the ideal cards for the character's skill levels, and which
  enchants and crafts get there.
- Daevanion: a layout of the boards for the points held, worked out or
  laid by hand.
- Build: a calculator of skill and stigma levels, with the levels the
  game's skill window should show once the skill points are set and the
  specializations to take at each; any level can be asked and the rest of
  the build follows.
- Genus Insight: the best line for each slot of the pet boards and the
  order to roll them in.
- TOP 5 and Servers: the strongest characters of the class, and the
  server's standing against its siege opponent and its region.
- Characters from Korea and Taiwan can be read too.
- Optional, off until turned on: reading the fights from the game's own
  traffic and sharing only counts of skill use, with no names. On Windows
  it uses Npcap, installed from its own page.
