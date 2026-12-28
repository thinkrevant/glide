# Glide · Glide to your goal

An AI-first goal co-pilot for India's first-salary savers (PMx UDGAM ’27, Round 1 prototype).
It prices the real item on your goal date, keeps goal money safe before taking risk, and shows up at each life moment with one action to approve.

- `index.html`: the whole app (no build step). Open it in a browser, or host it on GitHub Pages.
- `worker/worker.js`: an optional Cloudflare Worker that keeps your Gemini or Grok API key secret for the "Ask Glide" chat.

Every number comes from fixed, published rules in `index.html`. The AI only writes explanations, using numbers the rules give it.

## 1. Put the site on GitHub Pages
1. Create a **public** repo named `glide` at github.com/new.
2. Upload `index.html`, `README.md` and the `worker` folder. **Never upload your API key.**
3. Go to Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
4. The site goes live at `https://<your-username>.github.io/glide/`.

## 2. (Optional) Turn on real AI without exposing the key
1. Sign up free at dash.cloudflare.com → Workers & Pages → Create → **Create Worker** → name it `glide-ai` → Deploy.
2. Click **Edit code**, replace everything with the contents of `worker/worker.js`, and click **Deploy**.
3. Go to the Worker → Settings → **Variables and Secrets** and add:
   - `API_KEY`: type **Secret**, value = your Gemini or Grok key
   - `PROVIDER`: `gemini` or `grok`
   - `ALLOWED_ORIGIN`: `https://<your-username>.github.io` (no path, no trailing slash)
   - `MODEL` (optional): e.g. `gemini-2.5-flash` or `grok-3-mini`
4. Copy the Worker URL (like `https://glide-ai.<you>.workers.dev`).
5. In `index.html`, set `const AI_URL = 'https://glide-ai.<you>.workers.dev';`, then re-upload it to GitHub.

The key stays in Cloudflare. The page only knows the Worker URL. The Worker accepts requests only from your site, allows 10 questions a minute per visitor, and caps message length.
If the Worker is down or not set up, "Ask Glide" falls back to built-in rule-based answers, so the demo never breaks.

*Hypothetical figures for illustration only. Not investment advice. Not affiliated with any company.*
