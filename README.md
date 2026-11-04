# 🛠️ BruteVector - GUI-Based Multi-Protocol Brute Forcer

🚀 **BruteVector** is a beginner-friendly GUI tool for **authorized credential testing** on SSH, FTP and SMB, with a built-in targeted wordlist generator. It helps penetration testers and red teamers audit login surfaces quickly and visually during scoped engagements and lab work.

---

## ✨ Features

- 🔐 **Supports 3 protocols**:
  - SSH (via `paramiko`)
  - FTP (via `ftplib`)
  - SMB (via `pysmb`)

- 🧠 **Smart Wordlist Generator**:
  - Combines first/last names, birthday, special characters, extra words
  - Allows control over **min/max password length**
  - Generates all realistic combinations and permutations

- 🖥️ **User-Friendly GUI**:
  - Built with Tkinter (dark hacker-themed)
  - Select protocol, port, mode (username / password / both)
  - Browse or generate custom wordlists
  - Copy or save brute-force output

- 🧪 **Brute Modes**:
  - Username brute with known password
  - Password brute with known username
  - Full login brute (username + password list)

- 📋 **Live Output & Verbose Logging**
  - Track progress and results in real time
  - Optional verbose toggle

---

## 🛠️ Installation

```bash
git clone https://github.com/Omar-tamerr/BruteVector.git
cd BruteVector
pip install -r requirements.txt
python3 main.py
```

---

## 📁 Project Structure

```
BruteVector/
├── main.py                    # GUI Application
├── requirements.txt           # Dependencies
├── README.md                  # You're reading this
├── LICENSE                    # MIT License
├── modules/
│   ├── ssh_brute.py           # SSH brute logic
│   ├── ftp_brute.py           # FTP brute logic
│   └── smb_brute.py           # SMB brute logic
└── wordlist_generator/
    └── generator.py           # Wordlist generation logic
```

---

## 🎯 Example Usage

### ✅ Brute-force SSH login:
- Target: `10.10.10.100`
- Port: `22`
- Mode: `password`
- Known Username: `admin`
- Password Wordlist: `rockyou.txt`

### ✅ Brute-force FTP login:
- Target: `192.168.1.5`
- Port: `21`
- Mode: `both`
- Username Wordlist: `users.txt`
- Password Wordlist: `generated_wordlist.txt`

---

## 🧠 Wordlist Generator

1. Click **🛠️ Generate Wordlist**
2. Input (any optional):
   - 📛 First Names: `omar,ahmed`
   - 👨 Last Names: `tamer,khaled`
   - ✨ Special Chars: `!,@,#`
   - 🎂 Birthday: `05-01-2001`
   - 📝 Extra Words: `admin,root,egypt`
   - 🔢 Min Length: `4`
   - 🔢 Max Length: `12`
   - 💾 Filename: `custom.txt`
3. Click **🚀 Generate Wordlist**  
✔️ Wordlist saved in project directory.

---

## ✅ Requirements

- Python 3.8+
- Tkinter (pre-installed on most systems; on Debian/Kali: `sudo apt install python3-tk`)
- `paramiko` — SSH
- `pysmb` — SMB
- `pyperclip` — Copy to clipboard
- `requests` — HTTP helpers

Install them all with:

```bash
pip install -r requirements.txt
```

---

## 📸 Screenshots

### 🔧 Main Interface
![BruteVector Main GUI](tool.png)

### 🔨 Wordlist Generator
![Wordlist Generator](wordlist.png)

---

## ⚖️ Authorized Use Only

Use this tool only on systems you own or have **written permission** to test, such as a
signed penetration-testing scope or your own lab. Unauthorized access to computer systems
is illegal. The author accepts no liability for misuse.

---

## 📜 License

MIT License © 2025 Omar Tamer — see [LICENSE](LICENSE).

---

## 🙌 Contributing

Pull requests are welcome!  
Found a bug or want a new feature? Open an issue or PR!

---

## 🌍 Author

**Omar Tamer**  
🔗 GitHub: [github.com/Omar-tamerr](https://github.com/Omar-tamerr)

---

🔗 Website: [omar-tamerr.github.io](https://omar-tamerr.github.io/) · LinkedIn: [Omar Tamer](https://www.linkedin.com/in/omar-tamer-ot/)

---

Happy hacking responsibly! 💻🔐

