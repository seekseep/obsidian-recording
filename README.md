# obsidian-recording

Records a captioned, narrated walkthrough video of TaskChute for Obsidian
running in a real Obsidian, and the Claude Code skill that drives it.

This is a tool of the machine that records. It is not part of the plugin, so it
lives here and not in the plugin's repository. The plugin's repository ignores
`tests/e2e/recording/`, and this repository is cloned there.

## Set up a machine that records

```bash
cd <taskchute-for-obsidian>
git clone https://github.com/seekseep/obsidian-recording tests/e2e/recording
npm ci
```

Make the skill visible to Claude Code on that machine:

```bash
# macOS / Linux / WSL
mkdir -p ~/.claude/skills
ln -s "$PWD/tests/e2e/recording/skills/obsidian-video-recorder" ~/.claude/skills/obsidian-video-recorder
```

```bat
:: Windows (cmd)
mklink /J "%USERPROFILE%\.claude\skills\obsidian-video-recorder" "%CD%\tests\e2e\recording\skills\obsidian-video-recorder"
```

Then install ffmpeg (and edge-tts for narration); see the skill for the table
per OS.

## Record

```bash
npx playwright test -c tests/e2e/recording -g "my-feature"
```

Scenarios go in `scenarios/*.spec.ts` and are not committed. Videos land in the
plugin's `e2e-results/recordings/<title>/`.

## What it needs from the plugin's repository

The recorder imports from the plugin's E2E suite through relative paths, so it
only works from `tests/e2e/recording/`:

- `../obsidian/` – starting Obsidian on a throwaway vault (`launch`, `locate`, `paths`)
- `../helpers/aiTask` – `PLUGIN_ID` and the AI task helpers
- `../helpers/vault` – `createNotes`, `reindexVault`
- `../helpers/aiTerminal` – `printed`

If one of those moves in the plugin, fix the import here.

## Keep it up to date

```bash
git -C tests/e2e/recording pull
```
