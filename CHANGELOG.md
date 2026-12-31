# Changes

## v0.6.5 — 2026-12-31

**Read from the game, and the overlay**

- With **Read and share** on, an item, card, manastone or enchant changed in
  the game shows at once, in the window and in the overlay. Until now it
  waited for the armory. Only the binding percentage of a newly worn item and
  the combat power still come from there.
- The overlay turns to the slot changed in the game and says **Nothing worn**
  for an empty one, with the best item or card for it. The lines a card lacks
  stand apart, under **Not on this card**.
- The overlay names a character played without an open tab, and
  **Open a tab** opens one for it.

**Build**

- A new section, **Accuracy and Critical Hit**: both now and in the finished
  build, without buffs and with buffs and food, what they are made of, the
  share of hits critical on Eternal Ludra, and what that boss needs. The food
  can be chosen, and a least of either set for the build to reach.
- The Gear column shows a worn skill line the Goal does not count on as −1.

**Arcana and Gear**

- A card's score says how much of the best card's lines it holds, less for a
  card of the wrong set. Until now a card with a wrong line could show 100.
- A line with more levels than the slot's best card has a darker orange bar.
- Every arcana slot keeps its place, an empty one too.
- **Gear**: the best item of a slot is framed in the colour of its own grade.

**Model**

- **Boss** and **PvE+PvP** both aim at what Hard Ludra needs: 1,200 Accuracy
  with buffs and food, and the Critical Hit at which half the hits are
  critical, the most there is. Until now PvE+PvP aimed at 1,500 Accuracy, a
  figure for Korea's servers, and at less Critical Hit; Boss at neither.
- Critical Hit is worth more on bosses: a passive skill that is always on was
  counted twice, so characters seemed closer to the cap than they are.
- Front and Back Attack Critical Hit count together with Critical Hit.
  **Genus Insight** no longer fills nearly every slot with Front Attack
  Critical Hit.
- Bosses resist some Double hits and get through some Endurance, as measured
  in fights, so the first points of either are worth less.

**Other**

- At most 17 tabs can be open at once.

## v0.6.4 — 2026-12-28

- **Daevanion** read from the game: a click on a node away from the open
  ones opens the whole way to it, and only its last node was shown as open,
  with points left that were not there. The whole way is read now. A layout
  that does not match the points the game says are spent is no longer shown:
  the armory's stands until the next zone entry.
- **Overlay**, Daevanion: the points are set as all the points of the board's
  pool, as in the planner, with the spent and left ones beside them. Until
  now the field held the points left.
- **Arcana**: **Cards and sets** shows the picture of every card, before its
  set's column.
- **Gear**: the best item of a slot shows its picture again, for all of
  Season 2's gear. An item without a picture shows a "?" instead of an empty
  frame.
- **Daevanion**: a board that opens at a higher level than the character's
  gets no points in **Automatic** and **Top players**; its card says the level
  it opens at.
- **Model** counts a critical hit on a boss by the character's own Critical
  Damage Boost, buffs of the fight included. Until now every class was
  counted with a Templar's. Critical Hit gains value for characters with a
  high Critical Damage Boost and loses some for those with little.
- **Model** values Defense increase on gear, as it did on cards, and counts
  that a line of Defense is raised by the Defense increase held. On a boss
  Defense lines now more often come before Perfect Chance and HP.
- **Model** values Combat Speed higher, by class: a point adds 0.29% to
  0.44% damage, measured in boss fights. Until now it was 0.26% for every
  class.
- **Read and share** now sends the own character's fights whole: casts, hits,
  heals and buffs, with the character's class, stats, skill levels and
  specializations. Without names: other players are a number and a class.
  They will let **Model** be checked against real fights of every class.
  Where the option is on it stays on; it can be turned off under ⚙.
- **Read and share** also sends the sums of the own character's fights with
  ordinary monsters, once a day.
- **Donate**, at the top of the window, opens the program's Buy Me a Coffee
  page in the browser. The program stays free; a donation is voluntary and
  unlocks nothing.

## v0.6.2 — 2026-12-27

- **Model** weighs staying alive together with damage in **PvE+PvP**,
  **Boss** and **PvP**: more Max HP, Endurance and damage tolerance, for at
  most 3% of the damage. **DPS** still counts damage alone.
- **Model** works from the character's real stat sheet, read from the game
  with **Read and share** on.
- **Model** no longer raises skills the class does not use in the mode, and
  a point of **Status Effect Resist** is worth less the more is held.
