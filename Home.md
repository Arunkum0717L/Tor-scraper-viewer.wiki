# 🧅 Tor Scraper Viewer Wiki

Welcome to the **Tor Scraper Viewer** Wiki — your complete guide to installing, using, and extending the tool that lets you scrape .onion websites via the Tor network and view the output through a web interface.

---

## 📁 Project Structure

```
tor-scraper-viewer/
├── index.php              # Web UI input form + viewer
├── api/scrape.php         # PHP bridge to Python scraper
├── scraper/scrape.py      # Scrapes .onion URLs using Tor proxy
├── shell/start_tor.sh     # Starts Tor service if not running
├── shell/new_identity.sh  # Sends NEWNYM signal (change identity)
├── data/results.json      # Stores the last scraping result
├── logs/                  # (optional) future log directory
├── requirements.txt       # Python dependencies
└── README.md
```

---

## ⚙️ Requirements

* PHP 7+
* Python 3.x
* `requests[socks]` Python package
* Tor installed and running

---

## 🚀 Installation & Setup

### 1. Install Dependencies

```bash
sudo apt install tor php
pip install -r requirements.txt
```

### 2. Start Tor

```bash
bash shell/start_tor.sh
```

> Optional: to rotate Tor identity, configure `/etc/tor/torrc` with:

```
ControlPort 9051
HashedControlPassword YOUR_HASH
```

Then use `shell/new_identity.sh`

### 3. Start Local PHP Server

```bash
php -S localhost:8000
```

Then visit: [http://localhost:8000/](http://localhost:8000)

---

## 📝 Usage

1. Open the web UI
2. Enter a `.onion` URL
3. Click **Scrape**
4. Wait a few seconds — content will show under “Scraped Content”

---

## 📦 Output

* Scraped data is stored in:

  * `data/results.json`
* The data includes:

```json
{
  "url": "<input URL>",
  "status": 200,
  "content": "<scraped HTML/text>"
}
```

---

## 🧠 How It Works

* PHP receives the form data (URL) → calls Python script with shell\_exec
* Python uses `requests` via `socks5h://127.0.0.1:9050` proxy (Tor)
* Scraped output saved to `data/results.json`
* PHP reads that file and displays it in browser

---

## 🔐 Security Notes

* ⚠️ No input sanitization — don't expose this on public servers without protection
* Tor connection must be active on port 9050
* You can limit scraping output length (default: 5000 chars)

---

## 🛠️ Troubleshooting

* **Tor not starting:** Run `sudo service tor status`
* **Script stuck:** Ensure `tor` is active and `.onion` site is online
* **Permission errors:** Make sure web server and PHP can read/write to `/data`

---

## 🧩 Extend This Tool

* Add a database to store multiple scrapes
* Enhance UI using Bootstrap or Vue
* Use background jobs or queues for long-running scrapes
* Add screenshot support via headless browser (e.g., Selenium + Tor proxy)

---

## 📜 License

This project is licensed under the MIT License.

---

## 🙋 FAQ

**Q: Can this scrape any onion site?**
A: Yes, as long as it loads via Tor and doesn’t block `curl/requests`.

**Q: Will this work on Windows?**
A: Yes, with Python 3, PHP, and Tor installed properly.

**Q: Does it support JavaScript-heavy pages?**
A: No — use headless browsers like Puppeteer with Tor for that.

---

Feel free to contribute or fork!