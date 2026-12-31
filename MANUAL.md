# Aion2 Gear Planner — user guide

Aion2 Gear Planner reads a character from the official AION 2 armory and
works out what to improve next: which gear lines to reroll and how likely
each try is, which arcana cards and skill levels to aim for, how to lay
out the Daevanion boards, and which Genus Insight lines are worth it. It
compares a character with the strongest players of its class, and it
updates by itself when you change something in the game.

This guide covers installing it, opening a first character, what each
view shows and the idea behind it, and how to report problems. You need
no technical knowledge.

## What you need before you start

- Windows 10 or 11, or a 64-bit Linux desktop.
- An internet connection. The program reads the official armory and a few
  public fan sites. When one of them does not answer, a line at the top names
  it and the program goes on with its last copy. It never touches the game.
  With **Read and share** on, or with a combat logger's files on the same
  computer (read only), the program also knows the exact stats of the
  characters played there, which makes the Model valuation exact for them
  (see "Model and Players").
- The name of a character on a server (yours or anyone else's: the armory
  is public).

## Quick start

1. Install the program (see "Installing" below).
2. Start **Aion2 Gear Planner**.
3. In the form in the middle of the window, type at least two letters of
   the character's name.
4. Click the character in the list that appears.
5. Wait for the views to fill in. The first read of a character takes
   about a minute.

## Installing

The installers are on the program's [download page](https://github.com/raman78/aion2-gear-planner-release/releases/latest). Each new
version appears there, with a list of what changed; from 0.5.0 on, the
program installs a new version itself when asked (see "Updating").

### Windows

The file for Windows is `Aion2.Gear.Planner_<version>_x64-setup.exe`. It
installs for your Windows user only, with no administrator needed, and a
newer one installs over the old.

Version 0.1.0 and 0.1.1 also came as an `.msi` file, which installs a
second, separate copy for the whole computer. If you installed one of
those, remove it first (Windows Settings → Apps → **Aion2 Gear Planner**
→ Uninstall), so the Start menu does not keep opening the old copy. Your
tabs and settings stay.

1. Double-click the installer.
2. Windows shows a blue box "Windows protected your PC". The installer is
   not signed with a paid certificate yet, so Windows does not know who
   made it. Click **More info**.
3. Click **Run anyway**.
4. Read the licence and accept it.
5. Finish the installer. The program is in the Start menu as
   **Aion2 Gear Planner**.

The program draws its window with Microsoft Edge WebView2, which Windows
10 and 11 already have. If yours does not, the installer downloads it.

### Linux

There are two files for Linux. Use one of them:

| File | For |
|---|---|
| `Aion2 Gear Planner_<version>_amd64.deb` | Debian, Ubuntu, Linux Mint and other systems that install `.deb` packages. |
| `Aion2 Gear Planner_<version>_amd64.AppImage` | Any other distribution. Nothing to install. |

For the `.deb`, open a terminal in the folder with the file and install
it. The command below also installs whatever the package needs:

```
sudo apt install "./Aion2 Gear Planner_<version>_amd64.deb"
```

The program then appears in your applications menu.

For the AppImage, make the file executable (right-click → Properties →
Permissions → "Allow executing file as program") and double-click it.

### Updating

At each start, and every 15 minutes while it stays open, the program
asks the download page whether a newer version is out, and sends nothing
with the question. When one is, a button appears at the right end of the
tab bar, so a version released while the program runs shows without a
restart.

**Update to …** (installed from the Windows installer, the AppImage or
the .deb, from 0.5.0 on): a click downloads the new version, checks that
it is the developer's (each installer is signed, and the program carries
the key that the signature must match), installs it and starts the
program again. While it downloads, the button shows how far it has come.
Nothing is installed without the click.

| Installed from | What the update does |
|---|---|
| Windows installer | The installer runs with a progress bar, closes the planner and the reading, and starts the program again. |
| AppImage | The file is replaced by the new one, in the same place, and the program starts again. |
| .deb | The system asks for the administrator password, as any package installation does, then the program starts again. |

If the update fails (no network, or a download whose signature does not
match), the button reads **Update failed: download …**: the program stays
as it was, hovering the button tells why, and a click opens the download
page instead.

**Version … is out** (a program built by hand, or a version older than
0.5.0): the program cannot install the new version itself, and a click
opens the download page. Download the new version there and install it
the same way: it replaces the old one (for the AppImage, use the new file
instead of the old).

Either way, your tabs, settings and saved characters are kept in folders
of their own (see "Where it keeps its files"), so they stay.

## Opening a character

A new window opens with an empty tab and a search form:

![The character search](docs/images/new-tab.png)

The search works like the armory's own. It finds names **containing**
what you type, so part of a name is enough. Narrow it down with region,
server and class when a name is common. Names that match exactly come
first. Click one to open it.

The window has tabs like a web browser. Each tab follows one character.
**+** opens another tab, **×** closes one, and you can drag tabs to
reorder them. The program remembers your tabs, and the next start opens
them again. With many tabs open they get narrower, and past that the tab
row scrolls: use the arrows at its ends or the mouse wheel over it. A
**⌄** button then appears beside **+**; it lists every tab, so you can
jump to one that is out of sight.

## How it stays current

Every two minutes the program asks the armory about the character in the
tab you are looking at, and reads its whole gear, because some changes
(moving skill points) leave the combat power as it was. The other tabs
ask every five minutes for the combat power alone, and at once when you
switch to one whose time has passed; while the game is played they wait
until it is closed. The character in the overlay is asked about as the one
in the open tab is.

The armory itself shows a change some minutes after it was made. With
**Read and share** on you do not wait for it: the gear, manastones,
theostones and arcana come from the game's own traffic. Put on another
ring, enchant a card or change a manastone, and the program works the
views out with it right away. The game sends an item as a number; its name
and base stats come from the program's own item data. Two things still come
from the armory later: how far a newly worn item is bound, in percent, and
the character's combat power. An item too new for the item data waits for
the armory too, which is then asked every minute; the bar at the bottom
says how many items wait.

When the combat power changes (after a
Sync, an enchant, a new item), or when a Daevanion node opens, the gear
is read again and every view worked out anew. The bar at the bottom of
the window shows when the gear was last read. **Refresh now** asks at once.

While a tab is worked out because you asked for it (at start, after a
switch of mode or of **Model | Players**, after **Refresh now**, after a
change in the Build or Daevanion views), a loading window covers the tab
and greys it: it says what is being done, which step of how many, with a
bar. Work you did not ask for (the regular check, the gear changed in
game, a tab waiting its turn behind another) leaves the views free to
use; the bar at the bottom says what is running. The tab
bar stays free, so you can look at another tab meanwhile; tabs are
worked out one at a time, the one on screen first. A loading that ends
at once (a switch back to views already worked out) does not show the
window at all. The TOP 5 and Servers checks show the same window while
they read. Every loading window has **Cancel**. After a switch of mode
or source it goes back to the setting you left; its views are kept, so
that is immediate. On the tab's own loading (its check of the armory,
its working out, a change in Build or Daevanion) it stops the work: the
window goes, the bar at the bottom says "stopped", and **Refresh now** starts it again
when you want. The next check due starts it again too. On TOP 5,
Servers and the update, Cancel only closes the window; they go on and
their result still shows. When a loading seems stuck, Cancel and then
**Send logs** under ⚙ (always reachable in the tab bar) help find out
why.