- **Build**: the **Goal** of every skill is what the whole build reaches:
  skill points, Daevanion, gear and cards laid out together. Setting a
  **Min** works all of them out again at once.
- **Arcana**: the best cards are the ones those Goals are reached with, each
  with its god stat. A new table, **Cards and sets**, lists what every card
  of every set gives at +5, and **Sets to wear** counts cards at +5.
- An empty gear or card slot gets a recommendation too, first in the
  **Upgrade order**.
- **Daevanion**: the **Automatic** layout stays as proposed while its nodes
  are opened one by one, and a node given back in the game leaves its
  points to spend.
- **Overlay**: skills stand in rows of five, as in the game; a click on the
  name of an item, board or card lists them all; the number of free points
  can be typed.
- The tray icon's border shows the reading: green while the game is read,
  yellow while waiting for it, red when stopped. Its menu starts and stops
  the reading and quits the planner.

## v0.6.1 — 2026-12-26

- **Overlay**: Alt+O shows a small window over the game with the plan for
  the item, Genus board, Daevanion board, skills or cards being changed.
  **⚙** sets other keys or turns it off.
- **Compare** opens two characters side by side.
- With **Read and share** on, Genus boards, Daevanion nodes, enchants and
  soul bindings are read from the game as they change.
- **Genus Insight** shows what each slot holds, which rolls are worth
  keeping and which to roll again, with a score of its own. Lines can also
  be set by hand.
- **PvE+PvP** also aims at the Critical Hit and Accuracy that Hard Ludra
  asks for.
- Season 2 gear and new wings are known with their exact values; gear
  newer than the data gets estimated scores.
- **Gear Upgrades** advises a **Reset** only for an item with no line worth
  keeping.
- **Model** counts survival lines, Restoration and Endurance more closely
  to the game, and no longer takes temporary buffs for the character's own
  stats. **PvP** leaves out fights from Chaotic Outer Reshanta, where every
  character has the same stats.
- **Players** reads the top players again, as of 26 December.
- Views stay where they were scrolled to, and several quick clicks on
  **−** and **+** no longer slow the window down.

## v0.6.0 — 2026-12-24

- **Model** is adapted to Season 2 and to the update of 23 December: the
  changed skills, the halved damage between players, the sixth stigma
  slot and the new gear. **Players** reads the top players again after
  the update.
- **Model** gives a value to many more gear lines, and values Critical
  Hit on bosses, shields, healing and Cooldown Reduction more closely to
  what they do in a fight.
- **Model** counts the lines of a whole build together: a stat is
  recommended as far as the build needs it, no longer on every item at
  once, nor dropped below a boss's threshold. Against players Critical
  Hit counts for little past 900, where fights show the critical rate at
  its cap.
- **Build** takes a **Min** and a **Max** for every skill and stigma and
  shows the level the build reaches (**Goal**). Recommended stigma levels
  keep to 5, 10, 15 and 20, where each opens an option.
- **Build** counts only gear skill lines that fit the items together, and
  offers a card change when the worn cards hold a goal back.
- **Arcana** is laid out anew: the plan first, then the sets, the cards
  and one skill table. The plan changes at most two cards at a time and
  only for a clear gain; the score compares the worn cards with the best
  ones.
- **Gear** and **Gear Upgrades** put the skill lines the build needs
  first, leave out skill lines worth less than a stat, and advise a
  **Reset** when it saves Syncs on average.
- **Genus Insight** ranks its lines for the character in the tab, no
  longer in one order for every class.
- A click on a skill's name or picture shows what the skill does.
- With many tabs, the one on screen is ready much sooner after the
  start. The window fits narrower screens better, and a new version is
  looked for while the program is open.
- **Read and share** keeps reading when the network connection changes,
  whatever the cause, on Windows as on Linux. When the game runs and none
  of its traffic is seen, it says what to try.

## v0.5.2 — 2026-12-20

- **Players** reads the global top players of 2026-12-19, three days into
  the arcana season: most now wear Punishing Overture 4 with Primal
  Vigor 2, so the sets the players' choice shows change in every class.
  Characters whose combat power was saved in Chaotic Outer Reshanta,
  which evens characters out, are left out of the sample.
