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
  public fan sites. It never touches the game. If a combat logger runs on
  the same computer, the program also reads the character
  stats it saves (read only), which makes the Model valuation exact for
  characters played there (see "Model and Players").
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

The installers are on the program's [download page](https://github.com/raman78/aion2-gear-planner-release/releases/latest). The program
does not update itself: a new version appears there, with a list of what
changed.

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

When a newer version is out, a **Version … is out** button appears at
the right end of the tab bar; it opens the download page. The program
asks GitHub once at each start, and sends nothing with the question. It
does not update itself:
download the new version from the [download page](https://github.com/raman78/aion2-gear-planner-release/releases/latest) and install it
the same way: it replaces the old one (for the AppImage, use the new file
instead of the old). Your tabs, settings and saved characters are kept in
folders of their own (see "Where it keeps its files"), so they stay.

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

Once a minute the program asks the armory for the combat power of the
character in the tab you are looking at; the other tabs ask every five
minutes, and at once when you switch to one whose minute has passed. When that number changes (after a Sync, an enchant, a new item),
or when a Daevanion node opens, it reads the whole gear again and works
every view out anew. Under the name you see when the gear was last read.
**Refresh now** asks at once.

The armory itself only updates after the game saves the character. That
happens a short while after a change, so a change made in the game can
take a few minutes to show here.

The program shows the last saved state at once when it starts, then
checks the armory.

## Boss, PvP and PvE+PvP

The **PvE+PvP (1vs1) | Boss | PvP (mass)** switch at the right end of
the view buttons decides what the character is built for. Gear lines,
cards, skills, Daevanion and Genus lines are chosen differently for each.
Each tab keeps its own choice.

- **PvE+PvP (1vs1)**: the open world, ordinary monsters and fights against
  one to three players. Most monsters die in a second or a few, so what
  counts is damage, and the
  skills that hit hardest at the start. With **Model**, monsters are
  valued from recorded farming on the world's monsters where the program
  has it (for now the Templar), which also shows skills whose cooldown
  resets on a kill; else from training dummy fights; for the other
  classes from boss fights, and the window says so.
- **Boss**: boss fights, steady damage over the whole fight.
- **PvP (mass)**: the Abyss's mass fights; crowd control and survival
  weigh more.

PvE+PvP is mostly farming, with PvP mostly as defence: everything in it
counts the monsters 70% and PvP 30%. With **Players**, a line counts 30%
of how many top PvP players carry it and 70% of how many top PvE players
do. Status Effect Chance and Resist (a must in PvP), Move Speed, and the
stats that work in both (Attack, Attack increase, Accuracy) always count
in full. Where a view has nothing to blend it follows PvP; Theostones
show both lists, so you can engrave one stone of each.

## Model and Players

The **Model | Players** switch, next to the PvE / PvP switch, decides
how lines and skill levels are chosen. It applies to every tab.

- **Model** (the default) works out what each gear line and each skill
  level adds to the character: how much more damage over a fight, with
  survival counted in. It starts from the character's own stats. When the
  game is played on this computer and a combat logger keeps its files
  here, the program reads the game's own full stat sheet from them;
  otherwise it uses the stats from the character's page plus a typical
  amount for what that page leaves out. Lines and options it cannot put a
  number on (Move Speed, healing others, party support, and a few more)
  stay as the top players have them.
- **Players** follows the top players: a line or a level is chosen
  because most of them take it.

Some differences you will see in Model: a skill that only works on a
boss in Stagger gets no level aim in PvP; a skill dealing a large share
of the damage, or used all the time, is aimed at 20; passives are aimed
by what their levels add.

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
| Arcana, Build | With **Players**, skill goals can go past 20, up to the level most of the region's top players hold (for example 25 for stigmas). **Model** stops at 20 for the active and passive skills it values (it does not value levels past 20 yet); stigmas keep the players' goals, and a note under the Stigmas table says the model does not work them out there. |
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

## The views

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

One row per item. On the left is the item worn, with each line's
value against the best it can roll. In the middle is the same item with
the lines it should have. On the right is the best item for that slot.
The tag before each line says what to do with it: **keep**, **reroll**,
**fine**, or **keep for now**. The two numbers at the top right score the
whole gear: against its own ideal lines, and against the best gear.
The small number after each line is, in Model, what that line adds at
its best roll, in percent of the damage over a fight; for lines Model
cannot value, and for skills, it is the share of top players carrying
it (the caption under each item says which).

![Gear](docs/images/gear.png)

### Gear Upgrades

The same advice as a to-do list, most useful first. For each item it
shows which line to reroll, what to aim for, and how many tries that
takes on average.

Beside the items, in a second column (below them in a narrow window), is the **Enchant order**: what to enchant next, one item
at a time, with what each step adds. Everything goes to +10 first (that
always succeeds), then to the maximum, weapon and accessories before
armour, then breakthrough to the levels the guides call worth the cost.
Runes come last and apart, because a failed rune enchant can destroy
the rune.

![Gear Upgrades](docs/images/upgrades.png)

### Arcana

The plan for the arcana cards. At the top is what to do now, one card
each: enchant it to the end, or craft a new one with the skills and the
set named. When nothing important can be lost, the new card replaces
the old one, which you feed to it to reach +5 at once. When the old card
holds a skill at a level you would lose (say Judgment at 20), the plan
says to make the new card beside it: keep the old card, enchant the new
one with other cards, and wear it only if it came out better. It advises
one craft at a time (a craft has a 7-day cooldown, and
what it rolls decides the next); other cards worth a craft later say so
among the finished cards. The first card is marked **Up next**. Below that are the goals: each skill,
the level to reach, where it is now and where the plan takes it. In
Model the level to reach is the one worth reaching (see "Model and
Players"), and each skill on a card shows what its levels add
(10→12, 12→16, 16→20); in Players it is the level most top players of
the class hold it at. Then come the cards already
finished, each with a short reason why there is nothing more to do on
it, and last a table of every skill in the plan.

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
node fits. **Top players**
shows what the strongest players of the class open. **Manual** lets you
click nodes yourself. The armory does not say how many points a board
pool has; the program works it out from the open nodes. When the character
gains points, type the new number next to the pool, as the game shows it.

![Daevanion](docs/images/daevanion.png)

### Build

The skill levels, stigmas, titles and wings, against what the top
players and the community builds use. The **build calculator** at the top
lets you ask for a skill level and see what the gear, cards and boards
make of it. It is the one place where skill levels are shown. **Asked**
starts at the recommended level of each skill, tagged **goal**: the
levels up to it add most, those past it little, so a higher level to set
is fine (hold the pointer over the Asked heading for the rule, over the
tag for the level). A skill with no recommended level has an empty field;
the pointer over it says why.
Under it are the cards the build puts on each slot, and beside them the
gear skill lines (+1 each) the asked levels need.

A level is coloured against its target the same way everywhere: green
when reached, amber when 1–2 levels short, red when further short. The
targets themselves are not coloured.

The calculator lists the skills in the game's own order, and beside the
table shows the same levels as the game's skill window does: icons with
their level, Active, Passive and Stigma, so the two can be compared at a
glance.

The **Level to set** column is the level the game's skill window should
show, all parts counted, once the skill points are set as advised (hold
the pointer over the number for the level from skill points alone). Skill points are the easiest part of a
build to change, so they are fitted to the boards, cards and gear lines
the character has today and spend the whole pool. The colour compares
the level with the level asked; what is still missing comes from the
cards and gear lines the Arcana and Gear Upgrades views propose. With the
**Players** source the points stay as they are.

The armory shows only the points spent, not those left free. If the
game's skill window shows free points under the skills, type that number
in the **Free skill points** field above the table, and the table shows
where they go. The program remembers the pool, so the field needs
changing only when points are left free. Points no level can take, and a
skill whose level in the armory does not add up, are named beside the
field.

The **Priorities** card lists what comes first in every view. Its
**Details** button opens a window of its own with the reasons, for the
tab shown in the main window; it follows the main window as tabs, modes
and the source change. **Stats** lists each stat in its place with the
largest line of it the worn items can roll, what one point (or 1%) of it
adds to the chosen mode's damage and survival (**Model**), what one full
line adds (the number to compare stats by), the share it is ranked by and
the share of top players carrying it, and in words why it stands where it
does: a stat the model cannot value keeps the top players' order. In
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
| First | a new Daevanion layout (if the chosen one differs from the boards), then the card enchants and the craft the Arcana plan advises, and how many more crafts follow; or that the arcana have nothing to do now |
| Alongside | gear enchants: they change no line and no skill level, so they wait for nothing |
| Alongside / After | how many Syncs can be done now and how many wait for the arcana step (hold the pointer over a number for the items) |

The order is worked out from the build, so a change of an asked level or
a pinned card changes it too. After a step is done, the program reads the
character again and the order follows from the new cards and gear.

The stigmas stand in the Build calculator too, after the passive skills,
with the recommended level and the level to set, so
every skill level is in one place; the Specializations table stands right
of the skill icons. A stigma's level can be set by hand in **Asked**, like
a skill's: the program keeps it and fits the other stigmas around it in
the points and slots left. As for a skill, the field first shows the
program's level (tagged goal); 0 leaves the stigma out, an empty field gives
it back to the program, and **Max** is the most the points left allow.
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
example) keeps its slot and level, tagged **kept as held**. Under the table, a note says how many stigma points the set
is for, which of its stigmas are not learned yet, and what 25, 50 or 75
more stigma points would buy. The armory does not show stigma points
left unspent, so type them in **Free stigma points** under Free skill points, as
the game shows them; the set is then worked out for those too. With
**Players**, the column shows the
level most top players hold instead.

![Build](docs/images/build.png)

Beside the skill icons in the Build calculator, the **Specializations** table goes through each
active skill's five options. The idea: the game does not show anyone's
choices, but the best players' boss fights uploaded to a public combat log site do. For
every option the table shows how many of those players took it, among
those whose skill level already opens it. Point at a number to see the
option's text.

For classes whose recommendations have been checked (Templar, Gladiator, Ranger, Sorcerer and Assassin so far; Assassin's still to be checked with players), the
**Take** column says which options to choose at the skill's level, in the
mode you have chosen (PvE or PvP). The level is the one the Build
calculator says to set, so asking a skill higher or lower there changes
the options too. The same numbers stand under each active skill's icon
beside the calculator. The rule behind it:

| Skill level | Options to take | Options open |
|---|---|---|
| 8–11 | 1 | 1, 2, 3 |
| 12–15 | 2 | 1–4 |
| 16–19 | 2 | 1–5 |
| 20 and up | 3 | 1–5 |

With **Players** chosen, **Take** is simply the options most of those
players take, as many as the level allows, the same in every mode, with
no stars and no notes.

With **Model**, the recommended options are highlighted in the row. They are chosen by
what each option is worth, not by how popular it is, so they can differ
from what most players take. That happens most in PvP, because the
players counted were fighting bosses. In PvP the program assumes you can
meet anything: a duel, a group, an enemy who cuts healing.

How to read the marks:

| Mark | Meaning |
|---|---|
| `*` after a number | The option is taken for a reason other than its value; the **Notes** column says which: most of the best players take it and the program cannot put a value on it, or, in PvP, it lets the skill be used while moving, which always takes a slot. |
| **Notes** column | Why a starred option is taken, then "to weigh:" the open options the program cannot value (range, hitting several targets, knocking back, a text it does not understand). |
| "–" in an option column | The skill's level does not open that option yet. |
| "–" in Take | Below level 8 a skill has no slot. |

The program cannot read which options the character has chosen, because the armory
does not show them. Compare the table with the character's skill window in the game.
The table is shown for characters on global servers only, because all the
fights it counts were played there.

### Genus Insight

The best line for each slot of the five pet Genus boards, and the order to
roll the slots in. Tick a slot once it holds the recommended line.

![Genus Insight](docs/images/genus.png)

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
- The last card lists every siege the two servers have fought, newest
  first, with how many of the three artifacts each side held when it
  ended.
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

## Common situations

| If you want to… | Do this |
|---|---|
| Follow a second character | Click **+** and search for it. |
| See the effect of a change you just made in the game | Click **Refresh now** and wait a minute. |
| Plan for PvP instead of PvE | Click **PvP** at the right end of the view buttons. |
| See what the top players take instead of the program's own valuation | Click **Players** next to it (**Model** goes back). |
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
| A note under the character's name | A source could not be read (the armory, or a fan site). The note says which. | Usually it works again at the next check. If it stays, report it. |
| An item says "not in the item catalog" | The item is newer than the data the program carries. | The program fetches newer data by itself when it sees such an item; if that data does not have the item yet either, the note stays until the source adds it. |
| The window stays empty | The program could not start its window. | Report it, with what your system is. |

## Reading and sharing combat data

One option, off until it is turned on. At the first start the program
asks about it: **Read and share** turns it on, **Cancel** leaves it off.
The answer can be changed at any time under ⚙ (Settings), at the left
end of the tab bar.

When on, the program reads the fights from the game's own network
traffic while the game runs, as damage meters do, and counts them as they
come: how often each skill is used in fights between players, how long
the fights last, whether crowd control lands, and the recorded
character's damage by skill. Nothing of the traffic is kept: neither the
chat nor any name is written to disk. Every ten minutes the counts are
sent, and only they: no names, ids, legions or times. They let the
program's PvP valuation be checked against many players' real fights.

The risk: NCSOFT has approved no tool that reads the game's traffic, and
the game's licence forbids third-party tools in general terms. No ban
for using a damage meter has been made public. Turning the option on
carries the same risk to the game account as using a damage meter, and
the question says so.

| System | What turning it on asks |
|---|---|
| Linux, `.deb` | Nothing: the package gives its small reader the right to read the network when it is installed. The reader reads only the game's traffic. |
| Linux, AppImage | The system's administrator password, once: the program installs a small reader that alone may read the network, and only the game's traffic. When an update brings a new reader, the program asks at its start to install it, with the password once more. |
| Windows | Npcap, a free packet capture driver (the one Wireshark uses), installed from its own page, npcap.com, with its default options: the program says so and opens the page, and starts reading by itself once Npcap is there. Nothing is asked at later starts. If Npcap was installed with "Restrict Npcap driver's access to Administrators only", nothing can be read; installing it again without that option fixes it, and the program says so too. |

Settings shows whether the traffic is being read and when the game's
traffic last came, how many ten-minute parts were counted and sent, and
**Show what would be sent**, the exact data before anything is sent, and
the last attempt to send. Parts counted while nothing could be sent (no
connection, or version 0.1.0, which had no receiving service yet) wait on
the computer and go with the next attempt. If the receiving service
refuses the data, Settings shows its answer with the time, the parts
keep waiting, and the program tries again half an hour later.

## Sending the logs

The program writes what it does to a log file. It keeps this run's and
the previous one's, so a problem that ended in a restart can still be
sent. When something goes wrong, open ⚙ (Settings) and click **Send
logs** under "Logs": the end of both logs (up to 1 MB) goes to the
developer, and the panel shows a report number. Put that number in the
issue or email about the problem, so the two can be matched.

Nothing is sent until the button is clicked. The logs name the characters
opened in tabs and say what the program read and when; the home folder
(the part of a path with the user's name) is written as `~`. **Open the
logs folder** shows the files themselves, to read them first or to attach
them to an email instead.

## Where it keeps its files

| What | Windows | Linux |
|---|---|---|
| Tabs and settings | `%APPDATA%\aion2-gear-planner` | `~/.config/aion2-gear-planner` |
| Saved characters and downloaded data | `%LOCALAPPDATA%\aion2-gear-planner` | `~/.cache/aion2-gear-planner` |
| Logs (`logs` inside the folder above) | `%LOCALAPPDATA%\aion2-gear-planner\logs` | `~/.cache/aion2-gear-planner/logs` |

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

## The licence in short

The full text comes with the program (`LICENSE.md`). In short:

- The program is free. It is for your own, non-commercial use.
- Do not modify, decompile or redistribute it.
- It comes without any warranty. The advice is the program's reading of
  public data, and what you spend in the game is your decision.
- AION is a trademark of NCSOFT. This is an unofficial fan tool, not
  affiliated with NCSOFT or with the sites it reads.

The open-source parts it uses, and their licences, are listed in
`THIRD-PARTY-NOTICES.html`, next to the program.
