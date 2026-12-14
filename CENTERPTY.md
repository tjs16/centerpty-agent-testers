# Centerpty agent testers — owner setup (read before the first run)

This repo is a copy of pierridotite/mobile-agent-testers, customised for the
Centerpty **test** build only (baseUrl https://test.centerpty.com — never
dash). It builds `tjs16/v4.3-user-testing` (package `com.centerpty.userapp`)
on GitHub's free public-repo runners and runs Android guest-browsing agents
from `briefs/centerpty.md` on the `cp_*` personas in `personas.json`.

Nothing in this repo contains app secrets. The two things below must be
added by the owner personally, as GitHub secrets. Never paste them in chat.

## 1. Run the template setup once (interactive — prompts for your model key)

From a local clone of this repo:

- macOS/Linux: `./setup.sh`
- Windows PowerShell: `.\setup.ps1`

It creates your results key pair (private half stays on your machine),
sets the `ARTIFACT_PASSPHRASE` secret, asks for your Claude access, and
commits/pushes `results_public.pem`. This step is required: the workflow
refuses to run while `results_public.pem` is still the template's key.

Claude access can be either:

- a Claude Pro/Max subscription token: run `claude setup-token` in another
  terminal and paste the token (stored as `CLAUDE_CODE_OAUTH_TOKEN`), or
- an Anthropic API key (stored as `ANTHROPIC_API_KEY`).

### Does a Google Gemini key work?

No — not directly. This tool drives phones with Claude Code, which expects
a Claude subscription token, an Anthropic API key, or an
Anthropic-compatible endpoint/key. A direct Google AI/Gemini API key does
not plug into that interface, and a Gemini Pro subscription sign-in is not
an API key at all.

Gemini models are reachable only through an Anthropic-compatible router
such as OpenRouter: create an OpenRouter key, store it as the
`LLM_API_KEY` secret, and dispatch with
`-f llm_base_url=https://openrouter.ai/api -f model=<image-capable model name>`.
That is an OpenRouter key, not a Google Gemini key. See
`docs/cheaper-models.md`. Quality varies by model; start with one persona.

Cheapest native option: keep the Claude secret from setup and dispatch
with `-f model=haiku`.

## 2. Add the Firebase config as a base64 secret (Android build only)

The public app repo deliberately excludes `android/app/google-services.json`.
The workflow's Android build step decodes the `GOOGLE_SERVICES_JSON_B64`
secret into the runner-only checkout before `flutter build apk`, so the
file is never committed anywhere. Create the secret from your local merged
app folder (the copy that already contains the file), without printing it:

Windows PowerShell (in your merged app folder):

    [Convert]::ToBase64String([IO.File]::ReadAllBytes("android\app\google-services.json")) | gh secret set GOOGLE_SERVICES_JSON_B64 --repo tjs16/centerpty-agent-testers

macOS/Linux:

    base64 -w0 android/app/google-services.json | gh secret set GOOGLE_SERVICES_JSON_B64 --repo tjs16/centerpty-agent-testers

Do not commit `google-services.json` to this repo or the app repo.
`.gitignore` here already covers it and the signing files.

## 3. First small run (Android only, 4 personas)

    gh workflow run agent-testers.yml -f ref=main -f framework=flutter -f android_personas=cp_es_normal,cp_es_large,cp_en_dark,cp_en_small -f ios_personas=none -f brief=briefs/centerpty.md -f model=haiku

(source_repo, app_dir and app_id already default to the Centerpty test app;
they are listed in docs/configuration.md if you ever need to override them.)

Collect and decrypt the reports after the run finishes:

    bash scripts/collect.sh $(gh run list --workflow agent-testers.yml -L 1 --json databaseId -q '.[0].databaseId')

Open the screenshots before filing anything: agents occasionally misread a
screen. Reports/screenshots are encrypted with your results key before
leaving the runner.
