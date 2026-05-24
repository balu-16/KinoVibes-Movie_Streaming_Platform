# 🎬 KinoVibes

Welcome to **KinoVibes** — your ultimate movie streaming and downloading platform! 🍿✨

## 🚀 About

**KinoVibes** is a dynamic platform that allows users to **stream** and **download** movies effortlessly.  
Built with a focus on **speed**, **quality**, and **user experience**, KinoVibes brings the world of entertainment right to your fingertips! 🎥🌎

## 🛠️ Tech Stack

| Layer         | Technology                                      |
|---------------|------------------------------------------------|
| **Backend**   | Node.js + Express.js                           |
| **Frontend**  | Vanilla HTML5 / CSS3 / JavaScript              |
| **Auth**      | PHP sessions + MySQL (via `mysqli`)            |
| **Database**  | JSON file (`movies_db.json`) for movie catalog |
| **Styling**   | Bootstrap 5 + Font Awesome                     |
| **Video**     | Google Drive embedded streaming                |

> **Note:** This project does **not** use React, MongoDB, or JWT. The README that previously claimed so was inaccurate.

## 📂 Project Structure

```
KinoVibes-Movie_Streaming_Platform/
├── server.js                  # Express server (static file serving)
├── package.json               # Node.js dependencies
├── index.php                  # Main page (PHP session-gated)
├── authentication.html        # Login/Register form (client-side)
├── login.php                  # Server-side login handler
├── register.php               # Server-side registration handler
├── logout.php                 # Session destroy handler
├── verification.html          # Email verification page
├── video_page.html            # Movie streaming page
├── LICENSE.txt                # License
├── note.txt                   # Project notes
├── img/                       # Movie posters & logo
│   ├── logo.png
│   ├── devara.jpg
│   ├── johnwick1.jpg
│   └── ...                    # (30+ movie poster images)
└── static/
    ├── css/
    │   ├── styles.css         # Main styles
    │   └── auth.css           # Auth page styles
    └── js/
        ├── main.js            # Movie gallery rendering & search
        ├── user-auth.js       # Client-side auth helpers
        ├── db.js              # DB wrapper (delegates to PHP backend)
        ├── main.js.bak        # Backup of main.js
        └── movies_db.json     # Movie catalog (JSON database)
```

## 🎞️ Movie Database Structure

Each movie entry in `static/js/movies_db.json` follows this format:

```json
{
  "moviename": {
    "title": "Movie Title",
    "category": "action",
    "genres": ["Action", "Thriller"],
    "year": "2024",
    "rating": "⭐ 8.5/10",
    "duration": "2h 45min",
    "videoUrl": "https://drive.google.com/file/d/.../preview"
  }
}
```

**Fields:**
- `title` — Display name of the movie
- `category` — Category slug for filtering (e.g. `action`, `drama`, `thriller`)
- `genres` — Array of genre tags
- `year` — Release year
- `rating` — Star rating with score
- `duration` — Movie length
- `videoUrl` — Google Drive embed URL for streaming

## ✨ Features

- 🎞️ Stream movies in high-quality (via Google Drive embeds)
- ⬇️ Download your favorite movies instantly
- 🔎 Search movies by title
- 🏷️ Filter by category (Action, Drama, Thriller, etc.)
- 📱 Responsive design for all devices (Bootstrap 5)
- ⚡ Smooth and fast performance
- 🔒 PHP session-based authentication
- 👤 User registration with profile fields (name, username, email, phone)

## 🛠️ Prerequisites

Before you begin, ensure you have:

- ✅ **Node.js** (v14+) and **npm** installed
- ✅ **PHP** (v7.4+) with **mysqli** extension (for auth)
- ✅ **MySQL** server running (for user accounts)
- ✅ **Git** installed for version control

## 📦 Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/balu-16/KinoVibes-Movie_Streaming_Platform.git
   cd KinoVibes-Movie_Streaming_Platform
   ```

2. **Install Node.js dependencies:**
   ```bash
   npm install
   ```

3. **Configure MySQL database:**
   - Create a MySQL database and import the user tables
   - Update `config/database.php` with your DB credentials

4. **Start the server:**
   ```bash
   node server.js
   ```

5. **Open your browser:**
   Navigate to `http://localhost:3000`

> 💡 For development with auto-reload: `npm run dev` (requires nodemon)

## 🔮 Future Improvements

- 🎞️ Add user profiles and watchlists
- 🗂️ Categorize movies by genre, language, and release year
- 💬 Implement a comments and reviews system
- 📺 Introduce a "Continue Watching" feature
- 🛡️ Enhance security with multi-factor authentication
- 🌐 Add multi-language support
- 📈 Integrate analytics to track user engagement
- 🧠 Recommend movies using AI-based suggestions

## 🤝 Contributing

Contributions are welcome! 🙌 Feel free to open issues, submit pull requests, or suggest new features.  
Let's build a better entertainment platform together! 🚀

---

## 📄 License

This project is licensed as **proprietary and confidential**.  
**You may not reuse, modify, or redistribute any part of this code.**