The armory shows skill preset 1 only, whichever preset is in use in the
game. With **Read and share** on (see "Reading and sharing combat
data"), the program reads the preset in use from the game itself, at
every zone entry, every preset switch and every skill level set in the
skill window, and the views follow it at once. One map is the
exception: Chaotic Outer Reshanta raises every skill and stigma to 20
while the character is there. The program recognises that and keeps the
levels and points from before the map, until the next zone entry.

The open Daevanion nodes and the Genus Insight boards are read the same
way, at every zone entry. After that a Daevanion node opened or given back,
and every Genus roll, shows within a second or two. The armory has the nodes
often later, and the Genus boards not at all.

The enchant and the soul binding of the worn items are read too: a line
rolled in game stands in the views a moment later, and the bar at the bottom
says "gear read: **GAME**" with the time (**ARMORY** without the reading). Arcana cards are items here too: one put
on or taken off is read at once, and so is any other item. Only one too new
for the program's item data shows once the armory has it; until then the bar
counts it as "not in the armory yet".

A zone entry here is entering the world, or entering or leaving a dungeon,
the Abyss or an arena. A teleport is not one: the game sends no gear,
skills or boards with it. So when the reading starts with the character
already in the world, the bar keeps saying **ARMORY** and names what brings the
rest; an item changed meanwhile is counted ("**GAME** for 6 items, the
rest **ARMORY**"). Looking at an item without changing it sends nothing.

All of this works for characters of the account logged into AION 2 on this
computer.

The armory itself only updates after the game saves the character. That
happens a short while after a change, so a change made in the game can
take a few minutes to show here.

**Changed in game**, beside Refresh now, is for that wait. Click it
right after changing something in the game (an item, a card, skill
points, stigmas, a Daevanion node). The views go grey under a note
saying since when the program waits, because what they advise is from
before the change. The program reads the gear every minute, and as soon
as it sees something different it works everything out anew and the
grey goes away. If nothing changes for 15 minutes the note says so, and
reading goes on. The button reads **Stop waiting** meanwhile; click it
to end the wait yourself.

The program shows the last saved state at once when it starts, then
checks the armory.

The armory limits how fast it can be asked. The program keeps its own
requests within a pace (a character's read goes at once; many tabs or
the TOP 5 check are spread out), and when the armory still asks it to
slow down, it waits as long as the armory says before asking again. The
tab then says "the armory asked to slow down; asking again in 15 s".

## DPS, Boss, PvP and PvE+PvP

The **DPS | PvE+PvP (1vs1) | Boss | PvP (mass)** switch at the right end of
the view buttons decides what the character is built for. Gear lines,
cards, skills, Daevanion and Genus lines are chosen differently for each.
Each tab keeps its own choice.

- **DPS**: the most damage and nothing else, half of it on a boss and half
  on packs of monsters, so skills that hit several targets or reset on a
  kill count as well as single-target damage. Survival, defences,
  healing and PvP count for nothing: a line or a stigma that only keeps
  the character alive gets no place, and with **Model** a gear ideal holds
  no defence line. With **Players** DPS reads the same top PvE players as
  Boss, so the two differ only where the program judges for itself.
- **PvE+PvP (1vs1)**: the open world, ordinary monsters and fights against
  one to three players. Most monsters die in a second or a few, so what
  counts is damage, and the
  skills that hit hardest at the start. With **Model**, monsters are
  valued from recorded farming on the world's monsters where the program
  has it (for now the Templar), which also shows skills whose cooldown
  resets on a kill; else from training dummy fights; for the other
  classes from boss fights, and the window says so.
  With **Model** it also keeps the character ready for the hardest raid, Hard Ludra: the
  lines are chosen so that, with food and buffs, it reaches about 1,800
  Critical Hit and 1,200 Accuracy, or comes as near as its gear allows. A
  line taken for that reason is marked *for Hard Ludra* in Genus Insight.
- **Boss**: boss fights, steady damage over the whole fight, and staying
  alive through it. With **Model**, less damage taken counts by how much
  longer the character would stay alive if no one healed it, so defence
  lines (Constitution, Defense, Endurance, HP) and defensive passives
  such as Ironclad Defense earn places beside damage. It keeps to what Hard
  Ludra asks for as well.
- **PvP (mass)**: the Abyss's mass fights; crowd control and survival
  weigh more.

PvE+PvP is mostly farming, with PvP mostly as defence: gear lines,
stigmas and skill levels count the monsters 70% and PvP 30%. Skill
options are the exception: being ready to fight off an attack comes
first, so with **Model** they are chosen by the fights against players,
and the monsters decide only between options those fights value the
same. An absorb or a stun therefore takes a slot that pure damage on
monsters would take; the DPS mode is there for damage alone. With
**Players**, a line counts 30%
of how many top PvP players carry it and 70% of how many top PvE players
do. Status Effect Chance and Resist (a must in PvP), Move Speed, and the
stats that work in both (Attack, Attack increase, Accuracy) always count
in full. Where a view has nothing to blend it follows PvP; Theostones
show both lists, so you can engrave one stone of each. The share beside a
Theostone is how many of the top players carry it, counted over all their
stones.

## Model and Players

The **Model | Players** switch, next to the mode switch, decides
how lines and skill levels are chosen. Each tab has its own, like the
mode, and a new tab starts with the one chosen last. Each
tab keeps what it worked out for both, so switching back is immediate.

- **Model** (the default) works out what each gear line and each skill
  level adds to the character: how much more damage over a fight, with
  survival counted in. It starts from the character's own stats. With
  **Read and share** on, the program reads the game's own full stat sheet
  while the game runs (after a map is entered and the character has stood
  about half a minute without a skill's buff).
  When a combat logger keeps its files here, the sheet can come from them
  too. Otherwise it uses the stats from the character's page plus a typical
  amount for what that page leaves out. In PvP a point of Status Effect
  Resist counts for less the more of it is already held. Lines and options
  it cannot put a number on (Move Speed, healing others, party support,
  and a few more) stay as the top players have them.
- **Players** follows the top players: a line or a level is chosen
  because most of them take it.

Some differences you will see in Model: a skill that only works on a
boss in Stagger gets no level aim in PvP; a skill dealing a large share
of the damage, or used all the time, is aimed at 20; passives are aimed
by what their levels add. A passive worth its levels can be aimed past
20, as high as its levels pay and the cards and gear lines reach once
the key active skills have their 20. A gear line of such a passive past 20 stays or is added only
on an item where one more level of it is worth more than the stat line
the item would have in its place; elsewhere the item is advised the stat
line, also where it holds the passive's line now. A key active skill,
such as a Templar's Judgment, goes past 20 the same way where its extra
levels add enough damage (on a boss, not in mass PvP fights, where it
deals a small part of the damage), up to the highest level any of the
region's top players hold it at (24 on global servers in Season 2), and
its gear line past 20 passes the same test against the stat line.

**Survival on a boss** (under ⚙, Settings, for every tab): how Model
counts, in the Boss mode, what keeps the character alive: less damage
taken (Endurance, Defense, Max HP, damage tolerance in gear lines,
passives and specializations) and the HP an "Absorbs X% HP" option gives
back. Both are measured on recorded boss fights: how much longer the
character stays alive with them, turned into the damage dealt in that
time.

- **In a party, healed** (the default): the healer covers much of the
  damage, so less damage taken counts for about two thirds of what it
  counts alone, and an absorb's healing, which mostly lands at full HP,
  counts next to nothing.
- **As if alone**: nobody heals, so less damage taken counts in full and
  absorbs take a place in most Boss sets (a Templar's Judgment at 20,
  for example).

## Korean and Taiwanese characters

Korea and Taiwan run newer versions of AION 2 than the global servers:
more stigma slots, higher skill levels, other wings, other Genus lines and
the Brawler class. The program follows the character's own servers. A
Korean character is compared with Korea's strongest players, a Taiwanese
one with Taiwan's, and a global one with global players. Nothing from
another region is used without the window saying so.

To open one, choose **Korea** or **Taiwan** as the region in the search
form and type part of the name as the game writes it (Hangul or Chinese
characters).

What differs from a global character:

| View | For Korea and Taiwan |
|---|---|
| Gear Upgrades | Line shares come from Korea's ranked players. For Taiwan they are mixed with Taiwan's own top players; where no Taiwanese data exists, the share is labelled "Korea's, no Taiwanese data". |
| Arcana, Build | With **Players**, skill goals can go past 20, up to the level most of the region's top players hold (for example 25 for stigmas). On these servers **Model** takes the skill levels and stigmas from the top players too, because the model knows the global servers' skills only; a note under the Stigmas table says so. |
| Build, stigmas | Every stigma a character has learned keeps its level there, so the armory does not show which ones are slotted. The "on bar" columns stay empty for stigmas, and a note under the table says why. |
| Build, community builds | Korea: Korean community builds. Taiwan: none are published, and the window says so. |
| Build, specializations | Not shown: the fights counted come from global servers. A note says so. |
| Servers | Not available: the siege tracker and the server rankings cover global servers only. The view says so. |
| Daevanion | The extra boards (Lumiel, Marchutan, Yustiel) have their own points. |
| Genus Insight | Korea's own slot lines, from NC's published odds. Taiwan uses Korea's. |
| TOP 5 | Korea's and Taiwan's own rankings. |

Tip: on these servers the armory often keeps the combat power from the
last visit to a special map that evens characters out. The header then
shows the last number read outside that map, tagged **outside the
standard map**. If no such number is known yet, the map's number is
shown, tagged **on a special map**.

The program tells such a visit by what stayed the same: the armory's
combat power rose while the items, stats, Daevanion and skill levels did
not change, so nothing on the character explains the rise. A rise that
comes with any change (an item enchanted, a skill raised) is real,
however high. Only for a character with no earlier reading to compare
against does the program guess, from the numbers the map is known to give
in the current season (on global servers all classes get nearly the same
one), and the tag's tooltip says it is a guess. TOP 5 leaves out
characters by the same guess.

## The views

Click a skill's name or picture, in any view, to read what the skill does:
the game's own description and cooldown, its specializations (for a
stigma, what its levels add) and the chain skills that follow it. The
description stays open until you close it (×, Esc or a click elsewhere) or
click another skill. On Daevanion's Manual board a click opens or closes
the node instead. The numbers are those of level 10 (level 20 for a
stigma), not of the character's level; a "?" stands for a number the
program does not know. For Korean and Taiwanese characters the text is the
global servers'.

Each view stays where you scrolled it, for each tab, each mode and
**Model** and **Players** apart: when you go elsewhere and come back, the
page is where you left it. The places are kept until the program closes.

### Stats

Each stat, and where it comes from: the class's base at the character's
level, gear, enchantment, Amplified Enhance (the star levels), lines,
manastones, sets, the worn wing, titles, Daevanion nodes, main and god
stats. A weapon's attack is listed as Min and Max Attack, as the game
does. Collections (skins, owned wings and pets), pets and Potential are
not on a character's page, so some stats stay below the game's own
window.

![Stats](docs/images/stats.png)

### Gear

One row per slot, every slot of the character's region whether
something is worn there or not: an empty slot says **Nothing worn**,
scores 0, and has the item to get on the right. On the left is the item worn, with each line's
value against the best it can roll. In the middle is the same item with
the lines it should have. On the right is the best item for that slot.
Each item's scores are set against that best item, which is 100: the
middle card says how far this item can go with its ideal lines (below
100 when the best item rolls more), the left card where it is now and,
when that differs, once fully bound. The reroll plans in Gear Upgrades
count on the same scale.
The tag before each line says what to do with it: **keep**, **reroll**,
**fine**, or **keep for now**. The two numbers at the top right score the
whole gear: against its own ideal lines, and against the best gear.
The small number after each line is, in Model, what that line adds at
its best roll, in percent of the damage over a fight; for lines Model
cannot value, and for skills, it is the share of top players carrying
it (the caption under each item says which).

**By line**, over the cards, turns the same ideal lines round: one row
per stat the worn items can roll, in the order of the priorities, under
the same headings (Speed, Stats, PvE, Boss, PvP stats), with the items
that should carry it, highest possible roll first, and a ✓ where the
line is already there. Greyed items hold the line although their ideal
does not want it; a stat no item's ideal wants says how many worn items
could roll it. The last two columns add the line up across the gear:
what the items give now, and what the ideal lines would give at their
best roll. **By item** goes back to the cards.

The list can be put in another order: drag a row up or down within its
heading (the other rows slide apart where it will land; near the top or
bottom edge the list scrolls by itself). The new order is kept for the class
and the mode shown, in the priorities file, and every view follows it.
What it changes on the items is only what was moved: an item that can
roll both stats now wants the one moved up before the other, and the
weakest line of its ideal makes room; everything else on the item stays
as the value model orders it there, because the model knows how much of
a stat each item can roll and a list does not. **Back to the data's
order**, on the bar beside By item and By line, forgets the moves for
this mode. The bar stays at the top while the view scrolls. Stats no item can roll, such as
Cooldown Reduction, are not in this list: they come from the Daevanion
boards, titles and other sources, and the **Details** window of the
Priorities card shows them in the same order.

![Gear](docs/images/gear.png)

### Gear Upgrades

The same advice as a to-do list, most useful first. Slots with nothing
worn stand at the top, each with the item to get. For each item worn it
shows which line to reroll, what to aim for, and how many tries that
takes on average.

Each item's reroll box starts with one word, **Sync** or **Reset**. A
Sync rerolls one chosen line; a Reset rerolls every line at once. A Reset
is advised only when the item holds no line worth keeping; with one marked
**keep**, **fine** or **keep for now** the advice is always Sync.

A line the item holds is kept when it is as good as the one that would
replace it: the program does not ask for tens of tries to gain less than
0.1% of damage.

An item that has no added line yet (the extra line a fully bound item can
get) ends its plan with adding one. That line does not go with a Gear
Transfer, so the plan keeps it for the least important of the lines the
item still lacks: the Syncs above aim for the others, and the added line
is Synced until it lands that one. Only when every other line is already
right does the added line take whatever is missing. An item that already
has an added line outside its ideal gets the same: its other lines are
Synced first, for the more important lines, and the added line's row in
the reroll box names the line it should land.

The skill lines the Build view counts on come first in an item's ideal
lines, before any stat: they are the lines the build's levels are
counted with, so an item asked for one is advised to roll it even where
few top players carry it there.

Beside the items, in a second column (below them in a narrow window), is the **Enchant order**: what to enchant next, one item
at a time, with what each step adds. Everything goes to +10 first (that
always succeeds), then to the maximum, weapon and accessories before
armour, then breakthrough to the levels the guides call worth the cost;
further stars are left to the player.
Runes come last and apart, because a failed rune enchant can destroy
the rune.

![Gear Upgrades](docs/images/upgrades.png)

### Arcana

Every arcana slot has its row, six on global servers (the Scales since
Season 2); an empty one says **Nothing worn** and has the card to get on
the right, chosen together with the worn cards. Its craft comes first and
waits for no enchant, since any card there only adds. The plan for the arcana cards. At the top is what to do now, one card
each: enchant it to the end, or craft a new one with the skills and the
set named. When nothing important can be lost, the new card replaces
the old one, which you feed to it to reach +5 at once. When some outcomes of
the craft would leave the slot worse than the old card (in **Players**:
a skill losing a level it holds, say Judgment at 20), the plan says to
make the new card beside it: keep the old card, enchant the new
one with other cards, and wear it only if it came out better. A craft
step says four things: the card to aim for (the ideal card's skills
and levels; **ideal card ↓** takes you down to that slot's cards), how
to get it (a dungeon drop, or a craft choosing the two skills named,
whose other two lines are random), what the craft changes in the skills
on average (say, Warding Strike +1.3, Shield Rush −2.5), and a link to
**Rate a card**, which tells whether the new card beats the old one. It advises
one craft at a time (a craft has a 7-day cooldown, and
what it rolls decides the next); the next craft shows once this one is
done. A craft's card is headed by
the card to make, with its set, and then the worn card it replaces, both
in bold, the picture being the new card's. Every card shows its grade on
the line under its name: the equipped card, its ideal lines and the best
card of the slot. The first card is marked **Up next**. Then come the
sets (**Equipped sets** and **Best cards' sets**), the equipped cards
(**Equipped arcana**) and **Rate a card** right under them. Last is the **Skills** table: every skill with
a goal in Build, or with levels from arcana or gear lines. It shows what
the build is to reach, not how it is set: **Goal** is the level from
Build's Goal column, which the cards are planned for (the Min and Max
that set it are Build's). Then come the level now, what the worn cards give, what the plan's
cards give once fully enchanted, the gear skill lines held and needed,
and whether the gear has room for them. Read across a row: Vicious
Strike, Goal 16, now 16, nothing from arcana now or in the plan, 2 gear
lines held of the 2 needed, reachable.
In Model a skill on a card shows what its levels add (10→12, 12→16,
16→20) when hovered.

Each row has three cards: the worn card, the same card with its ideal
lines, and the slot's best card, a Unique with four lines at +5 of the
set **Sets to wear** puts in that slot (where it is another set than the
worn card's, the note under its name says so). As in Gear, the scores
are all on the best card's scale: the best card is 100, and the other
two say how much of it they hold. Every line of the best card counts the
card's level of that skill, up to the best card's; a skill the best card
does not carry, or levels past its own, count nothing. A worn card with
Fury +2 and Insulting Roar +2, where the best card has Fury +4,
Insulting Roar +3, Enhance Health +1 and Guarding Seal +1, and with
Guarding Seal +3, holds 5 of its 9 levels: 56. A line's bar is green at the
right level, amber below it, and a darker orange where the worn card has more
levels than the best card, as Guarding Seal here. An ideal card of a lower
grade, with fewer lines or levels than the best card, scores below 100
too. In **Model**, once Sets to wear is worked out, the set counts too:
a card of another set than the best card's loses the part of the score
that the best card's set is worth in that slot beside its lines, by the
value model. A card of another set can then score well below 100 even
with the best card's very lines, because the set it lacks has to come
with a new card: a Mirror of Vigor with the lines of the best Mirror of
Indomitability, where two Indomitable Dedication cards are to be worn,
gives up the set's two-card bonus. The **Arcana score** at the top right
("vs best cards") is the average of those header scores, one per card:
how far the worn cards are from the best cards of their slots. It is not
counted against the ideal cards, because a card that is kept as worn is
its own ideal card and would always show 100.

The score says how far a card is from its ideal, not which card to
craft first. Two cards can be equally far from their ideals while a
craft on one changes far more than on the other. Which craft comes first
is the plan's, and it says why in skills.

How the best cards are chosen: they are the cards of the build. Skill
points, Daevanion, gear skill lines and cards are laid out together, and
the best cards are the set with which every Goal is reached.

What to do now is a step toward them, and cards are the last thing the
plan changes, at most two at a time. A new card takes crafts, a week's
wait between them and a lot of enchanting, so a fully enchanted card is
kept as it is worn: its ideal card is the worn card, with the same skills
and levels. A card still being enchanted keeps every level it holds; its
ideal card is what it has plus the enchants still to come, placed where
they add most. The two changes can be a craft, advised only when it adds
at least 5% to the mode's goal by the value model (in **Players**, a clear
step toward the levels top players hold), and, on global servers,
Redistributes of +5 cards, each only when its best draw adds at least 5%
too. Each change is chosen with the cards before it held as they will be,
so making it leaves the rest of the plan as it was, and a next change, if
one pays, comes up by itself. So the ideal cards can hold less than the
best ones, and the Goals stay what the whole build reaches.

**Rate a card**, under the equipped cards, scores a card that dropped or came out
of a craft before you wear it. Pick the slot, the card's skills and
their levels as the game shows them, one under another as on the card.
No enchant level is asked: a card starts with four lines at +1 and each
enchant adds +1 to one of them, so the levels tell it. Once all four
skills are chosen the answer comes at once, at every change: **New
card** and **Current card**, each with its enchant level and how much of
the ideal card it holds, as in the cards' headers. The better card is in
gold and marked **win**; it is decided by what wearing the new card
would change today, with the gear and the other cards as they are, and
when the two come out even neither is marked. A line under the answer
lists the skill levels the swap moves today, and which breakpoints (12,
16, 20) a skill reaches or loses, so the answer can be checked in the
game. A card can hold more of the ideal and still lose, when it costs a
level the build needs most.
No guess is made of where a card lands at +5: the enchants left fall on
its lines at random, and may fall badly. A skill the slot cannot roll is
refused with the reason.
Beside the slot, a list gives the card's set, the worn card's first. A
card of another set also changes the set bonuses and the card's main
stats: a line under the answer says how much that adds or costs, how much
the skills do, and the two together, and the win is decided on both.
Without **Sets to wear** (the Players source, Korean and Taiwanese
characters) there is no list, and the card is rated as one of the worn
set.

**Equipped sets** shows the set bonuses of the worn cards, a bonus not
reached greyed out. **Best cards' sets** shows the same for the best
cards further down, so the two can be compared.

**Sets to wear** (global, **Model**), under Best cards' sets: which mix of
arcana sets is worth most for the chosen mode, worked out from the
character's stats. Each set bonus is valued like a gear line, times how
much of a fight its condition holds (for example HP at 70% or more,
about nine tenths of a boss fight in the class's logs). A card's main
stats count as well: they are fixed by its set and part (a Primal Vigor
Chalice always carries Time, which gives Combat Speed; a Magic Armor
Bell carries Destruction, which gives Attack; a Protected Soul Mirror
carries Illusion, which gives Cooldown Reduction), so changing a card's
set changes them, and the order names each card by its part. Since Season 2
there are five sets; only the three new ones (Punishing Overture,
Protected Soul, Indomitable Dedication) fit the sixth slot, the Scales.
In **PvE+PvP** the fights with players decide, as for skill
specializations: monsters only choose between mixes those fights value
the same, and the figure is what the mix adds in a fight with a player.
The card names the mix, what it adds over the sets worn now, and the
order to change the cards in: where changing one card at a time would
first lose a bonus (four Primal Vigor becoming three), those cards are
worn together. Its tooltip names what the figure assumes and the bonuses and
main-stat effects nothing values yet. Under it, each card has a list to choose
its set: left at the first entry, the card follows the model (the entry
names the model's set); a set chosen there stays, and the rest of the mix
is worked out around it. The card then also names the model's own mix and
how much more it would add. **As the model** gives every card back.
Choices are kept per character and mode. A craft names the set to choose from this; with
**Players**, and off global, a craft keeps the worn card's set.

**Cards and sets**, under Skills, lists what every card of every set gives
at +5: a row for each kind of card, a column for each set with the
pictures of its cards before it, and the set bonuses of 2 and 4 cards at
the bottom (global). Each cell names the
card's god stat with its points and what they give, for example Life
[Yustiel] 30: HP increase +3%, Restoration +3%. The cards worn and the
best cards are marked. The best card of a slot names its god stat under
its name too, as the worn card does.

A card of one of the new sets is crafted differently: up to four of its
skills are chosen by filters (four filters cost 70 Mysterious Crystals
and 11 million Kina), so the craft step names the ideal card's four
skills. The levels still fall at random; at +5 the card can be
**Redistributed** (2 Mysterious Crystals and 100,000 Kina), which keeps
the four skills and draws their levels again. The plan uses it in two
stages: first every card is brought to 90% of its ideal card, then, once
all are there, it suggests tries toward the ideal card itself (each try
can also land lower, and cannot be undone). A worn card at +5 gets these
steps too when the plan picks it as one of its changes (see above), in
the plan and the Upgrade order, each with about how many tries it takes
and their cost; a card that "Sets to wear" moves to another set is never
picked, since a Redistribute keeps the set and the card is to be
replaced. The game does not say
how a Redistribute draws, so the counts take it to land like five
enchants.

![Arcana](docs/images/arcana.png)

### Daevanion

The Daevanion boards. **Current** shows the boards as they are now.
**Automatic** is the program's layout for the character's points. On Azphel it
opens first the nodes that matter most in PvP for the class: Status
Effect Chance and Resist and the golden PvP Damage Boost and Tolerance,
in the order of what each point is worth (a Templar gets every Status
Effect Chance node before a third Damage Boost); the small PvP nodes
serve as the way between them. It never gives back Status Effect Chance
or Resist below what the open nodes give now. With **Players** chosen,
Azphel is laid out like the other boards, by what the top players open,
and that rule does not apply. The layout grows in one direction: it
aims at the best layout for the next ten points, so a new point adds a
node on the way there instead of rearranging the board; it gives nodes
back (which costs Kinah in the game) only when that is worth at least
0.5% more. When the next node on the way costs more than the points
left, those points go on other nodes for now: such a node is drawn
hollow and listed "(for now)", and it is given back as soon as the next
node fits. While the nodes opened in the game are those of the layout,
it stays as it is until it is complete; a node opened beside it, other
points, or a clearly better layout changes it. **Top players**
shows what the strongest players of the class open. **Manual** lets you
click nodes yourself. The armory does not say how many points a board
pool has; the program takes the most points it has seen in open
nodes, so a node given back leaves its points to spend. When the character
gains points, type the new number next to the pool, as the game shows it.
A pool with no node open and no points typed asks for them, as there is
nothing to lay out yet.

A click on a board, or its **⤢** button, opens that board alone, with
larger nodes; in **Manual** they can be clicked there too. **‹** and **›**
go to the next boards, and **×**, Escape or a click beside the board goes
back to all of them.

With **Read and share** on, the open nodes come from the game itself. The
line at the top says which it is and when: **GAME** or **ARMORY**.

![Daevanion](docs/images/daevanion.png)

### Build

The skill levels, stigmas, titles and wings, against what the top
players and the community builds use. The **build calculator** at the top
lets you ask for a skill level and see what the gear, cards and boards
make of it. It is the one place where skill levels are shown.

Above it, **Accuracy and Critical Hit** shows the two stats a raid asks
for. For each there are two figures, for the character now and for the
finished build: without buffs, as the game's stat window shows it, and in a
boss fight, with the class's buffs and food. The lines below the table say
what each is made of: gear, manastones, passive skills and so on, then what
the fight adds, every buff with its size and how much of the time it is on.
Beside the points of Critical Hit stands the share of hits they make critical
on Eternal Ludra, Hard. The frame at the right shows what that boss needs of
both stats on Normal and Hard, with buffs and food. 50% is the most Critical
Hit gives. For 10 seconds after its stagger breaks every hit is critical;
those seconds are not counted, so a whole fight reads somewhat higher.
- **Food** is a choice between +100 Critical Hit, +100 Accuracy and none,
  since one food works at a time. The foods that give it are named.
- **At least** is the figure the build has to reach in a boss fight, with
  buffs and food. Left
  empty, PvE+PvP and Boss hold what Hard Ludra asks for; in DPS and PvP the
  build takes as much as is worth it. The grey figure in the field is the one
  the build holds or comes to. A figure the gear
  cannot reach is kept, and the section says how far the build comes.

In the build calculator each skill has a **Min** and a **Max**, side by side, each with the same
buttons, − the number +, and ↺ on the outer side once a level is set. Together they set the **Goal**, the level the
build gives the skill and the one the Arcana view plans the cards for.
Read a row as: Goal = the level to set (skill points and Daevanion) +
the gear skill lines in Gear + the levels the plan's cards give.
The Goals are what the program reaches by every means together: skill
points, Daevanion, gear skill lines and the best cards. No level is
counted twice, and no Goal is shown that the build does not reach.
**Min** is the least level the build is to reach. It is empty until one is
set; a Min set shows ↺, which takes it off. It comes before everything
else: the other skills' Goals, the cards and the gear lines are worked out
again around it at once, and the note above the table names what went
lower for it ("Defiance 12 → 8") and the cards that changed. Mins only
give way to each other: + stops at the most a Min can be with the other
Mins kept (the pointer over + says how much that is), and a level typed
past it is refused with the reason.
**Max** is empty at first: then a skill goes as high as its levels are
worth. A number in Max stops the build there. The Min can never pass the
Max and the Max never go under the Min: Min's + stops at the Max, Max's −
at the Min, and a number typed past them is refused with the reason.
Without a Max, its − sets one at the Goal; ↺ takes it off.

In **Model** the Goals weigh damage and staying alive together: Max HP,
Endurance, damage tolerance and the like count by how much longer the
character stands. Damage is not given up freely for it: the build stays
within 3% of the damage that skill levels chosen for one skill at a time
would give, and in the same way it never survives less than that by more
than 3% of Max HP. **DPS** counts damage alone. A skill the class does not
use in the mode gets no points, gear lines or card levels unless a Min asks
for them; points no other skill can take stay free, and the view says how
many. A skill the model cannot value (some heals and
utility skills) stands at the level half of the top players hold; the
pointer over its Goal says so. In **DPS** such a skill goes lower where its
levels would cost more than those 3%.

The build stays put: a line rerolled or a new card moves the Goals only
when another build is clearly better.

You can click − or + several times in a row. The number changes at each
click, and the build is worked out once, a little under a second after
the last one; until then the rest of the table still shows the build
before the change. You can step several skills in that time too. A number
typed in and ↺ are worked out at once. The buttons of the stigmas, of a
card's lines (**Edit** on a card) and of the points fields work the same
way. Soon after a start, before the most a Min can be with your other
Mins is known, + can go past what the build reaches: the change is then
refused, with the level it would reach, and the number goes back.
**Gear** says how many gear skill lines the Goal counts on, coloured
against the lines the gear holds (green enough, amber one short, red
more). A grey **−1** is a line worn now that the Goal does not count on, so
the Goal can stand under the level now. The pointer over it says whether the
line can be rerolled at once, or only when the build's cards are
worn. In **Model** a skill line has a price, the stat line it takes the
place of, and is taken only where the level is worth more.
A skill kept at a **rune** breakpoint is one it holds now (8, 12, 16 or
20): the breakpoint opens a specialization whose options the program
cannot put a number on (stamina, a chain skill, mobility), and most top
players hold the skill there, so the build keeps it before any other Goal;
only a Min comes first.

The Goals count on the best cards, not on the cards worn now, so a Goal can
stand above what the character reaches today. The Arcana view says which
card to craft or Redistribute first. A card set by hand with **Edit** is
part of the build at once, and the Goals follow it; **Automatic** on the
card takes it back.

Under it are the cards the build puts on each slot.

A level is coloured against its target the same way everywhere: green
when reached, amber when 1–2 levels short, red when further short. The
targets themselves are not coloured.

The calculator lists the skills in the game's own order, and beside the
table shows the same levels as the game's skill window does: icons with
their level, Active, Passive and Stigma, so the two can be compared at a
glance. ▲ or ▼ on an icon means its level goes up or down against what
the level now; a gold specialization with ▲ under an icon is one the new
level brings in.

The **Now** column is the level now. The game keeps five skill presets (three before Season 2),
each with its own levels, stigmas and bar. With **Read and share** on,
Now is the preset in use, as the game sent it at the last zone entry,
preset switch or level set in the skill window; the line over the icons
says so ("Read: GAME", in green, and the time), and with the preset's number once a preset
switch has said it (the game sends the number only when switching, so
after the program starts it shows from the first switch, by the skill
window or by the game's Equip Set keys). Without
it there is no Now column, and no ↑ / ↓ before the level to set: the
armory shows preset 1, whichever preset is in use, so its levels would
read as the character's when they may not be. The line over the icons
then says "Read: ARMORY", in amber, "only preset 1 visible", with the time the program last read the character's skills
there (the open tab reads them every two minutes), and points to **Read
and share**. A
preset read from the game counts only while the reading that read it
still runs: after the reading stopped for more than half a minute (Stop
reading in the tray, the computer off), the levels might have changed unseen, so the levels are preset 1
from the armory again, without the Now column, until the next zone entry
brings the preset in use. The same holds when the reading starts while
the game is already running (at the computer's start with the game left
open): the game says whose the
presets are only at a zone entry, so a preset switched before it is not
read, and the line says so: the preset comes when a dungeon, the Abyss
or an arena is entered or left, not with a teleport,
instead of pointing to Read and share. A
preset switched within a zone sends its skills but not its bar, so the
bar is read at the next zone entry. The button **How skill presets are
read**, at the top of that line, opens a window with the steps: turn on
Read and share once, have the reading running before entering the world
in AION 2, then switch the skill preset once to another and back. It works only for characters
of the account logged into AION 2 on this computer. The window also opens
by itself the first time Build is shown, once.

The **Level to set** column is the level the game's skill window should
show, all parts counted, once the skill points are set as advised (hold
the pointer over the number for the level from skill points alone). Skill points are the easiest part of a
build to change, so they are fitted to the boards, cards and gear lines
the character has today and spend the whole pool. The colour compares
the level with the level asked; what is still missing comes from the
cards and gear lines the Arcana and Gear Upgrades views propose. With the
**Players** source the points stay as they are. ↑ or ↓ before the
level means its skill points go up or down against Now.

The armory shows only the points spent, not those left free. If the
game's skill window shows free points under the skills, type that number
in the **Free skill points** field above the table, and the table shows
where they go. The program remembers the most points it has seen, even
after a restart, because in the game the pool only grows. So the field
needs changing only when points are left free, and once you spend them
in the game the number goes down by itself. With **Read and share** on,
the points spent are the ones the game sends, for the skill preset in
use, at every level set, reset and preset switch; the free points still
need typing once, because the game does not send the total. Once the
game has sent the points spent, the free points typed correct the total
either way, so a total counted too high can be lowered. Before that, a
number that would leave fewer points than the program saw before is not
taken at once, since the game never takes points back and the points
spent may be counted short: a line under the field says the number does
not match what the program counts, and its **Take** button takes it
anyway, when the game's window shows that number. The same holds for
the free stigma points. After the reading
starts while the game is already running, the game names the character
only at the next zone entry; until then level changes are not read, and
the levels are preset 1 from the armory, without the Now column. A preset switch after that zone entry
brings the points spent. Points no level can take, and a
skill whose level in the armory does not add up, are named beside the
field.

The **Priorities** card lists what comes first in every view. Its
**Details** button opens a window of its own with the reasons, for the
tab shown in the main window; it follows the main window as tabs, modes
and the source change. **Stats** lists each stat in its place with the
largest line of it the worn items can roll, what one point (or 1%) of it
adds to the chosen mode's damage and survival (**Model**), what one full
line adds (the number the list is ranked by), and the share of top
players carrying it, and in words why it stands where it does. The
stats the model values are ranked among themselves by what one full
line adds; a stat the model cannot value keeps the place the top
players give it, so the list mixes both without one group pushing the
other aside. Percent and flat stats share one list. In
PvE+PvP the line's worth is split into its monsters part and its
open-world PvP part. **Skills** lists the skills in the levelling order
with their level, their aim and the reason for the aim.

At the top, **Upgrade order** says in a few lines what to do first so
that the next step is not wasted. It does not rank by gain or by price;
it follows what depends on what. The cards decide how many skill lines
the gear still has to carry: a craft that raises Pummel can make a Pummel
line on a ring unnecessary. So a Sync that aims for a skill the next
arcana step raises waits for that step, and the rest can be done
alongside. It does not repeat the lists: each line names the view with
the details, and clicking the name opens it.

| Line | What it says |
|---|---|
| First | a new Daevanion layout (if the chosen one differs from the boards), then the empty slots to fill, then the card enchants and the craft the Arcana plan advises, and how many more crafts follow; or that the arcana have nothing to do now |
| Alongside | gear enchants: they change no line and no skill level, so they wait for nothing |
| Alongside / After | how many Syncs can be done now and how many wait for the arcana step (hold the pointer over a number for the items) |

The order is worked out from the build, so a change of an asked level or
a pinned card changes it too. After a step is done, the program reads the
character again and the order follows from the new cards and gear.

The stigmas stand in the Build calculator too, after the passive skills,
with their Goal and the level to set, so
every skill level is in one place; the Specializations table stands right
of the skill icons. A stigma has a **Min** and a **Max** that work as a
skill's: the stigma is slotted at its Min at least, goes higher when the
points are worth more there than elsewhere, and never goes above its
Max; the other stigmas are fitted around it in the points and slots
left. A Max of 0 leaves the stigma out. Levels chosen by the program
stand at 5, 10, 15 or 20, where each opens an option; only the points
left over raise one stigma between them. As for a skill, the Min is empty
until one is set, and + stops at the most the points left allow (the
pointer over + says how much). A stigma has no Gear.
This works the same with **Model** and **Players**; only where the set
comes from differs: the program's valuation, or the stigmas most players
slot, at the levels most of them hold.
Right under the calculator, **Compared with the players' choices** shows
the Active skills and **Stigmas** tables: how often the top players put
each one on the bar or slot it. With **Model** chosen, **Recommended** is the
program's own set: the stigmas and levels worth most in the chosen mode
for the stigma points the character's levels already cost, in as many
slots as the top players fill. In PvP each stigma counts as often as
players really use it in fights, so a long-cooldown escape such as
Salvation or Tenaciousness counts for more than its cooldown alone
suggests. A stigma the program cannot value (a shield for the party, for
example) keeps its slot and level, tagged **kept as held**. On a boss, a
stigma that guarantees a Block, a Parry or an Evasion (Shield of
Protection, Focused Defense, Focused Block, Evasion Stance) is tagged
**player's choice**: whether it earns a slot depends on the boss, on a
party-wiping attack or heavy hits it can take, which the fights' average
cannot tell. The program keeps it at the level held and does not add it
when it is not slotted; a level asked in the Build calculator sets it.
Under the table, a note says how many stigma points the set
is for, which of its stigmas are not learned yet, and what 25, 50 or 75
more stigma points would buy. The armory does not show stigma points
left unspent, so type them in **Free stigma points** under Free skill points, as
the game shows them; the set is then worked out for those too. As with
skill points, the program remembers the total and the number goes down
by itself when the points are spent in the game. The set always counts
every stigma point the game says is spent: when the levels read so far
cost less (a preset read while stigmas were being changed), the note says
how many points are on levels not read yet; the game sends them again
when a dungeon, the Abyss or an arena is entered or left. With
**Players**, the column shows the
level most top players hold instead.

![Build](docs/images/build.png)

Beside the skill icons in the Build calculator, the **Specializations** table goes through each
active skill's five options. The idea: the game does not show anyone's
choices, but the best players' boss fights uploaded to a public combat log site do. For
every option the table shows how many of those players took it, among
those whose skill level already opens it. Point at a number to see the
option's text.

With **Read and share** on, a **Now** column shows the options the skill
holds in the preset in use, read from the game at a zone entry and at
every option chosen there. The game keeps an option in every slot
whatever the level, so options in slots the skill's level does not open
yet are greyed. Now is green when the open slots hold the set in
**Take**, amber when they do not. After a preset switch within a zone
the column waits for the next zone entry: the game does not send the
whole bar at a switch.

For classes whose recommendations have been checked (Templar, Gladiator, Ranger, Sorcerer and Assassin so far; Assassin's still to be checked with players), the
**Take** column says which options to choose at the skill's level, in the
mode you have chosen. The level is the one the Build
calculator says to set, so asking a skill higher or lower there changes
the options too. The same numbers stand under each active skill's icon
beside the calculator. The rule behind it:

| Skill level | Options to take | Options open |
|---|---|---|
| 8–11 | 1 | 1, 2, 3 |
| 12–15 | 2 | 1–4 |
| 16–19 | 2 | 1–5 |
| 20 and up | 3 | 1–5 |

The options in **Take** stand in the order to put them in the slots, the
most important first. The slots open one after another (the first at 8,
the second at 12, the third at 20), so the first slot holds the option
the set would lose most without. Options the program cannot put a
number on (marked with a star) come after those, the one most players
take first. The **Now** column keeps the order of the slots in the game.

With **Players** chosen, **Take** is the options most of those
players take, as many as the level allows, the same in every mode, the
most taken first, with no stars and no notes.

With **Model**, the recommended options are highlighted in the row. They are chosen by
what each option is worth, not by how popular it is, so they can differ
from what most players take. That happens most in PvP, because the
players counted were fighting bosses. In PvP the program assumes you can
meet anything: a duel, a group, an enemy who cuts healing.

How to read the marks:

| Mark | Meaning |
|---|---|
| `*` after a number | The option is taken for a reason other than its value; the **Notes** column says which: most of the best players take it and the program cannot put a value on it, or, in PvP, it lets the skill be used while moving, or lengthens the reach of a skill that rushes to the target; both always take a slot. |
| **Notes** column | Why a starred option is taken, then "to weigh:" the open options the program cannot value (range, hitting several targets, knocking back, a text it does not understand). |
| "–" in an option column | The skill's level does not open that option yet. |
| "–" in Take | Below level 8 a skill has no slot. |

The program cannot read which options the character has chosen, because the armory
does not show them. Compare the table with the character's skill window in the game.
The table is shown for characters on global servers only, because all the
fights it counts were played there.

**Titles.** One title is worn in each of the three categories, Attack,
Defense and Etc. Each category's card shows the worn title, and, for
characters on global servers, the three titles of that category worth
most to wear in the tab's mode, with what each adds to the mode's goal
by the value model; the worn one is tagged **worn** and its own figure
is under it. Only what a title gives while worn counts: what it gives
for owning it counts whichever title is worn. A stat the model cannot
put a number on (Evasion, Block, Penetration, potions,
Move Speed) adds nothing and is named under the title, and so is a stat
whose unit is not known. The armory does not say which titles a
character owns, so the list can name one not yet earned. Below come the
titles the top players of the class wear most.

### Genus Insight

The best line for each slot of the five pet Genus boards, for the
character in the tab and its mode. Each line is ranked by what it adds at
the top of its range, worked out from the character's own stats together
with the ideal lines in Gear, so the boards and the gear do not both go
for a stat only one of them needs; the number beside it is that gain in
percent of the damage over a fight (defence lines are counted the same
way, as the damage they let the character keep dealing). Two lines stand
side by side where the second adds nearly as much as the first; the one
that is rolled more often comes first, and either is fine. That holds for
one slot at a time: the same swap in every slot would leave the character
short of the first line's stat. Hover over a line
to see the next best ones in the slot. The tooltip of the **Best line**
heading names the lines the program cannot value yet; a line's tooltip names
those of its slot. A board's own lines (Cogni Damage Boost, Fera Defense)
count only against monsters of that genus, so none is aimed for.

An analysis re-rolls every slot that is not locked, and each locked slot
makes the next analysis dearer. So it pays to roll many slots together and
to lock a slot only once it holds a roll worth keeping. The line says which
rolls those are: **keep 12–20** means that a roll from 12 up is worth
locking and a lower one is worth rolling again. From there on, an analysis
brings the slot something better less than once in 50.

The **Holds** column shows what each slot has now, with its amount. Beside
the slot's number stands one of two tags, and the rows to roll again are
highlighted:

| Tag | Meaning |
|---|---|
| **keep** | Lock this slot. The line is counted as it is, and the gear, titles and other boards are chosen around it. |
| **roll again** | An analysis easily brings something better. |

In the corner, in place of the Gear score, stands the **Genus score**: the
lines held against every slot holding its best line at the top of its range,
which is 100 (few boards ever come near it), and how many slots hold a line
worth keeping. A slot counts by what its best line adds. While no line held
is known (the armory does not show the boards), the Gear score stays there.

What the slots hold comes from one of two places:

- **From the game.** With **Read and share** on, the program reads the
  boards at every zone entry and every roll at once; a line above them says
  when. The game keeps
  several sets of boards and does not say which one is meant for PvE or for
  PvP. The program takes the set in use; another one can be chosen in the
  same line, for PvE and for PvP separately.
- **By hand.** Click a board (or its **⤢** button) to open it alone, choose
  the line of a slot and type the amount it rolled. An amount the slot
  cannot roll is refused, with the reason. This is also the way to enter a
  line rolled while nothing was read; the next zone entry or roll replaces
  it.

The boards belong to the whole account, so another character on it may be
shown other lines.

![Genus Insight](docs/images/genus.png)

### The overlay over the game

While lines are rolled or nodes opened, the plan is needed in the game, not
in another window. **Alt+O** shows a small window over the game with the part
of the plan being worked on; the same keys, or its **×**, close it. **Change**
under **⚙** takes other keys: a letter or digit with Ctrl or Alt, or an F key. The
planner has to be running; its window can be behind the game or minimized.

```
┌──────────────────────────────────────────────┐
│ ⠿ [Soul bind|Genus|Daevanion|Skills|Arcana]× │  ← takes clicks
│ ‹              Necklace         1 / 13     › │
├──────────────────────────────────────────────┤
│ keep     Attack            30                │  ← clicks here
│ reroll   Critical Hit      40                │    go to the game
│ Sync  Aim for: Combat Speed, Impact Hit      │
│ GAME 12:04:59                 character · PvE│
└──────────────────────────────────────────────┘
```

| View | What it shows |
|---|---|
| **Soul bind** | one item: which lines to keep, which to reroll and what to aim for. The items go in the order of the slots; it opens at the most useful one of **Gear Upgrades**. A slot with nothing worn keeps its place, as **Nothing worn** with the best item to get, and is opened first |
| **Genus** | one board: what each slot holds, whether to roll it again, and from which roll the best line is worth keeping |
| **Daevanion** | one board with the nodes to open (dashed ring) and to refund (red frame) for the layout chosen in the planner, and the points of its pool, spent and left |
| **Skills** | the skill window's icons with the level to set for each; under an icon to change stands from what to what, such as 16 → 8. The free skill and stigma points are over them |
| **Arcana** | one worn card: which of its lines the ideal card has too and which are too low, under **Not on this card** the ideal card's lines it lacks, and whether to enchant it, craft another or redistribute its levels; for an empty slot, **Nothing worn** and the best card to get |

**‹** and **›** go through the items or boards; a click on the framed name
between them lists them all, and another takes one. With **Read and share** on, the
overlay turns by itself to the item, card or board just changed in game (a
slot just emptied too) and shows
the change within a second, each of its lines marked **checking**; the advice
follows a few seconds later. The bottom line says where
the data comes from, **GAME** or **ARMORY**, and when it was read. The overlay
shows the character being played. When no tab is open for that character, it
says so: **Open a tab** finds the character in the armory and opens one,
**Not now** shows the last character's plan. This needs **Read and share**
on, and one entry into a dungeon, the Abyss or an arena, or a login, since
the reading began. At most 17 tabs can be open; with all of them taken, one
has to be closed first. The planner's window goes to the tab of the same
character when the overlay opens and when another character is played; a tab
clicked there afterwards stays.

A window or a board only opened in game changes nothing in the overlay: the
game does not tell. The view is then chosen on the bar, and the overlay opens
with it next time.

The game does not tell how many points are not spent yet. **−** and **+** set
the number the game shows, and the plan is worked out for it a moment later;
it goes down by itself as points are spent. A click on the number lets a new
one be typed: Enter sets it, Esc keeps the old one. The game gets no keys
meanwhile; it has them back after either, or after five seconds without a key.

The dotted grip on the left moves the overlay; it opens in the same place next
time.

| Symptom | Likely cause | What to do |
|---|---|---|
| Alt+O does nothing | another program holds these keys; **⚙** says so | close that program, and the planner takes the keys within ten seconds; or choose other keys with **Change** |
| The overlay is behind a full-screen game (Linux) | the system package `gtk-layer-shell` is missing; **⚙** says so | install it (`libgtk-layer-shell0` on Debian and Ubuntu) and start the planner again |
| Another program needs Alt+O | the planner holds the keys for the whole desktop | choose other keys with **Change** under **⚙**, or untick **Alt+O shows and hides it** there |
| A letter such as ó can no longer be typed (Windows) | the right Alt counts as Ctrl+Alt, and the keys chosen are Ctrl+Alt with that letter | choose keys without Ctrl+Alt together |

### TOP 5

The five strongest characters of the class right now. Click one to open
it in a new tab. The "Ranking" column is the place and combat power in
the ranking the list comes from, which can lag behind the armory.

### Servers

The character's server against the server it meets in the artifact sieges of the
current pairing (the game pairs servers anew every two weeks, and two
servers of one faction can be paired). The heading names the opponent
and when the next siege starts.

- **Strength** compares the two servers' 100 strongest characters:
  combat power (the middle one, the top ten, the 100th), item level,
  how many of the character's class are among them, the biggest legions and the
  classes. The higher number of each pair is highlighted. It also shows
  how many characters each server has, at every level and at level 45,
  and how many were added in the last 7 days. The game publishes no
  population, so these counts come from aion2tierlist.com, which counts
  what the official character search finds on each server (alts
  included). Other sites count differently and give other numbers. Below
  the counts: the server's place in its region, how its count changed
  over the last month, and how many characters are below level 20, from
  20 to 44, and at 45 (many fresh characters below 20, or many mains at
  the cap). The 100 strongest come from aion2data.com.
- **Sieges** shows each server's record (wins – draws – losses), how many
  artifacts it held at the end of its sieges, and its last five results,
  newest first.
- The next card lists every siege the two servers have fought, newest
  first, with how many of the three artifacts each side held when it
  ended.
- **Opponents of** the character's server lists every server it has
  fought, newest first: one row for each run of sieges against the same
  server, with the dates, the number of sieges, wins – draws – losses and
  the artifacts each side held at their ends, added up. The siege tracker
  lists only about the last six weeks, so the program keeps every siege
  it has read; the list grows from the first time Servers is opened.
  When the server's record counts sieges older than any the program has
  read, a line under the table says how many.
- **All servers in the character's region**, below: Elyos on the left, Asmodians on
  the right, strongest first. A server's score (0–100) is the average of
  where it stands in the region on four things: characters at level 45,
  item level and combat power of its 100 strongest (the middle one and
  the top ten). The game says it pairs servers by population, combat
  power, gear, past siege results and PvP activity; of these, the four
  above put today's opponents closest together in the list (on average
  about 4 places apart, against about 16 for random pairs), so a
  server's close neighbours, of either faction, are its likely next
  opponents. The number in front of each server is its place in the
  whole region. The character's server and its opponent are highlighted.

Every tab shares one copy of this data: the siege data is read again
after an hour, the character counts and the server rankings after a day.
The character's server and its opponent are read first, then the rest of the region
in the background, one server every two seconds (the list says how many
are read so far). **Check again** reads the siege data, the character
counts and those two servers now. The view is for global servers only: neither source covers Korea or
Taiwan.

### Comparing two characters

**Compare**, in the row of buttons under the character's name, puts this
character and another one side by side, to show where each is ahead. It
asks with whom: the characters open in the other tabs are listed, and
**Another character…** opens the search for one that is not open yet.
The comparison gets a tab of its own, named after both ("Varro ⇄
Aerith"). It is always of two characters; several comparisons can be
open, each in its own tab. They are not kept when the program closes.

![Two characters compared](docs/images/compare.png)

Both characters are shown as they are now, and the comparison follows
them as they are read again. The first character is always on the left.
In every table their two numbers stand next to each other in the middle:
the better one is bright, and the green ▲ on its outer side says by how
much. A stat only one of them has shows "—" for the other and counts as
0. More is better, except for MP Cost, where less is.

- **Stats**: the same sums as in the Stats view. **Only differences**
  leaves out the rows where both are equal.
- **Gear**: slot by slot, both items with their item level, enchant,
  exceed and lines, then the wings and the theostones. The score of an
  item depends on the mode and on **Model** or **Players**, so scores are
  shown only when both characters' tabs are set to the same ones; if they
  are not, a line at the top says so.
- **Arcana**: what all cards give together, the sets with their bonuses,
  then card by card.
- **Daevanion**: what all boards give together, then each board twice,
  side by side. A green ring marks a node open on that character's board
  only.
- **Build**: the levels of the skills and stigmas, a level in brackets
  being one that is not on the skill bar, and the titles worn with what
  they give. **Only differences** works here too.

Characters of two classes have different skills and boards, so those are
listed next to each other without saying who is ahead; stats and gear are
compared as usual. The specializations picked and the Genus Insight lines
are not in the comparison, because the armory does not show them for other
players. When
one of the two tabs is closed, its character stays in the comparison as
last read, and a line under its name says so. While a character is read for
the first time, the loading window covers the comparison; the bar at the
bottom says what is being read for each of the two.

## Common situations

| If you want to… | Do this |
|---|---|
| Follow a second character | Click **+** and search for it. |
| See where one character is ahead of another | Open one, click **Compare** under its name and choose the other. |
| See the effect of a change you just made in the game | Click **Changed in game**; the views stay grey until the change arrives. |
| Plan for PvP instead of monsters | Click **PvE+PvP (1vs1)** or **PvP (mass)** at the right end of the view buttons. |
| See what the top players take instead of the program's own valuation | Click **Players** next to it (**Model** goes back). |
| See one Daevanion or Genus board larger | Click the board, or its **⤢** button. |
| Start the Daevanion layout again by hand | Daevanion → **Manual** → **Start again from current**. |
| Remove the program (Windows) | Settings → Apps → Aion2 Gear Planner → Uninstall. |
| Remove the program (Linux, `.deb`) | `sudo apt remove aion2-gear-planner` |

## What can go wrong

| What you see | Likely cause | What to do |
|---|---|---|
| "Windows protected your PC" | The installer is not signed yet. | More info → Run anyway. |
| The search finds nothing | Wrong region, or fewer than two letters typed. | Choose "All regions" and type more of the name. |
| A change made in the game does not show | The armory has not been updated yet. | Wait a few minutes, then click **Refresh now**. |
| A tag **outside the standard map** or **on a special map** next to the combat power | The armory saved the character on a map that evens everyone out, so its number says nothing about the gear. | Nothing to do. The program shows the last number read elsewhere, and updates once the game saves the character on another map. |
| Genus Insight says the boards have not been read from the game | **Read and share** is off, or the character has not entered a zone since it was turned on. | Turn it on under ⚙ and enter or leave a dungeon, the Abyss or an arena (a teleport is not enough), or set the lines by hand in a board opened by a click. |
| "the armory asked to slow down" in the bar at the bottom | Many requests went to the armory in a short time (many tabs, the TOP 5 check, another copy of the program). | Nothing to do: the program waits and goes on by itself. |
| A note under the character's name | A source could not be read (the armory, or a fan site). The note says which. | Usually it works again at the next check. If it stays, report it. |
| A bracelet says "not in the item catalog" | The bracelet is newer than the data the program carries, and bracelets differ too much for an estimate. | The program fetches newer data by itself when it sees such an item; if that data does not have the item yet either, the note stays until the source adds it. |
| An item says "No database has this item's line values yet" | The item is newer than the game data the program carries, so its lines were put together from items of the same kind: the lines and their chances are certain, the ranges exact where a fully bound copy showed them, the rest taken from a known item of about the same level and so at times a little low. The note's tooltip says how many came from where. | Nothing; the note goes once the game data has the item, which the program checks for by itself. |
| The tray icon has a red border | The reading was stopped in its menu, or it cannot run. | Click the icon: **Start reading**, if it can be clicked; else the first line says why. |
| The tray icon stays yellow in the game | None of the game's traffic is seen. | See "When the game runs but nothing is read". |
| The window stays empty | The program could not start its window. | Report it, with what your system is. |

## Reading and sharing combat data

One option, off until it is turned on. At the first start the program
asks about it: **Read and share** turns it on, **Cancel** leaves it off.
The answer can be changed at any time under ⚙ (Settings), at the left
end of the tab bar.

When on, the program reads the fights from the game's own network
traffic while the game runs, as damage meters do. It sends three things,
so that the program's valuation can be checked against many players' real
fights, in every class:

| What | When | What is in it |
|---|---|---|
| The own character's fights, whole | After about ten minutes of play | Every cast, hit, heal and buff between the character and those it fights, in order, with the time between them; the character's class, stats, skill levels and specializations; the map |
| Counts of the fights between players | Every ten minutes | How often each skill is used, how long the fights last, whether crowd control lands, the character's damage by skill, how fast players take its HP and how often it falls |
| Sums of the character's fights with ordinary monsters | Once a day, after midnight UTC | Its class, the number and length of the fights, how many monsters died and how fast, and per skill its uses, hits, damage and kills. A day with under two minutes of fights is not sent |

No name leaves the computer, neither the character's nor anybody else's,
and no server, id or legion. In the whole fights the other players are a
number and a class. The hour is sent with each, never the minute; it lets
fights of one game update be told from those of the next. The receiving
service also keeps the time they arrived, and a random number made for the
installation, by which its data can be found and deleted on request. The
chat is neither kept nor sent.

At most 5 MB of whole fights are sent a day, about 11 hours of play. The
rest waits for the next day. Until they are sent the fights wait on the
computer, with the character's own name in them, and are deleted
afterwards.

A few things about the character playing are kept on the computer under its
name, so that its tab shows them (see "How it stays current"): the skill
preset in use, the titles it owns, the items it wears, its stat sheet, its
Genus Insight boards and its open Daevanion nodes. The titles, items,
boards and nodes are never sent; the skill levels and stats go only as
part of the whole fights, without the name.

The risk: NCSOFT has approved no tool that reads the game's traffic, and
the game's licence forbids third-party tools in general terms. No ban
for using a damage meter has been made public. Turning the option on
carries the same risk to the game account as using a damage meter. The
program only reads: it changes nothing in the game and sends nothing to it.

| System | What turning it on asks |
|---|---|
| Linux, `.deb` | Nothing: the package gives its small reader the right to read the network when it is installed. The reader reads only the game's traffic. |
| Linux, AppImage | The system's administrator password, once: the program installs a small reader that alone may read the network, and only the game's traffic. When an update brings a new reader, the program asks at its start to install it, with the password once more. |
| Windows | Npcap, a free packet capture driver (the one Wireshark uses), installed from its own page, npcap.com, with its default options: the program says so and opens the page, and starts reading by itself once Npcap is there. Nothing is asked at later starts. If Npcap was installed with "Restrict Npcap driver's access to Administrators only", nothing can be read; installing it again without that option fixes it, and the program says so too. |

Settings shows whether the traffic is being read, whether the game is
running, and when the game's traffic last came, how many ten-minute
parts were counted and sent, and **Show what would be sent**, the exact
data before anything is sent (today's fights with monsters as far as
they have come, and the first 200 lines of the next file of whole
fights), and the last attempt to send. Parts counted while
nothing could be sent (no connection, or version 0.1.0, which had no
receiving service yet) wait on the computer and go with the next
attempt. If the receiving service refuses the data, Settings shows its
answer with the time, the parts keep waiting, and the program tries
again half an hour later.

### Reading with the planner closed

Fights are often played without the planner open. So, with **Read and
share** on, a second box is ticked unless it is unticked: **Keep reading
when the planner is closed**. It is in the question at the first start
and under ⚙ (Settings), below Read and share.

The reading runs as a program of its own, apart from the planner's
window. With the box ticked:

- The reading starts with the system at login, without a window, and
  goes on whether the planner is open or not. Closing the planner closes
  only the planner.
- Opening the planner starts the reading if it is not running, so it
  also reads on a computer that was not restarted since Read and share
  was turned on.
- An icon in the system tray shows the state of the reading by the colour
  of its border:

  | Border | Meaning |
  |---|---|
  | Red | Nothing is read: the reading is stopped, or cannot run (the menu's first line says why) |
  | Yellow | The reading runs, and no game traffic comes: the game is closed (seen within seconds), or has sent nothing for two minutes |
  | Green | The game's traffic is being read |

- Its menu has a line with the same in words and how many parts were sent,
  then **Open the planner** and **Quit the planner** (the window; the
  reading goes on), **Start reading** and **Stop reading**. After Stop
  reading the icon stays, and nothing is read until Start reading, there
  or under ⚙, or the next login. Opening the planner does not start it.
- After a short break (an update, or Stop and Start within half a minute)
  the reading goes on with the same character as soon as the game confirms
  it, which it does within seconds in a fight and may take minutes while
  the character stands idle. After a longer one it needs a dungeon, the
  Abyss or an arena to be entered or left, as at any start within the
  game.
- There is never a second copy reading: a second start of the reading
  ends by itself.
- After an update the reading follows by itself: within a minute of the
  program being replaced it starts the new version in its place, and a
  newer planner opened meanwhile replaces an older reading at once.

Unticking the box removes the start at login and the icon; the reading
then runs only while the planner is open, and ends with it.

Where **Read and share** was already on before this box existed, the box
comes ticked after the update: the program starts reading at the next
login. Unticking it under ⚙ keeps the old behaviour.

| System | How it starts at login | Removed when |
|---|---|---|
| Linux | An entry in `~/.config/autostart`. From an AppImage it names the AppImage file, rewritten at each start, so a newer version's file takes over. | The box is unticked. Uninstalling the `.deb` or deleting the AppImage leaves the entry, which the desktop then skips. |
| Windows | A value under the user's "Run" key in the registry. | The box is unticked, or the program is uninstalled. |

On Linux the icon needs the system's tray library
(`libayatana-appindicator3`, installed with the `.deb`). Where it is
missing, Settings says so and the reading goes on without an icon;
opening the planner from the menu shows its window. Some desktops (GNOME
without an extension) show no tray icons at all. There the program still
runs, and unticking the box, or turning Read and share off, is the way
to stop it.

### When the game runs but nothing is read

The reading watches whether the game is running. If the game has been
running for a few minutes and none of its traffic has come, the reading
starts again on its own, once, and looks at the network connections
anew. If still nothing comes, Settings and the tray icon say so, with
what to try:

- **A connection booster or a VPN** (ExitLag, for example) can carry the
  game's traffic past where it is read. With ExitLag, the program reads
  the game's connection where ExitLag hands it over on the computer
  itself, which needs Npcap's "Support loopback traffic" (ticked by
  default when Npcap is installed). If that is not enough, set ExitLag's
  packet redirection method to **Legacy - NDIS** in its settings;
  ExitLag then asks to restart the computer. Playing once without the
  booster or VPN shows whether it is the cause.
- **A network connection that came later** (Wi-Fi joined after the
  login, a cable plugged in, a VPN switched on, the computer woken from
  sleep) is picked up by itself, on Linux at once, on Windows within
  half a minute; nothing to do.
- **Starting the reading again by hand**: Stop reading, then Start
  reading in the tray icon's menu.

If none of this helps, **Send logs** (below): the logs name every network
connection the reading opened or could not open, and why.

## Sending the logs

The program writes what it does to log files: one for the planner and
one for the reading. It keeps this run's and the previous one's of each,
so a problem that ended in a restart can still be sent. When something
goes wrong, open ⚙ (Settings) and click **Send logs** under "Logs": the
end of the logs (up to 1 MB) goes to the developer, with the program's
state at the moment of the click, and the panel shows a report number.
Put that number in the issue or email about the problem, so the two can
be matched. One report a minute is taken: after a report the button
waits, and the panel says in how many seconds the next one can be sent.

The state is what the developer needs to see why the program chose what
it shows: the version, whether Read and share is on and the reading is
actually reading, and for each tab its settings, the skill levels read
from the game, and what the program picked (the options to take, the
skill levels, the ideal cards, the stigmas). The logs also note each
time the game's skill preset was read, with its levels.

Nothing is sent until the button is clicked. The logs and the state name
the characters opened in tabs and say what the program read and when;
the home folder
(the part of a path with the user's name) is written as `~`. **Open the
logs folder** shows the files themselves, to read them first or to attach
them to an email instead.

## Where it keeps its files

| What | Windows | Linux |
|---|---|---|
| Tabs and settings | `%APPDATA%\aion2-gear-planner` | `~/.config/aion2-gear-planner` |
| Saved characters and downloaded data | `%LOCALAPPDATA%\aion2-gear-planner` | `~/.cache/aion2-gear-planner` |
| Logs (`logs` inside the folder above) | `%LOCALAPPDATA%\aion2-gear-planner\logs` | `~/.cache/aion2-gear-planner/logs` |
| Start at login ("Keep reading when the planner is closed") | registry: `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, "Aion2 Gear Planner reader" | `~/.config/autostart/aion2-gear-planner-reader.desktop` |

The program also reads, without changing them, the files of a combat
logger if one is installed: in its folder under `%APPDATA%` on Windows;
on Linux in the game's Proton folder in the Steam library, or the Wine
prefix the logger runs in (`~/.wine`, `$WINEPREFIX`, a Bottles bottle).
From its combat logs it reads the character's stats and, for the PvP
valuation, how that character used its stigmas in its own fights. Only
these counts are kept (in the second folder above, so they outlive the
logger deleting its older logs); nothing of them is sent anywhere.

Deleting the second folder is safe: the program reads everything again.
Deleting the first one forgets your tabs and the choices you made in
them.

## Reporting a problem

Open an issue on the program's page on GitHub
(github.com/raman78/aion2-gear-planner-release, the **Issues** tab), or
write to aion2planner@gmail.com. Say:

1. What you did and what you expected.
2. What the window showed instead (a screenshot helps).
3. Which character and server, and PvE or PvP.
4. Windows or Linux, and which version.
5. The report number from **Send logs** (see "Sending the logs").

## Donations

The program is free, all of it. **♥ Donate**, at the top of the window,
opens the program's [Buy Me a Coffee page](https://buymeacoffee.com/raman_donate)
in the browser, for anyone who would like to support the work. A donation is
voluntary and unlocks nothing: every feature works the same without one. The
payment is made there; the program neither handles it nor learns of it.

## The licence in short

The full text comes with the program (`LICENSE.md`). In short:

- The program is free. It is for your own, non-commercial use.
- Do not modify, decompile or redistribute it.
- It comes without any warranty. The advice is the program's reading of
  public data, and what you spend in the game is your decision.
- AION is a trademark of NCSOFT. This is an unofficial fan tool, not
  affiliated with NCSOFT or with the sites it reads.
- The skill and stat descriptions come from the game data on
  [Aion2Data](https://aion2data.com) and [Shugo.GG](https://shugo.gg).
- The line values of items and the wings' effects come from
  [Aion2Data](https://aion2data.com), and since a game update until it has
  them from [MetaBot.GG](https://metabot.gg/en/aion-2/items); an item's or a
  wing's name in the window links to its page.

The open-source parts it uses, and their licences, are listed in
`THIRD-PARTY-NOTICES.html`, next to the program.