- Arcana: the Bell of Protected Soul counts its main stat (Justice 20,
  as on the top players' cards) instead of none, and the note that it
  was missing is gone.
- Gear and Arcana show every slot, worn or not: an empty one says
  **Nothing worn**, so a slot left empty (the new sixth arcana, a rune)
  no longer drops out of the view. An item shown without a picture keeps
  its frame.
- **Model**: in PvP, the options that absorb HP on a hit count 15% less,
  as measured in the Abyss and the arena since the new season; the
  model is re-tuned on the latest fights. Templar's Vicious Strike at
  level 12 in PvE+PvP takes +50% Multi-Hit Chance in place of the
  shorter Warding Strike cooldown; Judgment keeps its absorb.
- **Arcana** keeps the cards worn: the ideal cards, the Target and the
  build keep each worn card's skills, its levels spread at best over
  them, and leave what those skills cannot reach to gear skill lines.
  A new card is advised only when it adds at least 5% to the mode's
  goal (0.5% before), a set change included; only the card that craft
  is for shows other skills. Before, a small shift of a skill's worth
  could lay two cards out anew for nothing.
- **Build** names, per title category, the three titles worth most to
  wear in the tab's mode by the value model, with what each adds and the
  worn one's own figure; stats the model cannot value are named under
  each (global characters).
- The loading window covers a tab only for work asked for there (a
  switch, **Refresh now**, a change in Build or Daevanion, the first
  loading). A check running on its own, or a tab waiting behind another
  tab's refresh, leaves the views free; the line under the name says
  what runs.

## v0.5.1 — 2026-12-19

- **Model | Players** is chosen per tab, like the mode: a switch works
  out only that tab, a few seconds instead of every tab one after
  another, and a switch back to a setting already worked out is
  immediate.
- One loading window for every loading: over the tab, which is greyed
  and waits, it says what is being worked out, at which step, with a
  bar. The tab bar stays free. After a switch of mode or of **Model |
  Players**, **Cancel** goes back to the setting left; on the tab's own
  loading, the start included, it stops the work and **Refresh now**
  starts it again; on TOP 5, Servers and the self-update it closes the
  window while they go on. The self-update shows its download in the
  same window.
- A full read of the gear (at start, after **Refresh now**) is quicker:
  the Daevanion boards are read five at a time, as the items, instead of
  one after another.
- Arcana: a line the equipped card holds at its ideal level or higher
  has its name in green, as its full green bar; the ideal and best
  cards' bars are green only where the equipped card holds that level,
  in the equipped bar's colour where it holds less.

## v0.5.0 — 2026-12-19

- The program updates itself: when a newer version is out, an **Update
  to …** button at the right end of the tab bar downloads it, checks its
  signature, installs it and starts the program again, its progress shown
  on the button. A failed update says why and leaves the program as it
  was, the button then opening the download page. Programs installed from
  0.4.0 or earlier still update by hand, once.

## v0.4.0 — 2026-12-19

- Arcana: the equipped card and its ideal lines are scored against the
  slot's best card, which is 100, as in Gear; an ideal of a lower grade
  (fewer lines or levels) now reads below 100. In Model, with the sets to
  wear worked out, the scale is worth and counts the set: a card of
  another set than the best card's scores well below 100 even with the
  best card's lines.
- Model: Shield of Protection's level 15 option (Judgment's cooldown reset
  on a Block) is valued and no longer listed as not valued; until now it
  counted nothing.
- Arcana: in Model, "Equipped arcana" no longer explains top players'
  shares the cards do not show.
- Arcana: the bar under each equipped card line shows how far the line is
  from the ideal card's line of that skill; the ideal and best cards'
  bars are full.
- Arcana: Rate a card's "from the skills" share no longer counts a skill's
  goal as damage; a card that took a goal skill up a level read far more
  than it adds.
- Arcana: the "Finished cards" list under the plan is gone; the cards are
  in Equipped arcana below.
