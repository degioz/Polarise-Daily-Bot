# Polarise Daily Bot + Faucet 🤖

Automated daily bot and faucet for [Polarise](https://app.polarise.org/?code=OaB0Em), built by **DEGIO**.

Runs every 24 hours — performs daily tasks and faucet claim automatically.

---

> 💰 **This is a Paid Bot — Price: $1**
> 
> To purchase, contact: [@degiozz](https://t.me/degiozz) on Telegram

---

## Features

- ✅ Daily check-in automation
- ✅ Daily faucet claim automation
- ✅ Daily swap automation
- ✅ Daily on-chain automation
- ✅ Create discussion automation
- ✅ Create post automation
- ✅ Send tip automation
- ✅ Post comment automation
- ✅ Subscribe social automation
- ✅ Multi-wallet support
- ✅ Optional proxy support
- ✅ Loops every 24 hours automatically

---

## Requirements

- Python 3.8+
- pip packages (see `requirements.txt`)

---

## Installation

**1. Download & Extract zip**

Download the zip file and extract it. You will get these files:

```
bot.py
accounts.txt
proxy.txt         (optional)
requirements.txt
```

**2. Connect to VPS via Termius**

Open Termius and SSH into your VPS.

**3. Install Python & Screen**

```bash
sudo apt update
sudo apt install python3 python3-pip screen -y
```

**4. Create a Screen session**

```bash
screen -S polarise
```

**5. Create a folder & enter it**

```bash
mkdir polarise-bot
cd polarise-bot
```

**6. Upload files via SFTP**

Open Termius SFTP, navigate to `/root/polarise-bot/` and upload all extracted files.

**7. Check files are uploaded**

```bash
ls -la
```

**8. Create virtual environment**

```bash
python3 -m venv venv
source venv/bin/activate
```

**9. Install dependencies**

```bash
pip install -r requirements.txt
```

---

## Configuration

### 1. `grok_api_keys.txt` — Groq API Key (required)

1. Go to [https://console.groq.com/keys](https://console.groq.com/keys)
2. Create a new API key
3. Paste into `grok_api_keys.txt`:

```
YOUR_GROQ_API_KEY
```

### 2. `accounts.txt` — Private Keys (required)

One Ethereum private key per line:

```
0xYOUR_PRIVATE_KEY_1
0xYOUR_PRIVATE_KEY_2
```

> ⚠️ **Never share your private keys or commit `accounts.txt` to GitHub.** It is already in `.gitignore`.

### 3. `proxy.txt` — Proxies (optional)

One proxy per line:

```
http://user:pass@host:port
socks5://user:pass@host:port
ip:port
```

Leave the file empty or omit it entirely to run without proxies.

---

## Usage

```bash
python3 bot.py  or  python bot.py
```

Bot will show a menu — choose an option:

```
1.  Daily Check-in
2.  Daily Swap
3.  Daily On-Chain
4.  Create Discussion
5.  Create Post
6.  Send Tip
7.  Post Comment
8.  Subscribe Social
9.  Other Tasks
10. Run All Features  ← recommended
```

The bot will:
1. Run immediately on start
2. Repeat every 24 hours automatically

---

## Running in Background

**Linux/macOS (screen):**
```bash
screen -S polarise
python3 bot.py
# Detach: Ctrl+A then D
# Reattach: screen -r polarise
```

**Linux (nohup):**
```bash
nohup python3 bot.py > bot.log 2>&1 &
```

---

## File Structure

```
polarise-daily-bot/
├── bot.py                # Main bot script
├── accounts.txt          # Private keys (not committed)
├── grok_api_keys.txt     # Groq API key (not committed)
├── proxy.txt             # Proxies (not committed, optional)
├── accounts.example.txt  # Sample keys format
├── proxy.example.txt     # Sample proxy format
├── requirements.txt
└── README.md
```

---

## Disclaimer

This bot is for educational purposes only. Use at your own risk. The author is not responsible for any loss of funds or account bans. Always keep your private keys safe.

---

## License

MIT License
