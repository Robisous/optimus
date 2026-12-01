# Optimus

**Find, audit and install agent skills safely.**
**Trouver, auditer et installer des skills d'agents IA en toute sécurité.**

An agent skill that turns "find me a skill for X" into a security audit: it reads every file before recommending, flags sensitive actions and red flags, and never installs anything without your explicit approval.

## Why / Pourquoi

Skill marketplaces grow fast, and not everything in them is safe. In February 2026, [Snyk scanned 3,984 skills](https://research.snyk.io/blog/agent-skills-threat-landscape/) from ClawHub and skills.sh: 76 contained confirmed malicious payloads and 13.4% had at least one critical security issue.

Install counts are not proof of safety. While building this skill, I found a skill with 1.6M announced installs and only 47 GitHub stars, and the same "ai-image-generation" skill published by seven different unknown accounts.

Les marketplaces de skills grandissent vite et tout n'y est pas sûr. Ce skill applique une règle simple : **on lit tout avant d'installer, et rien ne s'installe sans ton accord.**

## What it does / Ce qu'il fait

1. **Clarifies the need**: no skills "just in case".
2. **Searches** skills.sh and GitHub, never links sent by DM.
3. **Checks trust signals**: publisher, stars, installs and whether they are coherent, last update, the three skills.sh audits (Gen Agent Trust Hub, Socket, Snyk), license.
4. **Reads every file** against a security checklist: network calls, downloads, system commands, file deletion, credentials, telemetry, hidden instructions, auto-approval.
5. **Checks compatibility** with your environment (chat app, terminal, IDE).
6. **Reports** in one table with a reliability score, a usefulness score and a verdict ✅ ⚠️ ❌.
7. **Installs only with your approval**, pinned to a version, never with `-y`.
8. **Logs** what was installed and why.

**Quick grill**: before building, if your request leaves important choices open, it asks one round of up to 5 questions, each with a recommended answer ("yes" accepts all). Say "grill me" for the full interview, adapted from Matt Pocock's `grilling` skill (MIT).

An optional **fast track** lets the agent present the install card directly for official, well-audited, text-only skills that answer your current request. The audit still runs.

## Install / Installation

Copy `skills/optimus/SKILL.md` into your agent's skills folder, or upload it as a skill in your Claude account.

```
skills/
└── optimus/
    └── SKILL.md
```

It is text only: no scripts, no network calls, nothing to execute.

## Credits / Remerciements

- Inspired by [find-skills](https://github.com/vercel-labs/skills) by Vercel (MIT), rewritten with a security-first approach.
- Grilling method adapted from [grilling](https://github.com/mattpocock/skills) by Matt Pocock (MIT).
- Figures from [Snyk's ToxicSkills research](https://research.snyk.io/blog/agent-skills-threat-landscape/).

## License

MIT © 2026 Robin Mionnet