- Arcana: a craft's card names the card to make first, with its set and
  picture, and then the worn card it replaces ("Scales of Indomitability
  (Indomitable Dedication) replaces Scales of Punishment"). Until now it
  showed only the worn card's name, which read as advice to make that
  card.
- Arcana: the best card of a new set is named as in game ("Compass of
  Protection", "Scales of Indomitability"), no longer "Protected Soul
  Compass (Unique)", and shows that card's picture instead of the worn
  card's. The grade stands on the line under the name, now on the
  equipped card and its ideal lines too. The cards changed in Sets to
  wear read "Compass: Primal Vigor → Protected Soul".
- Combat power: a visit to Chaotic Outer Reshanta is told by a rise of
  the armory's number with nothing else on the character changed (items,
  stats, Daevanion, skill levels), no longer by how high it is for the
  item level. Strong Season 2 gear passed that line and could be taken
  for the map; a real rise comes with a change and now always counts.
  With no earlier reading to compare (a first read, TOP 5), the map is
  recognised by the number it gives in the season, nearly the same for
  every class, so strong characters are no longer left out of TOP 5.
- Model: Endurance is valued. When it procs, a hit taken is halved; each
  point of it halves one hit in a hundred more. On a boss every point
  counts; against players the Endurance of Ironclad Defense counts whole,
  while Endurance from gear counts little, since players' Endurance
  Penetration takes most of it off (measured on recorded PvP fights).
- Model: survival on a boss counts as in the skill specializations, by
  the time a character would stay alive if alone with less damage taken,
  not only by the deaths it avoids. Defensive gear lines (Constitution,
  Defense, Endurance, HP) and defensive passives (Ironclad Defense,
  Enhance Health and others) rise in Boss mode; some damage lines and
  skill steps make room for them.
- Model, PvP: a stigma's buff counts as cast whenever its cooldown allows
  and lasting its whole duration, less only what ends it early in real
  fights (taken off, a shield broken). Until now it counted the share of
  the fighting players had it on in recorded fights, which mostly showed
  how often they got round to casting it. Noble Armor, which lasts as
  long as its cooldown, now counts as on for the whole fight and enters
  the Templar's PvP set.
- Settings (⚙): "Absorbs on a boss" becomes **Survival on a boss**, with
  "In a party, healed" (the default) and "As if alone". The choice now
  covers everything that keeps the character alive on a boss, less damage
  taken as well as absorbs. In a party less damage taken counts for about
  two thirds of what it counts alone, as measured on boss fights with the
  party's healing and shields kept.
- Stigmas: the set is always chosen on every stigma point the game counts.
  A preset read while stigmas were being changed could show fewer points
  in the levels than the game had spent, and the set then advised lowering
  stigmas while the missing points went nowhere. Now such points count in
  the set, and the Build view says how many are on levels not read yet
  (a teleport or a map change sends them again).
- Season 2: the skill specializations are worked out again for every
  class from Season 2's boss fights alone, with Season 2's texts of the
  specializations and stigma steps (56 specializations and 53 stigma
  steps changed), its skill damage (39 skills) and cooldowns (Judgment
  7 s, Warding Strike 45 s, Shield Smite 7 s …). A stagger skill's fifth
  specialization now shortens only the active skills' cooldowns, by
  0.5 s, as the game has it.
- Specializations: buffs and skills that hit nothing (Wish of
  Concentration, Shield of Protection) now count their real uses, so
  their cooldown options are no longer worth nothing; "+1 consecutive
  use" is worth as often as players actually needed the extra charge; a
  "+N% Critical Hit" option is measured by how much more that skill
  crits than the player's other skills, not by players' gear; an option
  that is a buff (Power of Judgment) is valued by its Attack and the
  time it is up; and in Boss mode a guaranteed Block (Shield of
  Protection, Focused Defense, Focused Block, Evasion Stance) counts as
  one boss hit taken to nothing, where until now it counted for nothing.
- Build, Boss mode: those guaranteed-Block stigmas are tagged "player's
  choice". Whether one earns a slot depends on the boss (a party-wiping
  attack, heavy hits), so the stigma set keeps it at the level held and
  does not add it when it is not slotted; a level asked in the Build
  calculator still sets it.
- PvP and PvE+PvP: Attack, Weapon Damage Boost, Might and Defense are
  worth far less than before. The value came from a duel test made of
  auto-attacks, the weakest hits, where an opponent's Defense takes most
  of each hit; in real fights the main skills deal the damage, and 1%
  more Attack there adds about 1.1% damage, not 5.5% (measured on 62
  opponents; a Defense cut on the target agrees). Resistances, HP and
  tolerance lines move up beside them, and "Sets to wear" weighs the set
  bonuses against fewer Attack main stats.
- Arcana: the best card of each slot is of the set "Sets to wear" puts
  there; until now it stayed of the worn card's set.
- Rate a card: the card's set is chosen beside the slot. A card of
  another set counts what it changes in the set bonuses and main stats
  too, said in a line under the answer, and the win is decided on the
  skills and the set together.
- Arcana: each card's set can be chosen in "Sets to wear"; the rest of
  the mix is worked out around the choice, the order and the crafts
  follow it, and the model's own mix is named beside it with what it
  would add. "As the model" gives every card back; choices are kept per
  character and mode.
- PvE+PvP: the arcana sets to wear are chosen by fights with players
  first, as the skill specializations are; monsters only decide between
  mixes those fights value the same. Until now monsters weighed more,
  which passed over Protected Soul, whose resist and shield count only
  against players.
