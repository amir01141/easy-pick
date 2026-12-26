# Easy Pick: daily Premier League site

1. Get free keys at football-data.org and the-odds-api.com. For AI summaries, get a key at platform.claude.com (paid; optional).
2. Create a GitHub account and a new **public** repository.
3. Upload `build.py` and `README.md`. Then choose Add file > Create new file, name it `.github/workflows/daily.yml` and paste in that file's contents.
4. In Settings > Secrets and variables > Actions, add `FOOTBALL_KEY`, `ODDS_KEY` and (optional) `ANTHROPIC_API_KEY`. Never put keys in the code.
5. In Settings > Pages, set Source to **GitHub Actions**.
6. In Actions, open "Update site" and click Run workflow. The site address then appears in Settings > Pages.

It runs daily at 05:00 UTC. If a run fails, open it in Actions and read the error.
News comes from BBC and Guardian feeds only. Check each service's terms before sharing the site widely.

## Email
Turn on 2-Step Verification in your Google account, create an app password, then add the secrets `EMAIL_ADDRESS` (your Gmail) and `EMAIL_PASSWORD` (the app password).
