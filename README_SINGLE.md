# YASH Hosting Bot (Single File)

Saari features same — ab sirf **1 main Python file**.

## Files
- `hosting_bot.py`  — poora bot (UI + premium emoji + backup sab andar)
- `requirements.txt`
- `.env.example` → copy karke `.env` banao

## Run
```bash
pip install -r requirements.txt
cp .env.example .env   # BOT_TOKEN + OWNER_ID bharo
python hosting_bot.py
```

## Important
- Sirf **ek** instance chalao (409 Conflict se bachne ke liye)
- Premium emoji ke liye updated Telegram app use karo
- BUTTON_PREMIUM_ICONS=1 .env mein rakho (default on)

## Features (same as before)
- Upload .py / .js / ZIP, live console, stop/restart
- Auto missing-module install + requirements.txt
- VIP, storage limits, backups, mandatory channels
- Premium emoji messages + button icons
