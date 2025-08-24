# Smart Email Digest

A Python script that connects to your Gmail account, identifies the important emails from the last 24 hours, and sends you a concise, newspaper-style summary. Stop drowning in your inbox and start your day informed.

## Project Status

This project is currently a Work in Progress (WIP). The immediate goal is to build a functional MVP (Minimum Viable Product) that can authenticate, fetch, categorize, and send a basic digest. Advanced features like AI-powered summarization will be integrated in a later phase.

## The Idea

The average professional receives over 120 emails a day. Many of these are newsletters, notifications, or conversations where you're just CC'd. Finding the signal in the noise is a daily chore.

This script aims to automate that process by acting as a personal email assistant. It runs once a day, reads your latest emails, and curates a simple, scannable brief with three key sections:

- **Action Needed**: Emails that seem to require a response or action from you.
- **Meetings**: Calendar invites and scheduling discussions.
- **FYI**: Important updates, reports, and announcements you need to be aware of.

## Core Features (Planned)

- **Secure Gmail Connection**: Uses the official Gmail API with OAuth 2.0 for secure access.
- **Intelligent Filtering**: Implements customizable rules (e.g., specific senders, keywords) to identify what's important to you.
- **Automatic Categorization**: Sorts important emails into predefined categories.
- **(Planned) AI Summarization**: Will use an NLP model to generate concise summaries, so you get the gist without reading the whole thread.
- **Customizable Template**: The final digest email is generated from an HTML template that you can easily modify.
- **State Management**: A local SQLite database tracks processed emails to ensure you never see the same message in a digest twice.

## Tech Stack

- **Language**: Python 3.9+
- **Primary API**: Google Gmail API
- **Google API Client**: google-api-python-client, google-auth-oauthlib
- **Configuration**: python-dotenv for managing environment variables.
- **Templating**: Jinja2 for generating the HTML digest.
- **Database**: SQLite for local state management.

## Getting Started

Follow these steps to set up and run the project locally.

### Prerequisites

- Python 3.9 or higher
- pip package manager

### Clone & Install

```bash
# Clone the repository
git clone https://github.com/atharvvvg/highlight.git
cd highlight

# Install the required packages
pip install -r requirements.txt
```

### Configure Google API Credentials

1. Go to the Google Cloud Console.
2. Create a new project.
3. Enable the Gmail API for your project.
4. Go to "Credentials" -> "Create Credentials" -> "OAuth client ID".
5. Select "Desktop app" as the application type.
6. Download the JSON file.
7. IMPORTANT: Rename the downloaded file to `credentials.json` and place it inside the `credentials/` directory.

### Set Up Environment Variables

Create a copy of the example environment file:

```bash
cp .env.example .env
```

Open the `.env` file and fill in the required values. At a minimum, you'll need to specify your list of important senders.

```plaintext
# .env
# Comma-separated list of email addresses you always want to see
IMPORTANT_SENDERS=boss@example.com,client@example.com,your-other-email@domain.com

# Your email address where the digest will be sent
RECIPIENT_EMAIL=your-email@gmail.com
```

## Usage

To run the script, execute the `main.py` file from the root directory:

```bash
python src/main.py
```

The first time you run it, a browser window will open, asking you to grant the application permission to access your Gmail account. After you approve it, a `token.json` file will be saved in the `credentials/` directory, and the script won't need to ask you again.

The script will then fetch emails from the last 24 hours, process them, and send the digest to the `RECIPIENT_EMAIL` you defined.
