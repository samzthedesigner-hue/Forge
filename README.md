 Forge

Turn a sentence into a working app. No setup, no code.

![Forge](icon-512.png)

Try it live: [your-vercel-url.vercel.app]

 What is Forge?

Forge is your AI dev in a browser tab. Describe an app and watch it get built file by file. Edit it, run it, download it. 

Type `React todo app with dark mode` → Get a full project with `package.json`, `vite.config.js`, components, and styling. Runs instantly.

 How to use it

1. Describe your app  
   Example: `Next.js blog with markdown posts and Tailwind`

2. Watch it build  
   Forge shows a live plan and streams each file. Expand any step to see the code. Ask questions mid-build: `Why Next.js? Can you use app router?`

3. Run it  
   Hit ▶ Run to preview right in the browser. No installs.

4. Keep it  
   ↓ Zip to download everything. ↑ GitHub to push to a repo. **Install App to add Forge to your phone like a native app.

 What can it build?

- Web apps: React, Next.js, Vue, Svelte, Vanilla JS
- Backends: Flask, FastAPI, Express
- Scripts: Python data tools, CLIs
- Games: Canvas games, Three.js
- Static sites: Landing pages, portfolios

If you can describe it, Forge will try to build it.

 Tips for better results

1. Be specific: `React todo app with drag-and-drop, dark mode, and localStorage` beats `todo app`
2. Mention stack: Say `Next.js` or `Vue` if you have a preference
3. Ask mid-build: Click Ask Forge if you want auth added or a lib swapped
4. **Edit after**: Forge writes code, but you own it. Tweak anything in the editor

Free vs Your Own Key

- Free: 25 apps per month. No sign up.
- Unlimited: Add your own Groq API key in Settings. Free keys at console.groq.com/keys

Examples

Try these prompts:



## Required deployment variables

Configure `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`, and `GROQ_API_KEY`. Configure `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, and `SELAR_WEBHOOK_SECRET` for the payment webhooks. The `/api/upgrade` endpoint is disabled unless `FORGE_UPGRADE_SECRET` is configured and supplied by an authorized server; plan upgrades should otherwise come only from verified payment webhooks.
