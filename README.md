# root-skill-md-experiment

Minimal GitHub repository for verifying that Codex skill installers can detect
and install a skill repository whose manifest lives at the repository root as
`skill.md`.

## Files

- `skill.md`: root-level skill manifest
- `references/hello.md`: supporting file that should be copied during install

## Expected behavior

When this repository is inspected by a compatible installer:

- one skill candidate should be detected
- the candidate path should be `.`
- the manifest path should be `skill.md`
- install should copy both `skill.md` and `references/hello.md`
