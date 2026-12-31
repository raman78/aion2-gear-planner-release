# Aion2 Gear Planner

Aion2 Gear Planner reads a character from the official AION 2 armory and
works out what to improve next: which gear lines to reroll and how likely
each try is, which arcana cards and skill levels to aim for, how to lay
out the Daevanion boards, and which Genus Insight lines are worth it. It
compares the character with the strongest players of its class, and it
follows the character by itself: a change made in the game shows up a
few minutes later, or at once with the optional reading of the game's
traffic.

It is free, for Windows and Linux. It reads the public armory and a few
public fan sites; it changes nothing in the game.

![The Build view](docs/images/build.png)

## Download

The installers are on the
[download page](https://github.com/raman78/aion2-gear-planner-release/releases/latest):

| System | File |
|---|---|
| Windows 10 or 11 | `…_x64-setup.exe` |
| Debian, Ubuntu, Linux Mint | `…_amd64.deb` |
| Any other 64-bit Linux | `…_amd64.AppImage` |

Windows warns "Windows protected your PC" because the installer is not
signed with a paid certificate: **More info**, then **Run anyway**. The
[user guide](MANUAL.md#installing) walks through each system.

## Using it

Start the program, type part of a character's name, and click the
character in the list. The first read takes about a minute; after that
the views follow the character on their own. The [user guide](MANUAL.md)
explains every view, the idea behind it and the rules it follows.

## Reading combat data (optional)

The program can read the fights from the game's own network traffic, as
damage meters do, and send them, so that its valuation is checked against
real fights of every class. The character's own fights go whole, without
names; of the other players' only counts go. It is off until it is turned
on. The program only reads: it changes nothing in the game and sends nothing
to it. Third-party tools may be against the game's terms, so it is used at
one's own risk, like any damage meter. See
[Reading and sharing combat data](MANUAL.md#reading-and-sharing-combat-data).

## What changed

Each version's changes are in the [change list](CHANGELOG.md).

## Problems and questions

Open an issue in the **Issues** tab of this page, or write to
aion2planner@gmail.com. **Send logs** under ⚙ (Settings) sends the
program's log and gives a report number to quote. The
[user guide](MANUAL.md#reporting-a-problem) says what else helps to
include.

## Donations

The program is free. Anyone who would like to support the work can do so
through [Buy Me a Coffee](https://buymeacoffee.com/raman_donate); a donation is
voluntary and unlocks nothing.

## Licence

The program is free for personal, non-commercial use; it may not be
modified, decompiled or passed on. The full text is in
[LICENSE.md](LICENSE.md), and the open-source parts it uses, with their
licences, in `THIRD-PARTY-NOTICES.html`.

AION is a trademark of NCSOFT. This is an unofficial fan tool, not
affiliated with NCSOFT or with the sites it reads.
