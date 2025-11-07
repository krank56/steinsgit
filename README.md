# STEINSGIT

```
    _____ _____ _____ _____ _   _  _____ _____ _____ _____
   /  ___|_   _|  ___/  ___| \ | |/  ___|  __ \_   _|_   _|
   \ `--.  | | | |__ \ `--.| \| |\ `--.| |  \/ | |   | |
    `--. \ | | |  __| `--. \ . | |`--. \ | __  | |   | |
   /\__/ / | | | |___/\__/ / |\  /\__/ / |_\ \_| |_  | |
   \____/  \_/ \____/\____/\_| \_/\____/ \____/\___/  \_/

```

> *"El Psy Kongroo"*

**An interactive Git learning game inspired by Steins;Gate**

Learn Git commands by navigating through time, exploring alternate timelines,
and resolving temporal paradoxes. Your repository is a spaceship. Your files
are crew members. Your commits are moments in time. And you're trapped in a loop.

---

## The Premise

Welcome aboard the **SS Temporal**, Commander. You are the captain of a small
research vessel equipped with an experimental time drive. Your mission was
simple: explore anomalies in the Chronos Sector. But something has gone
terribly wrong.

The time drive has malfunctioned, trapping your crew in a **72-hour temporal
loop**. Just like in Steins;Gate, you must navigate through different worldlines
(Git branches), make critical decisions (commits), and converge timelines (merges)
to reach the Steins Gate - the one true timeline where everyone survives.

**The only way to escape is to master Git.**

---

## Quick Start

### Installation

```bash
git clone https://github.com/krank56/steinsgit.git
cd steinsgit
```

### Start Playing

```bash
# Check your current status
git status

# View the ship's temporal log
git log --all --graph --oneline

# Read the situation
cat README.md
cat CAPTAINS_LOG.txt

# Check on your crew
cat crew/captain.txt
cat crew/engineer.txt
cat crew/scientist.txt
cat crew/medic.txt

# Assess ship systems
ls systems/
cat systems/time_drive.txt

# Read the player guide
cat GAME_GUIDE.txt
```

---

## How to Play

This game is played **entirely through Git commands**. Your spaceship is this
repository, your crew are files, and their status/inventory are the file contents.
Time travel is achieved through Git operations.

### Game Mechanics

```
+------------------+-------------------------+
| Git Command      | Game Meaning            |
+------------------+-------------------------+
| Commits          | Moments in time         |
| Branches         | Alternate worldlines    |
| Merging          | Converging timelines    |
| Conflicts        | Timeline paradoxes      |
| Checkout         | Time travel             |
| Reset            | Emergency temporal reset|
| Stash            | Quantum storage         |
| Rebase           | Rewriting history       |
| Cherry-pick      | Extract specific events |
| Tags             | Space-time waypoints    |
+------------------+-------------------------+
```

### Your Mission

1. **Assess the situation** - Read files and logs to understand what happened
2. **Explore timelines** - Use `git checkout` to travel between branches
3. **Gather information** - Each timeline contains crucial discoveries
4. **Merge worldlines** - Combine timelines using `git merge`
5. **Resolve paradoxes** - Fix merge conflicts to reconcile contradictory realities
6. **Escape the loop** - Find the one true timeline where everyone survives

---

## Timeline Structure

The game currently has three main worldlines:

```
    * main (DISASTER - you are here)
    |\
    | \
    |  * timeline/investigate-anomaly
    |  |  (Dr. Tanaka discovers the source)
    |  |
    * timeline/repair-drive
       (Marcus attempts repairs)
```

View the complete timeline graph:
```bash
git log --all --graph --oneline
```

---

## Learning Objectives

By playing this game, you'll learn:

- [x] **Basic Git navigation** - checkout, status, log, branch
- [x] **Branching and merging** - Creating and combining branches
- [x] **Merge conflict resolution** - The main learning objective!
- [x] **Advanced techniques** - stash, cherry-pick, rebase, reflog
- [x] **Git best practices** - Through interactive storytelling

---

## Documentation

- **GAME_GUIDE.txt** - Step-by-step walkthrough for beginners
- **ADVANCED_MECHANICS.txt** - Advanced Git techniques and challenge modes
- **HINTS.txt** - Stuck? Get hints here (minimal spoilers)
- **CAPTAINS_LOG.txt** - The ship's log (changes per timeline)

---

## For New Players

If you're new to Git or the game, follow these steps:

1. Read this README
2. Check the current situation: `cat CAPTAINS_LOG.txt`
3. Read the player guide: `cat GAME_GUIDE.txt`
4. Explore both timelines:
   ```bash
   git checkout timeline/repair-drive
   cat CAPTAINS_LOG.txt

   git checkout timeline/investigate-anomaly
   cat DISCOVERY.txt
   ```
