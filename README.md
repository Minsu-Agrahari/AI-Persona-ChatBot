# AI Persona ChatBot 🍵

<p align="center">
  <img src="./img/banner.svg" alt="AI ChatBot banner" width="100%">
</p>

A terminal-based AI chat application that responds using a Hitesh Choudhary-inspired persona. It uses the OpenAI API for conversation and maintains chat history for the duration of a session.

> This is an unofficial AI imitation for educational and entertainment purposes. It does not represent the real Hitesh Choudhary.

## Features

- Interactive chat loop in the terminal
- Hinglish and casual conversational responses
- Persona loaded from `AI-Persona/HiteshSir_persona.md`
- In-memory conversation history
- JSON-structured responses from OpenAI
- Simple `exit` command to end the chat

## Tech Stack

- Node.js
- ES modules
- OpenAI Node.js SDK
- `dotenv`

## Setup Instructions

### Prerequisites

- Node.js 18 or later
- npm
- An active OpenAI API account and API key

### 1. Get the project

Clone the repository, or download and extract it as a ZIP file:

```bash
git clone <repository-url>
cd AI_ChatBot
```

Alternatively, open the existing project folder directly in VS Code.

### 2. Verify Node.js and npm

```bash
node --version
npm --version
```

Both commands should print a version number. If they do not, install Node.js from the official Node.js website and reopen the terminal.

### 3. Install dependencies

From the project root, run:

```bash
npm install
```

### 4. Configure the OpenAI API key

1. Create an API key in your OpenAI account.
2. Create a file named `.env` in the project root.
3. Add your key to the file:

   ```env
   OPENAI_API_KEY=your_openai_api_key
   ```

Do not add the `.env` file to source control or share its contents. The project `.gitignore` already excludes `.env` files.

### 5. Run the setup check

Confirm that the required files are present:

```text
AI_ChatBot.js
AI-Persona/
└── HiteshSir_persona.md
package.json
.env
```

## Usage

Start the chatbot:

```bash
npm start
```

You can also run the entry file directly:

```bash
node AI_ChatBot.js
```

Type a message at the `You:` prompt. Enter `exit` to end the conversation.

```text
You: Namaste sir
Hitesh_sir: Hanji, aa gye 😁
```

## Project Structure

```text
AI_ChatBot/
├── AI_ChatBot.js       # Terminal chat loop and OpenAI integration
├── AI-Persona/
│   └── HiteshSir_persona.md # Persona instructions and example responses
├── package.json         # Project metadata and dependencies
├── package-lock.json    # Locked dependency versions
└── .gitignore
```

## How It Works

1. Loads `OPENAI_API_KEY` with `dotenv`.
2. Reads the persona content from `AI-Persona/HiteshSir_persona.md`.
3. Sends the persona and conversation messages to `gpt-4o`.
4. Requests a JSON response containing a `reply` field.
5. Displays the reply in the terminal and keeps prior messages in memory.

## Customization

Edit `AI-Persona/HiteshSir_persona.md` to change the bot's identity, tone, speaking style, or example responses. You can also change the OpenAI model in `AI_ChatBot.js` if needed.

## Privacy and API Costs

Messages are sent to OpenAI for processing and may be subject to your OpenAI account's usage limits and pricing. Conversation history is kept only in memory and is cleared when the process ends.

## License

ISC
