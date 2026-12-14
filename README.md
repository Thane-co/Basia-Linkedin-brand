# Basia's LinkedIn brand

Private. The LinkedIn Content OS plugin plus everything that makes it write like me.

| Folder | What it is |
|---|---|
| `content-os/` | The plugin source, linked as a submodule (public repo `Thane-co/Linkedin-Content-OS-Plugin`). Not copied. |
| `linkedin-brand/` | My brand folder, the files the plugin reads: voice, story bank, writing samples, profile, infographic brand and photo. |
| `archive/` | The July 2026 ICP and positioning. Retired, not used. |

## Status (2026-12-14)
- **Ready:** voice, story bank, writing samples, infographic brand.
- **To redo:** ICP and positioning. I joined Google, so the old ones no longer fit. Say "redo my ICP".
- **No offer on purpose.** Promo and Roast offer posts stay locked until `profile.md > What I sell` has one.

## New machine
```bash
git clone --recurse-submodules https://github.com/Thane-co/Basia-Linkedin-brand.git
```
1. Install the plugin. Either build it (`cd content-os && ./build.sh`) or install the
   `.plugin` file from the Content OS repo.
2. Open this repo's folder in Cowork or Claude Code. The plugin finds `linkedin-brand/` here.
3. Say "what's missing?" to see what's unlocked.

Building needs one thing that is not in git: `content-os/.leak-patterns` (the private leak
list). Copy it over from the old machine.

`voice-fingerprint` lives in `content-os/skills/`. To use it outside the plugin, link it:
`ln -s "$PWD/content-os/skills/voice-fingerprint" ~/.claude/skills/voice-fingerprint`

## Updating the plugin
Edit in `content-os/`, commit and push there, then commit the new pointer here:
`git add content-os && git commit -m "Bump content-os"`.
