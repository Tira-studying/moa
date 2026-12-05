# Try MOA with synthetic data

MOA is a self-hosted household spending tracker focused on Korean card statements. This walkthrough uses generated transactions only. You do not need to connect a bank, card, email or CODEF account.

You need Git and Python 3.12 or newer. These commands target macOS and Linux shells.

```sh
git clone https://github.com/Tira-studying/moa.git moa
cd moa
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
CARD_DB=instance/demo.sqlite3 .venv/bin/python manage.py demo
CARD_DB=instance/demo.sqlite3 .venv/bin/python app.py
```

1. Open `http://127.0.0.1:5000` on the same computer.
2. Use the demo password printed by the first command that runs MOA. Do not post it.
3. Open the dashboard and transaction view; the transactions and amounts are fictional.
4. Press Ctrl+C in the server terminal when finished. Keep this demo local; do not expose the development server to the internet.

If you already have a personal MOA installation, create a new checkout and use the separate demo database above. Do not point these commands at your personal database.

Want to help? [Report a demo run](https://github.com/Tira-studying/moa/issues/new?template=demo-feedback.md) or read the [contribution guide](../CONTRIBUTING.md). Report only your platform, the last completed step, and a summary that reveals no private information.
