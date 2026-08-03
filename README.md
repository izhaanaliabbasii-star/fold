# Fold AI — deployment guide

This folder is a complete, ready-to-deploy website. It has two parts:

- `index.html` — the site itself (chat, sidebar, everything)
- `api/chat.js` — a small server function that safely holds your API key and talks to Anthropic on your behalf

Your API key never appears in `index.html` or in anything a visitor's browser can see.

## Deploy on Vercel (free)

1. **Create a Vercel account** at vercel.com (you can sign up with GitHub, Google, or email).

2. **Get this folder onto Vercel.** Easiest path if you don't use GitHub:
   - Install the Vercel CLI: `npm install -g vercel`
   - In this folder, run: `vercel`
   - Follow the prompts (it will ask to link/create a project — accept the defaults)

   Or, if you use GitHub: push this folder to a new GitHub repo, then on vercel.com choose "Add New Project" → "Import" that repo.

3. **Add your API key as an environment variable** (this is the important step):
   - In your Vercel project dashboard, go to **Settings → Environment Variables**
   - Add a new variable:
     - Name: `ANTHROPIC_API_KEY`
     - Value: paste the key you got from console.anthropic.com
   - Save, then redeploy (Vercel will prompt you, or run `vercel --prod` again)

4. **That's it.** Vercel will give you a live URL like `fold-ai.vercel.app`. Open it on your phone, any device, anywhere — the chat will now actually work, because requests go through your backend, which has the real key.

## Connecting your own domain (e.g. www.foldai.com)

In the Vercel dashboard: **Settings → Domains** → add your domain, then update your domain registrar's DNS records the way Vercel shows you (usually one CNAME record). This part is between you and your domain provider — I can walk you through it once you've bought a domain if you don't have one yet.

## If something doesn't work

- "Server error: Server is not configured with an API key yet." → the `ANTHROPIC_API_KEY` environment variable isn't set, or you need to redeploy after adding it.
- Chat still fails after deploying → double check the key was copied correctly (no extra spaces) and that your Anthropic account has available credits.
