MECH ARENA AI — FREE GROQ EDITION (WINDOWS SETUP)

This version uses Groq's free API tier instead of OpenAI's paid API.
Free tiers have rate limits and can change. It is not unlimited.

1. Install Node.js LTS: https://nodejs.org/
2. Create a Groq account and API key: https://console.groq.com/keys
3. Extract this ZIP into a folder.
4. Copy .env.example and rename the copy to .env
5. Open .env in Notepad and paste your Groq key after GROQ_API_KEY=
6. Open Command Prompt in this folder.
7. Run these commands:

   npm install
   npm start

8. Open this address in your browser:

   http://localhost:3000

Keep the Command Prompt window open while using the chatbot.
Press Ctrl+C to stop it.

IMPORTANT:
- Do NOT share your API key or upload the .env file.
- Do not put the API key in public website JavaScript. This project keeps it on the local server.
- Groq's free plan may enforce request/token limits. If you hit a limit, wait and retry.
- This starter uses Groq's GPT-OSS 20B model and its built-in browser search tool.
- The Mech Arena-only instruction is a prompt-based guardrail, not an unbreakable filter.
  No model can guarantee perfect off-topic rejection or perfectly correct game facts.
- Check current provider terms, supported models, and free limits before relying on them.
