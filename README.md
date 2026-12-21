# SignCounter — Full Camera Build (GitHub Pages)

Standalone static build of the full SignCounter app (62,450 bytes, inline
CSS/JS, no build step). Includes camera record/upload, "Record with phone
camera" fallback, voice (browser text-to-speech), staff quick replies,
transcript copy/download TXT/clear, English/Roman Urdu, clearly labelled
DEMO/simulated captions. No API keys, no external API calls, no storage APIs.
Only external URLs: Google Fonts and a sign-speak.com/hackathon link.
Live IRIS 5 translation needs a backend/key proxy; not run from this page.

## Deploy (only after Umer approval)
Option A: new public repo e.g. `signcounter` → upload `index.html`,
`.nojekyll`, `README.md` to root → commit `main` → Settings → Pages →
Deploy from a branch → `main` / `(root)` → Save →
`https://<username>.github.io/signcounter/`
Option B: subfolder `full/` in the judges-demo repo →
`https://<username>.github.io/<repo>/full/`
HTTPS (automatic on Pages) is required for camera/voice on Android Chrome.
Never add a Sign-Speak API key to this repo. Muse versions/links untouched.
