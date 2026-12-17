# YT-Channel-Saver

**A pre-upload checklist that helps AI-assisted YouTube creators keep their channels original, honest and policy-safe.**

A free, plain-language checklist (plus Claude setup) for creators who use AI tools to make YouTube videos
and want them to be original, honest and policy-safe.

It is **not** a way to get around YouTube's review. It does the opposite: it helps you make videos that
deserve to pass, and label AI use honestly.

## What's inside
| File | Purpose |
|---|---|
| `pre-upload-checklist.md` | The checklist: originality, sources, AI disclosure, audio, policy, metadata, monthly hygiene |
| `CLAUDE.md` | Rule that makes Claude Code run the checklist before calling any video work "done" |
| `.claude/skills/preupload/SKILL.md` | A `/preupload` skill that scores a script or plan PASS/FAIL against the checklist |

## Use it
- **Claude Code:** copy `CLAUDE.md`, `pre-upload-checklist.md` and the `.claude` folder into your content project. Claude reads `CLAUDE.md` at session start. Run `/preupload` on a script.
- **Claude.ai:** create a Project and paste the checklist into the Project instructions.
- **Anywhere else:** print it and tick the boxes before every upload.

## Disclaimer
Not affiliated with or endorsed by YouTube or Google. Not legal advice. Platform policies change, so
re-read YouTube's current policies on inauthentic content, altered or synthetic content, and copyright.
No checklist guarantees monetization.

## Contribute
Issues and pull requests welcome: better checks, other platforms, translations. Keep it honest: no
evasion or detection-dodging tips. See [CONTRIBUTING.md](CONTRIBUTING.md).

License: MIT