5. Return to main and try to merge: `git checkout main`
6. Follow the instructions in GAME_GUIDE.txt

---

## For Educators

STEINSGIT is designed to teach Git through engaging narrative gameplay:

- **Self-paced learning** - Players explore at their own speed
- **Practical application** - Real Git commands, not simulations
- **Safe environment** - Everything is local, mistakes are learning opportunities
- **Multiple solutions** - Encourages creative problem-solving
- **Progressive difficulty** - From basic navigation to advanced techniques

Perfect for:
- Computer science courses
- Coding bootcamps
- Self-taught developers
- Team Git training sessions

---

## Challenge Modes

For experienced Git users:

```
+--------------------------------------------------------------+
| ADVANCED CHALLENGES                                          |
+--------------------------------------------------------------+
| [ ] Complete using git rebase instead of git merge          |
| [ ] Create your own timeline branch with custom solution    |
| [ ] Use only git cherry-pick to escape (no merges!)         |
| [ ] Resolve all paradoxes without seeing merge conflicts    |
| [ ] Tag every major decision, create perfect timeline map   |
+--------------------------------------------------------------+
```

See ADVANCED_MECHANICS.txt for more challenges!

---

## Features

```
+------------------+------------------------------------------+
| Feature          | Description                              |
+------------------+------------------------------------------+
| Immersive story  | Inspired by Steins;Gate time travel      |
| Multiple endings | Your choices matter                      |
| No installation  | Just Git and a text editor               |
| Fully offline    | No internet needed after cloning         |
| Cross-platform   | Works on Windows, Mac, Linux             |
| Open source      | Modify and extend as you wish            |
+------------------+------------------------------------------+
```

---

## Contributing

Found a bug? Have ideas for new timelines? Want to add more crew members?

Contributions are welcome! This is a learning project, and we'd love to see:
- New timeline branches with different scenarios
- Additional crew members (new files with backstories)
- More ship systems to manage
- Alternate endings
- Translations
- Better documentation

Fork, create a branch, and submit a PR!

---

## Lore & Inspiration

STEINSGIT is a tribute to **Steins;Gate**, the beloved visual novel and anime
series about time travel, alternate worldlines, and the consequences of changing
the past. Like Okabe Rintaro with his Phone Microwave, you'll manipulate time
itself - but instead of D-Mails, you'll use Git commits.

```
Steins;Gate Concept    <--->    STEINSGIT Equivalent
-------------------            ---------------------
Worldlines                     Git branches
Reading Steiner                git reflog (seeing all timelines)
D-Mail                         git cherry-pick (send changes through time)
Time leaps                     git checkout (travel to different points)
Convergence                    git merge (timelines converging)
Steins Gate                    The perfect merge (victory condition)
```

*El Psy Kongroo, fellow lab members.*

---

## License

This project is licensed under the MIT License - see the LICENSE file for details.

STEINSGIT is a fan project and is not officially affiliated with Steins;Gate,
5pb., Nitroplus, or any related parties. All references to Steins;Gate are for
educational and tribute purposes.

---

## System Requirements

```
[REQUIRED]
- Git (2.0 or higher recommended)
- A terminal/command prompt
- A text editor (for resolving merge conflicts)

[OPTIONAL]
- Patience (time loops can be tricky)
- A sense of adventure
```

---

## Support

- **Stuck?** Check HINTS.txt or GAME_GUIDE.txt
- **Confused about Git?** ADVANCED_MECHANICS.txt has detailed explanations
- **Found a bug?** Open an issue on GitHub
- **Want to discuss?** Start a discussion on GitHub

---

## Acknowledgments

- **Steins;Gate** - For inspiring this project with its brilliant time travel mechanics
- **The Git community** - For creating such a powerful yet teachable tool
- **All playtesters** - For helping make this game better

---

```
"The universe has a beginning, but no end. — Infinity.
 Stars, too, have their own beginnings, but their own power
 results in their destruction. — Finite.
 It is those who possess wisdom who are the greatest fools.
 History has shown us this.
 You could say that this is the final warning from God to
 those who resist."

                                        — Okabe Rintaro
```

---

**Ready to begin your journey through time?**

```bash
cat GAME_GUIDE.txt
```

**El Psy Kongroo.**

```
    [==================================]
    |  TIME DRIVE: MALFUNCTIONING      |
    |  LOOP STATUS: ACTIVE             |
    |  ESCAPE ROUTE: UNKNOWN           |
    |                                  |
    |  >> INITIALIZING GIT COMMANDS... |
    [==================================]
```
