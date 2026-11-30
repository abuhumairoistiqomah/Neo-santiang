# NEO SANTIANG
Mathematics Learning & Assessment Platform  
By House of Harmony Team

## Modules
- `muldiv-sprint/index.html` — timed multiplication and division, Normal and Super Random modes.
- `math-rpg/index.html` — Grade 1–6 Math RPG Skill Tree, 13 learning paths, local progress and JSON import/export.

## Local preview
Open `index.html` in Chrome/Edge, or run `python -m http.server 8000` from this folder and open `http://localhost:8000/`.

## Deploy to Vercel
1. Extract the ZIP. Create a GitHub repository, e.g. `neo-santiang`.
2. Upload the **contents** of this project folder (not the ZIP itself), so that `index.html` and `vercel.json` are at the repository root. Commit/push to `main`.
3. In Vercel, import the repository. Use Framework Preset **Other**, Root Directory `./`, no build or install command, Output Directory `.`. The included `vercel.json` specifies these settings.
4. Deploy. Open the deployed root URL and test both modules, including audio in Sprint.

No package install, backend, environment variables, or external assets are needed.

## Current scope
The two modules remain independent. Sprint results are session-only. Skill Tree progress uses browser localStorage and can be exported/imported as JSON. On a new domain or device, previously saved progress does not transfer automatically; use the export/import feature. The Skill Tree retains its original draft content and manual mastery rules. Integration of Sprint results with the skill nodes is planned, not implemented. No centralized student account or database yet.
