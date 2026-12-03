# AI ChatBot

A terminal-based AI chat application that responds using a Hitesh Choudhary-inspired persona. It uses the OpenAI API for conversation and maintains chat history for the duration of a session.

> This is an unofficial AI imitation for educational and entertainment purposes. It does not represent the real Hitesh Choudhary.

## Features

- Interactive chat loop in the terminal
- Hinglish and casual conversational responses
- Persona loaded from `HiteshSir_persona.md`
- In-memory conversation history
- JSON-structured responses from OpenAI
- Simple `exit` command to end the chat

## Tech Stack

- Node.js
- ES modules
- OpenAI Node.js SDK
- `dotenv`

## Prerequisites

- Node.js 18 or later
- npm
- An OpenAI API key

## Installation

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Create a `.env` file in the project root:

   ```env
   OPENAI_API_KEY=your_openai_api_key
   ```

## Usage

Start the chatbot:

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
├── HiteshSir_persona.md # Persona instructions and example responses
├── package.json         # Project metadata and dependencies
├── package-lock.json    # Locked dependency versions
└── .gitignore
```

## How It Works

1. Loads `OPENAI_API_KEY` with `dotenv`.
2. Reads the persona content from `HiteshSir_persona.md`.
3. Sends the persona and conversation messages to `gpt-4o`.
4. Requests a JSON response containing a `reply` field.
5. Displays the reply in the terminal and keeps prior messages in memory.

## Customization

Edit `HiteshSir_persona.md` to change the bot's identity, tone, speaking style, or example responses. You can also change the OpenAI model in `AI_ChatBot.js` if needed.

## Privacy and API Costs

Messages are sent to OpenAI for processing and may be subject to your OpenAI account's usage limits and pricing. Conversation history is kept only in memory and is cleared when the process ends.

## License

ISC
