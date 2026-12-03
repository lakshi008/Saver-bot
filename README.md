# Social Saver Bot

**Turn your Instagram saves into a searchable knowledge base, using WhatsApp and AI.**

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?style=flat-square&logo=flask&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-WhatsApp-F22F46?style=flat-square&logo=twilio&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=flat-square&logo=sqlite&logoColor=white)

---

## Overview

We save Reels all the time: workouts, recipes, design inspiration. Then we never find them again.

**Social Saver Bot** fixes this. Send an Instagram Reel or post link to a WhatsApp bot, and it automatically sorts the content into a category and stores it. You can view everything on a clean dashboard.

---

## Features

- **WhatsApp integration:** Save content by sending a link, with no extra app needed
- **Automatic categorization:** Links are sorted into categories automatically
- **Hybrid classification:** Keyword matching first, with Gemini AI as a fallback
- **Persistent storage:** All saves are stored in SQLite
- **Dashboard:** Browse all your saved content in one place
- **Category filtering:** Quickly find content by category
- **Direct access:** Open any saved Reel on Instagram in one click
- **Delete saves:** Remove content you no longer need

---

## How It Works

```mermaid
flowchart LR
    A[WhatsApp Message] --> B[Twilio Webhook]
    B --> C[Flask Server]
    C --> D{Keyword Match?}
    D -->|Yes| E[Assign Category]
    D -->|No| F[Gemini AI]
    F --> E
    E --> G[(SQLite)]
    G --> H[Dashboard]
```

1. The user sends an Instagram Reel or post link on WhatsApp.
2. Twilio forwards the message to the Flask server.
3. The system categorizes the content using keywords, or Gemini AI if no keyword matches.
4. The link and its category are saved to the database.
5. The saved content appears on the dashboard.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python, Flask |
| Messaging | Twilio WhatsApp Sandbox |
| AI | Google Gemini API |
| Database | SQLite |
| Frontend | HTML, CSS |

---

## Getting Started

### Prerequisites

- Python 3.9 or later
- A Twilio account with the WhatsApp Sandbox enabled
- A Google Gemini API key
- ngrok (to expose your local server)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/social-saver-bot.git
   cd social-saver-bot
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file:

   ```env
   TWILIO_ACCOUNT_SID=your_account_sid
   TWILIO_AUTH_TOKEN=your_auth_token
   GEMINI_API_KEY=your_gemini_api_key
   ```

4. Run the server:

   ```bash
   python app.py
   ```

5. Expose it with ngrok:

   ```bash
   ngrok http 5000
   ```

6. In the Twilio WhatsApp Sandbox settings, set the incoming message webhook to:

   ```
   https://<your-ngrok-url>/webhook
   ```

---

## Usage

1. Join the Twilio WhatsApp Sandbox using the join code.
2. Send any Instagram Reel or post link to the bot.
3. Open `http://localhost:5000` to view, filter, open or delete your saves.

---

## Future Improvements

- Support for YouTube Shorts and TikTok links
- Thumbnail and caption previews
- Full-text search
- Multi-user support with login
- Custom categories
