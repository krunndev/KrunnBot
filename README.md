# Krunn Bot – Official Telegram Bot

**Bot link:** [https://t.me/KrunnBot](https://t.me/KrunnBot)  
**Channel:** [https://t.me/KrunnChannel](https://t.me/KrunnChannel)

---

## 🧠 About the Bot

Krunn is a feature-rich Telegram bot developed for entertainment, social interaction, and in-chat games. Built entirely by an independent developer, it includes:

- 🎲 Mini-games (roulette, PvP, pets, NFT-like items)
- 🏦 Economy system (balance, inventory, marketplace)
- 🛡️ Anti-spam and moderation tools
- 📊 Leaderboards and player logs
- 📦 Item system with drops, loot, and shop
- 🎉 Special events and in-bot activities

---

## 💡 Why This Bot?

Unlike generic bots, Krunn offers a **fully gamified experience inside Telegram** — all in a single bot file, fully maintained and updated by the developer.

The project is a solo indie initiative and does not represent a company or business entity.

---

## 📣 Updates

All updates and new features are published on our official channel:  
[https://t.me/KrunnChannel](https://t.me/KrunnChannel)

---

## 📬 Contact

For questions or support, contact the developer via Telegram:  
[@t3stn3t](https://t.me/t3stn3t)

---

## 🚀 Development & Setup

To run this bot locally, follow these steps:

1.  **Install dependencies:**
    Make sure you have Python 3 installed. Then, install the required packages using pip:
    ```bash
    pip install -r requirements.txt
    ```

2.  **Set Your Bot Token:**
    This bot requires a Telegram Bot Token to function. You can get one by creating a new bot with [@BotFather](https://t.me/BotFather) on Telegram.

    Once you have your token, set it as an environment variable named `TELEGRAM_TOKEN`.

    On Linux or macOS:
    ```bash
    export TELEGRAM_TOKEN="YOUR_TOKEN_HERE"
    ```

    On Windows (Command Prompt):
    ```bash
    set TELEGRAM_TOKEN="YOUR_TOKEN_HERE"
    ```
    *Replace `"YOUR_TOKEN_HERE"` with your actual token.*

3.  **Run the Bot:**
    With the dependencies installed and the token set, you can run the bot:
    ```bash
    python src/bot.py
    ```
    The bot will start polling for messages. You can stop it by pressing `Ctrl+C`.
