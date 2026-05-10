# ♦ King of Diamonds — Telegram Bot

A multiplayer King of Diamonds game (Alice in Borderland) for Telegram.

---

## Setup

### 1. Create your bot
1. Open Telegram and message [@BotFather](https://t.me/BotFather)
2. Send `/newbot` and follow the prompts
3. Copy your **bot token** (looks like `123456:ABC-DEF...`)
4. Also send `/setprivacy` → select your bot → choose **Disable**
   (so the bot can read messages in groups)

### 2. Deploy to Railway (recommended)

1. Go to [railway.app](https://railway.app) and sign in with GitHub
2. Click **New Project → Deploy from GitHub repo**
3. Push these files to a GitHub repo first, or use **Deploy from template**
4. In your Railway project → **Variables** → add:
   ```
   BOT_TOKEN = your_token_here
   ```
5. Railway auto-detects the Procfile and runs `python bot.py`
6. Done — your bot is live 24/7!

### Deploy to Render (alternative)

1. Go to [render.com](https://render.com) → New → **Background Worker**
2. Connect your GitHub repo
3. Build command: `pip install -r requirements.txt`
4. Start command: `python bot.py`
5. Add environment variable: `BOT_TOKEN = your_token_here`
6. Deploy!

---

## How to Play

### In a group chat:
| Command | Description |
|---------|-------------|
| `/newgame` | Create a new game (you become host) |
| `/join` | Join the current game |
| `/begin` | Host only — start the game |
| `/scores` | Show current scores |
| `/endgame` | Host only — cancel the game |

### Submitting numbers:
- When a round starts, **DM the bot directly** with your number (0–100)
- Your pick stays secret until everyone submits
- Results are posted to the group automatically

---

## Game Rules

**Base rule (always active):**
- Pick a number 0–100
- Average of all picks × 0.8 = target
- Closest player wins, everyone else loses 1 point
- Reach −10 points → eliminated

**Rule 1** (unlocks after 1st elimination):
- If 2+ players pick the same number → all of them lose a point (even if closest)

**Rule 2** (unlocks after 2nd elimination):
- If the winner picks the exact target number → all other players lose 2 points instead of 1

**Endgame:**
- Last player standing wins
- 0 vs 100 dynamic emerges naturally in 2-player scenarios

---

## File Structure
```
bot.py          # Main bot logic, all command handlers
game.py         # In-memory game state manager
requirements.txt
Procfile        # For Railway/Render
README.md
```

---

## Notes
- Game state is stored in memory — restarting the bot clears all active games
- Supports 2–6 players per game
- Multiple games can run simultaneously in different group chats