- Windows: with Read and share on, the planner no longer slows the
  computer down nor pulls its window back to the front whenever another
  window is chosen. The reading and the planner took each other for a
  second copy of the program, so the planner kept starting the reading
  many times a second while it was open; and with the reading already
  running from the login, the planner did not open at all.
- The tray icon's line shows the reading's state within two seconds of
  a change; until now it said "Not reading" for up to half a minute
  after the reading had started.
- Less weight beside the game: while the game is played, the tabs not on
  screen no longer check the armory (they catch up once it ends), and a
  tab not on screen works out on two processor threads instead of all
  of them.
- Season 2: switching to skill preset 4 or 5 in game is now read as that
  preset; until now it was passed over, and the preset used before stayed
  on screen.
- Season 2: with Model as the source, the Arcana view says which sets to
  wear, among them the three new ones with the Scales, worked out from
  the character's stats for the chosen mode: the mix, what it adds over
  the sets worn now, and the order to change the cards in (cards worn
  together where one at a time would lose a set bonus first). Each card's
  main stats count too, since they come with its set and part (a Primal
  Vigor Chalice carries Time, a Magic Armor Bell Destruction), so the
  order names which card to change. A craft names the set from it, and a
  card whose set alone should change gets a craft step of its own when the
  change adds more than the best skill craft. With Players as the source a craft keeps the
  worn card's set; the former rule of four Primal Vigor and a Magic Armor
  card is gone, as it was made for sets global did not get.
- Season 2: a craft of one of the new sets names its four filters (the
  ideal card's skills) with their cost, then Redistribute at +5: first
  until the card is worth 90% of the ideal card, then, once every card is
  there, on toward the ideal, each with how many times that takes on
  average. A worn card that "Sets to wear" moves to another set is not
  offered Redistribute, since a Redistribute keeps the set.
- Gear Upgrades: the Enchant order ends with the runes; the list of
  items with nothing left to enchant is gone.
- Season 2: items newer than the program's game data (the level 118-126
  Dragon Lord weapons and armour, Ancient Spirit, Afflicted Bakarma) are
  scored and can be a slot's best item. Their lines are put together
  from the strongest players' items, and a note under the item says that
  their values are estimated until the game data has the item.
- Gear: every item score is set against the slot's best item, which is
  100. The ideal lines of the item worn score what they reach against
  it, the lines worn less; the line repeating these three numbers under
  the best item is gone. The reroll plans in Gear Upgrades use the same
  scale.
- Model: a skill's chain skills now count with it. A level of Vicious
  Strike or Pummel raises the damage of the chains that follow it
  (Decisive, Desperate Strike, Threatening Blow; Punishing Strike), so
  such skills are worth more levels, the same for every class. A skill's
  "Absorbs HP" option heals on its chains' hits too, and Pummel's
  "[Punishing Strike] absorbs 3% HP" is now valued at all: it is
  recommended where healing counts (PvP and Boss alone), and Vicious
  Strike's absorb ranks higher. As the game's descriptions show, an
  option that names no chain skill works on every chain too: Pummel's
  "-1s [Punishment] cooldown on hit" counts Punishing Strike's hits, and
  Vicious Strike's Multi-Hit option its three chain skills.
- An "armory answered 404 Not Found" error no longer stays on screen
  for minutes when the armory fails one read: such an answer is asked
  again a few seconds later, and only one that stays is shown.
- Build: when the game is read but the reading began inside a zone (at an
  update of the planner, for one), the line over the skills says the
  preset in use comes with the next zone entry, instead of pointing to
  Read and share, which is already on.
- Gear and Gear Upgrades: the slot names (Ring1, Weapon …) are brighter
  and heavier than the grey line around them, so the slot reads at a
  glance.
- Gear changed in game while the planner reads it (a preset switch, for
  one) no longer shows as an armory error; the gear is read again.
- Season 2: the Daevanion view counts the Marchutan board's points, and
  the automatic layout works again on every board; since the update it
  was off for all global characters, because the program's board data
  did not have the new board yet. A board the data lacks now takes its
  costs from the node grades the armory shows.
- TOP 5 and the top players' choices: characters wearing Season 2
  items are no longer left out; until now an item newer than the
  program's item list counted as foreign, which on the first day of the
  season left out most of the strongest players.
- Gear Upgrades: the Enchant order's breakthrough tip no longer quotes
  the cost of stars past the recommended ones; going further is left to
  the player.
- Season 2: worn cards at +5 get Redistribute steps in the Arcana plan
  and the Upgrade order: first every card whose skills allow it to 90% of
  its ideal card, then tries toward the ideal card.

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
