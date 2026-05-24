# 🎬 KinoVibes — Movie Streaming Platform

Welcome to **KinoVibes** — a lightweight movie streaming and browsing platform! 🍿✨

Stream and browse your favorite movies with a clean, responsive interface powered by a simple Node.js backend and vanilla frontend.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Node.js + Express.js (static file server) |
| **Frontend** | Vanilla HTML5 / CSS3 / JavaScript (no frameworks) |
| **Authentication** | PHP (`register.php`, `login.php`, `logout.php`) + `localStorage` for client-side sessions |
| **Movie Database** | JSON file (`static/js/movies_db.json`) |
| **Video Playback** | Embedded Google Drive video previews |
| **Dev Tooling** | `nodemon` for auto-reload during development |

> **Note:** This project does **not** use React, MongoDB, JWT, or AWS. The original README contained incorrect tech stack claims — this version reflects the actual codebase.

---

## ✨ Features

- 🎞️ Stream movies via embedded video player
- 🔎 Browse and search movies by title, genre, or category
- 📱 Responsive design for desktop and mobile
- 🔒 User registration and login (PHP-based auth)
- 💾 Client-side session persistence with `localStorage`
- 🎬 Dedicated video playback page
- 🖼️ Movie poster gallery with cover images

---

## 📂 Project Structure

```
KinoVibes-Movie_Streaming_Platform/
├── server.js                 # Express server — serves static files on port 3000
├── package.json              # Node.js dependencies (express, cors, body-parser)
├── index.php                 # Main entry point (PHP)
├── login.php                 # User login handler
├── register.php              # User registration handler
├── logout.php                # Session logout handler
├── authentication.html       # Auth UI page
├── verification.html         # Email/account verification page
├── video_page.html           # Movie video playback page
├── note.txt                  # Developer notes
├── LICENSE.txt               # Project license
│
├── static/
│   ├── css/
│   │   ├── styles.css        # Main stylesheet
│   │   └── auth.css          # Authentication page styles
│   └── js/
│       ├── main.js           # Main frontend logic (movie rendering, search)
│       ├── db.js             # Database helper functions
│       ├── user-auth.js      # Client-side auth logic (localStorage)
│       └── movies_db.json    # Movie database (JSON)
│
└── img/                      # Movie poster images & logo
    ├── logo.png
    ├── devara.jpg
    ├── johnwick1.jpg
    └── ... (30+ movie posters)
```

---

## 🎬 Movie Database Structure

Movies are stored in `static/js/movies_db.json` as a JSON object. Each entry looks like:

```json
{
  "devara": {
    "title": "Devara",
    "category": "action",
    "genres": ["Action", "Drama"],
    "year": "2024",
    "rating": "⭐ 8.5/10",
    "duration": "2h 45min",
    "videoUrl": "https://drive.google.com/file/d/.../preview"
  }
}
```

| Field | Description |
|-------|-------------|
| `title` | Display name of the movie |
| `category` | Primary category (e.g. `action`, `drama`) |
| `genres` | Array of genre tags |
| `year` | Release year |
| `rating` | Star rating with score |
| `duration` | Movie length |
| `videoUrl` | Google Drive embed URL for streaming |

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v14+) and **npm**
- **PHP** (for authentication pages — optional if you only need browsing)
- **Git**

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/balu-16/KinoVibes-Movie_Streaming_Platform.git
   cd KinoVibes-Movie_Streaming_Platform
   ```

2. **Install Node.js dependencies:**
   ```bash
   npm install
   ```

3. **Start the server:**
   ```bash
   npm start
   ```
   Or with auto-reload during development:
   ```bash
   npm run dev
   ```

4. **Open your browser:**
   ```
   http://localhost:3000
   ```

### PHP Authentication (Optional)

If you want user registration/login, serve the project with a PHP-capable server:

```bash
php -S localhost:8000
```

---

## 🔮 Future Improvements

- 🗂️ Categorize movies by genre, language, and release year
- 💬 Comments and reviews system
- 📺 "Continue Watching" feature
- 🔎 Advanced search with filters
- 🧠 AI-based movie recommendations
- 🌐 Multi-language support
- 📱 Progressive Web App (PWA) support

---

## 🤝 Contributing

Contributions are welcome! 🙌 Feel free to open issues, submit pull requests, or suggest new features.

Let's build a better entertainment platform together! 🚀

---

## 📄 License

This project is licensed as **proprietary and confidential**.
**You may not reuse, modify, or redistribute any part of this code.**
