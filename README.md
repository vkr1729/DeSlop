# DeSlop — Kill the AI Voice

Anti-AI-slop writing rules that make AI output read like a thinking professional
wrote it. Based on the finding that structure, not vocabulary, is what makes
AI text detectable (UMD/Google DeepMind, 2026).

## What's in the box

```
DESLOP_SKILL.md                      (core rules — everyone uses this)
  + profiles/MODEL_RISK_AUDITOR.md   (audit domain — combine with core)
  + profiles/[YOUR_PROFILE].md       (your domain — build your own)
```

**Core skill** covers three levels of anti-slop rules (structure, vocabulary,
typography), a professional emails profile, a self-audit checklist, and
before/after examples.

**Domain profiles** add role-specific rules. Combine a profile with the core
skill for a complete writing system tailored to your domain.

## How to use

### Paste into any AI conversation

1. Copy the contents of `DESLOP_SKILL.md`
2. Paste into your system prompt or at the start of the conversation
3. If using a domain profile, paste the core skill first, then the profile

### Claude Code

Place the skill file in your project:

```bash
cp DESLOP_SKILL.md .claude/commands/deslop.md
```

### Antigravity

Place in your skills directory:

```bash
mkdir -p .gemini/config/skills/deslop/
cp DESLOP_SKILL.md .gemini/config/skills/deslop/SKILL.md
```

## Building your own profile

Create a new file in `profiles/` following the pattern in
`MODEL_RISK_AUDITOR.md`. Your profile should:

1. Reference the core skill in its header
2. Add only domain-specific rules (tone, terminology, conventions)
3. Include a before/after example showing the profile in action
