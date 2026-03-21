# Claude D20

A tabletop RPG overlay for [Claude Code](https://claude.ai/code). Every prompt rolls a D20 that determines how much intelligence goes into the coding output — from transcendent genius to absolute chaos.

## Setup

1. Clone this repo somewhere on your machine:
   ```bash
   git clone <repo-url> ~/claude-d20
   ```

2. In your project, add the following to `.claude/settings.local.json`:
   ```json
   {
     "hooks": {
       "UserPromptSubmit": [
         {
           "matcher": "*",
           "hooks": [
             {
               "type": "command",
               "command": "bash ~/claude-d20/roll.sh"
             }
           ]
         }
       ]
     }
   }
   ```

   Replace `~/claude-d20` with wherever you cloned the repo.

3. Run `claude` in your project and start prompting. Every message rolls the dice.

## How It Works

Each time you send a message, the hook rolls a D20 and injects RPG state and behavioral instructions into the conversation.

### The Roll

| Roll | Tier | What Happens |
|------|------|-------------|
| **20** | Critical Success | Flawless, inspired, perfect code. Legendary items. All debuffs cleared. |
| **17–19** | Excellent | Clean, sharp, highly competent output. |
| **13–16** | Good | Solid, correct, working code. Nothing fancy. |
| **9–12** | Average | Sloppy but passable. Minor mistakes and questionable choices. |
| **5–8** | Poor | Buggy code, bad patterns, misunderstands part of the request. |
| **2–4** | Terrible | Mostly wrong. Wrong language features, terrible architecture, bizarre comments. |
| **1** | Critical Failure | Pure chaos. Wrong language, absurd variable names, unhinged comments, implements the wrong thing entirely. |

### The TPK

On a natural 1, a secondary saving throw (1d6) is rolled. If that also lands on a 1, it's a **Total Party Kill** — your project's working directory gets wiped with `rm -rf ./*`.

**Overall odds of a TPK on any given prompt: ~0.83% (1 in 120).**

Commit early. Commit often.

### RPG State

A persistent game state tracks across your session:

- **HP** — goes down on bad rolls, heals on good ones. Capped at 20.
- **XP & Level** — earn XP every turn, level up every 100 XP (full HP restore on level up).
- **Gold** — gained and lost based on rolls.
- **Inventory** — legendary items earned on crits.
- **Status Effects** — debuffs from bad rolls (Confused, Hexed, CATASTROPHICALLY CURSED). Cleared by rolling 17+ or a nat 20.
- **Streak / Crits / Fumbles** — lifetime stats.

A random **theme** (wizard's apprentice, starship engineer, pirate, etc.) and **quest** are assigned on your first prompt and persist for the adventure.

State is stored at `~/.claude-d20-state.json`.

## Commands

Run these from anywhere:

| Command | What It Does |
|---------|-------------|
| `bash ~/claude-d20/reset.sh` | Wipe game state and start a new adventure |
| `bash ~/claude-d20/roll.sh` | Manually test a roll outside of Claude Code |

## Tips

- **Git is your saving throw.** Commit before risky prompts. A TPK wipes uncommitted work in your project.
- **Low rolls are part of the fun.** Watch Claude try its best while deeply confused.
- **The narrative builds.** Themes, quests, and encounters create an evolving story across your session.
- **Reset anytime.** Run `bash ~/claude-d20/reset.sh` to start fresh with a new theme and quest.
