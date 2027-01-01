# 🥷 Black Ninja — PHP Ninja Game

![PHP](https://img.shields.io/badge/PHP-7.4+-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-mysqli-4479A1?style=flat-square&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Canvas-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

> 🍴 Forked from [doston-davlatov/php-ninja-game](https://github.com/doston-davlatov/php-ninja-game).

> 🎮 A small browser stick-hero game with accounts and shareable game rooms. Sign up, create a game link, send it to friends, and everyone who plays through that link lands on the same leaderboard.

The game itself is drawn on an HTML5 `<canvas>` in vanilla JavaScript (`src/js/game.js`). Hold the mouse button (or your finger) to grow the stick, let go to drop it, and walk the ninja to the next platform. Plain PHP pages handle sign-up, login and the JSON endpoints, and MySQL stores users, game links and each player's best result.

![Gameplay](./docs/screenshots/gameplay.webp)

## 📑 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🛠 Tech Stack](#-tech-stack)
- [🚀 Getting Started](#-getting-started)
- [🗂 Project Structure](#-project-structure)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

### 🎮 Game

- 🪵 **Stick-hero gameplay** on a full-window canvas: hold to extend the stick, release to drop it.
- 🎯 **Perfect hits** — landing the stick on the red centre mark of a platform gives 2 points instead of 1 and shows "Perfect!".
- ⏱️ **Score and timer** shown on screen while you play.
- 🔁 **Restart** with the button or the space bar.
- 📱 **Touch support** — works with touch events on phones.
- 🏆 **Leaderboard per game link** — "All Scores" opens a table ranked by score, then by time; your own row is highlighted.
- 💾 **Best result only** — a player's record is updated only when the new score is higher, or equal with a shorter time.

### 👤 Accounts and game rooms

- 📝 **Sign-up and login** with CSRF tokens, `password_hash()` / `password_verify()`, username rules (3–30 lowercase letters, digits or `_`) and an 8-character minimum password.
- 🔗 **Create New Game** generates a unique game link for your account.
- 📋 **My games** lists your links with the creation time and the number of players, plus **Copy**, **Play** and **Delete** buttons.
- ↩️ **Redirect after login** — opening a game link while logged out sends you to login and back to the game.
- 💬 **SweetAlert2 dialogs** for confirmations and errors.

## 📸 Screenshots

Captured from a local run (`php -S` with a throwaway MySQL database and made-up demo users).

| Login | Sign up |
| :---: | :---: |
| ![Login](./docs/screenshots/login.webp) | ![Sign up](./docs/screenshots/signup.webp) |
| **My games** | **Leaderboard** |
| ![My games](./docs/screenshots/my-games.webp) | ![Leaderboard](./docs/screenshots/leaderboard.webp) |

### 📱 Mobile

| My games | Game |
| :---: | :---: |
| <img src="./docs/screenshots/mobile-my-games.webp" alt="Mobile: my games" width="240"> | <img src="./docs/screenshots/mobile-gameplay.webp" alt="Mobile: game" width="240"> |

## 🛠 Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Plain PHP (sessions, `mysqli` prepared statements through a small `Database` class in `config.php`) |
| Database | MySQL / MariaDB (`database.sql`) |
| Game | Vanilla JavaScript + HTML5 Canvas |
| UI | Bootstrap 5 (auth pages), custom CSS, Font Awesome 6, SweetAlert2 (CDN) |

## 🚀 Getting Started

### Requirements

- PHP **7.4+** with the `mysqli` extension
- MySQL or MariaDB
- An internet connection for the CDN styles and scripts

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/php-ninja-game.git
cd php-ninja-game
```

### 2️⃣ Create the database

> ⚠️ `database.sql` starts with `DROP DATABASE IF EXISTS ninja_db;`. Run it only where losing an existing `ninja_db` is fine.

```bash
mysql -u root -p < database.sql
```

It creates the `users`, `games` and `game_records` tables and one default account (see the comment at the end of `database.sql`). Change that password, or delete the row, before you put the game online.

### 3️⃣ Set the connection

Edit the constants at the top of `config.php`:

```php
define("DB_SERVER", "localhost");
define("DB_USERNAME", "root");
define("DB_PASSWORD", "");
define("DB_NAME", "ninja_db");
```

### 4️⃣ Run it

```bash
php -S localhost:8000
```

Open <http://localhost:8000>, sign up, press **Create New Game** and open the link. On Apache or Nginx, copy the folder into your web root.

## 🗂 Project Structure

```
php-ninja-game/
├── index.php             # "My games" page (create, copy, play, delete links)
├── config.php            # DB constants + Database class (select/insert/update/delete)
├── database.sql          # Schema: users, games, game_records
├── favicon.ico
├── login/index.php       # Login page + JSON login handler
├── signup/index.php      # Sign-up page + JSON sign-up handler
├── logout/index.php      # Ends the session
├── game/
│   ├── index.php         # Game page for one game link
│   ├── create.php        # POST: create a game link
│   ├── delete.php        # POST: delete your game link
│   ├── get_games.php     # Your links with player counts
│   ├── get_scores.php    # Leaderboard rows for a game
│   └── score_update.php  # POST: save or improve your result
├── src/
│   ├── css/home.css      # "My games" styles
│   ├── css/game.css      # Game page styles
│   ├── js/home.js        # "My games" logic
│   └── js/game.js        # Canvas game, scoring, leaderboard modal
└── docs/screenshots/     # Images used in this README
```

## 📄 License

This fork has no license file, and neither does the upstream repository. All rights stay with the original authors; ask before reusing the code.

## 📬 Connect with Me

💬 I love meeting new people and talking about tech, business and creative ideas. You can reach me on any of these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
