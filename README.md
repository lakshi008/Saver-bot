<div align="center">

# Social Saver Bot

**Turn your Instagram saves into a searchable personal knowledge base, powered by WhatsApp and AI.**

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?style=flat-square&logo=flask&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-WhatsApp-F22F46?style=flat-square&logo=twilio&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-AI-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=flat-square&logo=sqlite&logoColor=white)

[Overview](#overview) •
[Features](#features) •
[Architecture](#architecture) •
[Getting Started](#getting-started) •
[Usage](#usage) •
[Roadmap](#roadmap)

</div>

---

## Overview

We save Reels all the time: workouts, recipes, design inspiration, travel ideas. Then they disappear into an endless, unsorted saved folder and we rarely see them again.

**Social Saver Bot** fixes this. Send any Instagram Reel or post link to a WhatsApp bot, and it automatically sorts the content into a category and stores it. Everything you've saved is available on a clean, searchable dashboard.

No new app to install. No manual tagging. Just send a link.

---

## Features

| Feature | Description |
|---------|-------------|
| **WhatsApp Integration** | Save content by sending a link to a WhatsApp number, with no extra app required |
| **Automatic Categorization** | Every link is classified into categories such as Fitness, Food, Design and Travel |
| **Hybrid Classification** | Fast keyword matching first, with the Gemini API as a fallback for unclear content |
| **Persistent Storage** | All saves are stored in a lightweight SQLite database |
| **Dashboard** | A clean web interface to browse your saved content |
| **Category Filtering** | Find what you need quickly by filtering by category |
| **Direct Access** | Open any saved Reel on Instagram with one click |
| **Content Management** | Delete saves you no longer need |

---

## Architecture

```mermaid
flowchart LR
    U([User]) -->|Sends link| W[WhatsApp]
    W --> T[Twilio API]
    T -->|Webhook| F[Flask Server]

    subgraph Classification [Classification Engine]
        F --> K{Keyword Match?}
        K -->|Yes| C[Assign Category]
        K -->|No| G[Gemini AI]
        G --> C
    end

    C --> DB[(SQLite Database)]
    DB --> D[Web Dashboard]
    D -->|Browse, Filter, Delete| U2([User])
    F -->|Confirmation| T

    classDef user fill:#1e293b,stroke:#0f172a,color:#ffffff
    classDef service fill:#eff6ff,stroke:#3b82f6,color:#1e3a8a
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef ai fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#14532d

    class U,U2 user
    class W,T,F,C,D service
    class K decision
    class G ai
    class DB storage
```

### Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant WhatsApp
    participant Twilio
    participant Flask as Flask Server
    participant AI as Gemini API
    participant DB as SQLite

    User->>WhatsApp: Send Instagram link
    WhatsApp->>Twilio: Forward message
    Twilio->>Flask: POST /webhook
    Flask->>Flask: Extract URL and run keyword match
    alt No keyword match
        Flask->>AI: Request classification
        AI-->>Flask: Return category
    end
    Flask->>DB: Store link and category
    Flask-->>Twilio: Confirmation reply
    Twilio-->>User: "Saved under Fitness"
```

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python, Flask |
| Messaging | Twilio WhatsApp Sandbox |
| AI Classification | Google Gemini API |
| Database | SQLite |
| Frontend | HTML, CSS |

---

## Getting Started

### Prerequisites

- Python 3.9 or later
- A [Twilio](https://www.twilio.com/) account with the WhatsApp Sandbox enabled
- A [Google Gemini API](https://ai.google.dev/) key
- [ngrok](https://ngrok.com/) or a similar tool to expose your local server

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/social-saver-bot.git
   cd social-saver-bot
   ```

2. **Create a virtual environment**

   ```bash
   python -m venv venv
   source venv/bin/activate        # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**

   Create a `.env` file in the project root:

   ```env
   TWILIO_ACCOUNT_SID=your_account_sid
   TWILIO_AUTH_TOKEN=your_auth_token
   GEMINI_API_KEY=your_gemini_api_key
   ```

5. **Run the server**

   ```bash
   python app.py
   ```

6. **Expose your local server**

   ```bash
   ngrok http 5000
   ```

7. **Connect Twilio**

   In the Twilio Console, open **Messaging > Try it out > Send a WhatsApp message > Sandbox settings** and set the incoming message webhook to:

   ```
   https://<your-ngrok-url>/webhook
   ```

---

## Usage

1. Join the Twilio WhatsApp Sandbox by sending the join code to the sandbox number.
2. Send any Instagram Reel or post link to the bot.
3. The bot replies with the category the content was saved under.
4. Open the dashboard at `http://localhost:5000` to browse, filter, open or delete your saves.

---

## Project Structure

```
social-saver-bot/
├── app.py               # Flask server and Twilio webhook
├── classifier.py        # Keyword and Gemini classification logic
├── database.py          # SQLite setup and queries
├── templates/           # Dashboard HTML templates
├── static/              # CSS styles
├── requirements.txt
└── README.md
```

---

## Roadmap

- [ ] Support for YouTube Shorts, TikTok and X (Twitter) links
- [ ] Automatic thumbnail and caption extraction
- [ ] Full-text search across saved content
- [ ] User authentication and multi-user support
- [ ] Custom user-defined categories
- [ ] Weekly digest of saved content via WhatsApp

---

## Contributing

Contributions, issues and feature requests are welcome. Feel free to open an issue or submit a pull request.

---

<div align="center">

Built to make saved content useful again.

</div>
