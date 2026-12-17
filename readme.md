# AI Model Playground

An Express and LangChain playground with a Gemini tool-calling chat server and standalone LangChain test scripts for Gemini and OpenAI.

## Features

- Gemini 3.5 Flash chat server with a LangChain tool-calling agent
- Restaurant menu tool (`breakfast`, `lunch`, `dinner`)
- JSON chat API (`POST /api/chat`) and static web interface
- Standalone LangChain test scripts for Gemini and OpenAI

## Requirements

- Node.js
- Google Gemini API key (`GOOGLE_API_KEY`)
- OpenAI API key (`OPENAI_API_KEY`, for the OpenAI test script)

## Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root and add:

   ```env
   GOOGLE_API_KEY=your_google_api_key
   OPENAI_API_KEY=your_openai_api_key
   ```

3. Run the project:

   - Start the chat server (`http://localhost:5000`):

     ```bash
     npm run dev
     ```

   - Run the OpenAI test script:

     ```bash
     npm start
     ```

   - Run the Gemini chain test script:

     ```bash
     npm run start:gemini
     ```

## Chat API

Send a JSON POST request to `/api/chat`:

```bash
curl -X POST http://localhost:5000/api/chat \
  -H "Content-Type: application/json" \
  -d "{\"input\":\"What is on the lunch menu?\"}"
```

Example response:

```json
{
  "output": "Today's lunch menu: Dal, Rice, Roti, Vegetable curry"
}
```

## Project Structure

- `server.js` - Express server, Gemini 3.5 Flash agent, and menu tool
- `public/index.html` - Browser chat interface
- `LangChainTesting/chainGemini.ts` - Gemini 2.5 Flash `LLMChain` script
- `LangChainTesting/chainOpenAi.js` - OpenAI `gpt-4o-mini` script
- `.env` - API key configuration