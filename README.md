# AI Chatbot (Next.js + OpenAI)

A ChatGPT-style chatbot with streaming responses, markdown + code highlighting,
conversation history, dark mode, and a regenerate button.

## Features
- Streaming responses (token-by-token, like ChatGPT)
- Markdown rendering with syntax-highlighted code blocks
- Copy button on responses
- Regenerate response
- Multiple conversations with a sidebar, saved in the browser (localStorage)
- Dark / light mode toggle
- Mobile responsive

## 1. Requirements
- Node.js 18+ installed (https://nodejs.org)
- An OpenAI API key: https://platform.openai.com/api-keys
- A free GitHub account (for deployment)
- A free Vercel account: https://vercel.com

## 2. Run it locally

```bash
# 1. Unzip / open this project folder, then install dependencies
npm install

# 2. Create your environment file
cp .env.local.example .env.local

# 3. Open .env.local and paste in your real OpenAI API key
#    OPENAI_API_KEY=sk-...

# 4. Start the dev server
npm run dev
```

Open http://localhost:3000 in your browser — the chatbot is now running.

## 3. Deploy to Vercel (recommended, free tier available)

**Option A — via GitHub (recommended):**
1. Create a new repository on GitHub and push this project to it:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```
2. Go to https://vercel.com/new and import that GitHub repository.
3. In the Vercel project settings, add an Environment Variable:
   - `OPENAI_API_KEY` = your real API key
   - (optional) `OPENAI_MODEL` = the model name you want to use
4. Click **Deploy**. Vercel will build and give you a live `.vercel.app` URL.

**Option B — via Vercel CLI (no GitHub needed):**
```bash
npm install -g vercel
vercel login
vercel
# follow the prompts, then set your env var:
vercel env add OPENAI_API_KEY
vercel --prod
```

## 4. Other hosting options
This is a standard Next.js app, so it also deploys on:
- **Netlify** (use the Next.js runtime plugin)
- **Railway**
- **Render**

Just make sure to set the `OPENAI_API_KEY` environment variable on whichever
platform you choose — never commit it to your code or GitHub repo.

## 5. Changing the model
Edit the `OPENAI_MODEL` environment variable, or edit the default in
`app/api/chat/route.ts`. Use whatever current model name is available on
your OpenAI account/plan.

## 6. Project structure
```
ai-chatbot/
├── app/
│   ├── page.tsx           # Main UI: sidebar + chat window
│   ├── layout.tsx         # Root HTML layout
│   └── api/chat/route.ts  # Server route that streams model responses
├── components/
│   ├── ChatBox.tsx        # Input box, streaming logic, regenerate
│   └── Message.tsx        # Renders a single message (markdown + code)
├── styles/globals.css
├── package.json
├── tailwind.config.js
├── next.config.js
├── .env.local.example
└── README.md
```

## 7. Notes / things you may want to add later
- User accounts / login (e.g. with Auth.js / Clerk)
- A database for chat history instead of localStorage (e.g. Postgres, Supabase)
- File upload / PDF chat (send extracted text into the messages array)
- Image generation (call OpenAI's image endpoint from a new API route)
- Voice input (Web Speech API in the browser)
- Live web search (add a search API call inside `app/api/chat/route.ts`
  and feed results into the system prompt before calling the model)

None of these are included yet to keep the base project simple to deploy —
ask if you'd like any of them added.
