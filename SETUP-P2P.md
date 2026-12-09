# Agent testers for procure-to-pay (Android)

This repo is a fresh copy of pierridotite/mobile-agent-testers, set up for the
procure-to-pay Expo app (`apps/mobile`, package `sa.p2p.procuretopay`).
Defaults in `.github/workflows/agent-testers.yml`:

- Source: `FoothillSolutions/procure-to-pay`, default branch
- Build: pnpm install from the monorepo root → `expo prebuild` → Gradle release APK (x86_64)
- Android personas: `noura` (requester), `khalid` (approver), `sara` (procurement),
  `omar` (vendor), `huda` (finance). `faisal` (requester, tablet) is extra. iOS: none.
- Brief: `briefs/p2p.md` (Arabic RTL checks, production safety rules)
- Backend: the production API baked into the app (no `EXPO_PUBLIC_API_URL` override)

## One-time setup (in your own terminal)

```bash
cd ~/StudioProjects/produce-to-pay-agent-testers
git add -A && git commit -m "Agent testers for procure-to-pay (Android)"
gh repo create produce-to-pay-agent-testers --public --source . --push
./setup.sh      # results key pair, ARTIFACT_PASSPHRASE, Claude token or API key
```

Then two more secrets:

1. `SOURCE_REPO_TOKEN`: a fine-grained token with **read-only Contents** on
   `FoothillSolutions/procure-to-pay` only (the org may have to approve it).
   `gh secret set SOURCE_REPO_TOKEN`
2. `TEST_ACCOUNTS`: one line per role, dedicated test accounts only:
   ```
   requester: test-requester@company.sa / password
   approver: test-approver@company.sa / password
   procurement: test-procurement@company.sa / password
   vendor: test-vendor@company.sa / password
   finance: test-finance@company.sa / password
   ```
   `gh secret set TEST_ACCOUNTS < accounts.txt` (then delete accounts.txt)

## Run

```bash
gh workflow run agent-testers.yml                       # the 5 role personas
gh workflow run agent-testers.yml -f android_personas=noura   # one phone, cheapest first try
gh run watch
bash scripts/collect.sh <run id>                        # decrypts into runs/<id>/SUMMARY.md
python3 scripts/dashboard.py runs/<id>                  # map of every screen
```

After a run, clean up the records the agents created: every title starts with
`AGENT-TEST`, and each report lists them.
