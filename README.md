# Optimus

**A family of seven agent skills: find and audit tools safely, get expert help on law, security, design and growth, and find resources and sourced facts you can rely on.**
**Une famille de sept skills : trouver et auditer des outils en sécurité, avoir un expert en droit, sécurité, design et croissance, et trouver des ressources et des faits sourcés fiables.**

| Skill | Answers the question | Never for |
| --- | --- | --- |
| [`optimus`](skills/optimus/SKILL.md) | Which tools should I use, and is the request clear? Finds and audits skills and plugins, grills open choices, routes work to the family | Doing the specialists' job |
| [`optimus-law`](skills/optimus-law/SKILL.md) | Am I allowed, what does the law require? French and EU law, checked on official sources | Configuring a tool, writing sales copy |
| [`optimus-secure`](skills/optimus-secure/SKILL.md) | How do I protect it? Personal security, websites and apps, customer data. Defensive only | Saying what the law requires |
| [`optimus-design`](skills/optimus-design/SKILL.md) | What does it look like, how is it used? Websites, apps, software, games, art direction | Writing the copy that sells |
| [`optimus-growth`](skills/optimus-growth/SKILL.md) | How do I get seen and sell? SEO, AI search, content, pricing, copywriting, ghost writing, product descriptions | Validating that a claim is legal |
| [`optimus-scout`](skills/optimus-scout/SKILL.md) | Where do I find it, and can I sell what I build with it? Free code, design, 3D, fonts, sounds, open data, each with a resale verdict | Judging a license alone (optimus-law decides) |
| [`optimus-scholar`](skills/optimus-scholar/SKILL.md) | What do we really know, and where does it come from? Cited, dated research from academic and official sources | Citing a source it has not read |

Order when several apply: **law, then secure, then design, then growth.** scout and scholar feed the others with resources and sourced facts. See [FAMILY.md](FAMILY.md) for the shared rules and the border cases.

All seven are text only: no scripts, no network calls at install, nothing to execute.

## Why / Pourquoi

Skill marketplaces grow fast, and not everything in them is safe. In February 2026, [Snyk scanned 3,984 skills](https://research.snyk.io/blog/agent-skills-threat-landscape/) from ClawHub and skills.sh: 76 contained confirmed malicious payloads and 13.4% had at least one critical security issue.

Install counts are not proof of safety. While building this skill, I found a skill with 1.6M announced installs and only 47 GitHub stars, and the same "ai-image-generation" skill published by seven different unknown accounts.

Les marketplaces de skills grandissent vite et tout n'y est pas sûr. Ce skill applique une règle simple : **on lit tout avant d'installer, et rien ne s'installe sans ton accord.**

## What `optimus` does / Ce que fait `optimus`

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

Copy the folders you want from `skills/` into your agent's skills folder, or upload each `SKILL.md` as a skill in your Claude account (Settings, Capabilities, Skills). Each skill works alone; together, `optimus` routes work to the right specialist.

Copie les dossiers voulus de `skills/` dans le dossier de skills de ton agent, ou importe chaque `SKILL.md` comme skill dans ton compte Claude.

```
skills/
├── optimus/SKILL.md
├── optimus-law/SKILL.md
├── optimus-secure/SKILL.md
├── optimus-design/SKILL.md
├── optimus-growth/SKILL.md
├── optimus-scout/SKILL.md
└── optimus-scholar/SKILL.md
```

> optimus-law and optimus-secure are methods, not professional advice. For high stakes, see a lawyer or a certified security expert.

## Credits / Remerciements

- Inspired by [find-skills](https://github.com/vercel-labs/skills) by Vercel (MIT), rewritten with a security-first approach.
- Grilling method adapted from [grilling](https://github.com/mattpocock/skills) by Matt Pocock (MIT).
- Figures from [Snyk's ToxicSkills research](https://research.snyk.io/blog/agent-skills-threat-landscape/).

## License

MIT © 2026 Robin Mionnet
# Optimus

**A family of five agent skills: find and audit tools safely, then get expert help on law, security, design and growth.**
**Une famille de cinq skills : trouver et auditer des outils en sécurité, puis avoir un expert en droit, sécurité, design et croissance.**

| Skill | Answers the question | Never for |
| --- | --- | --- |
| [`optimus`](skills/optimus/SKILL.md) | Which tools should I use, and is the request clear? Finds and audits skills and plugins, grills open choices, routes work to the family | Doing the specialists' job |
| [`optimus-law`](skills/optimus-law/SKILL.md) | Am I allowed, what does the law require? French and EU law, checked on official sources | Configuring a tool, writing sales copy |
| [`optimus-secure`](skills/optimus-secure/SKILL.md) | How do I protect it? Personal security, websites and apps, customer data. Defensive only | Saying what the law requires |
| [`optimus-design`](skills/optimus-design/SKILL.md) | What does it look like, how is it used? Websites, apps, software, games, art direction | Writing the copy that sells |
| [`optimus-growth`](skills/optimus-growth/SKILL.md) | How do I get seen and sell? SEO, AI search, content, pricing, copywriting, ghost writing, product descriptions | Validating that a claim is legal |

Order when several apply: **law, then secure, then design, then growth.** See [FAMILY.md](FAMILY.md) for the shared rules and the border cases.

All five are text only: no scripts, no network calls at install, nothing to execute.

## Why / Pourquoi

Skill marketplaces grow fast, and not everything in them is safe. In February 2026, [Snyk scanned 3,984 skills](https://research.snyk.io/blog/agent-skills-threat-landscape/) from ClawHub and skills.sh: 76 contained confirmed malicious payloads and 13.4% had at least one critical security issue.

Install counts are not proof of safety. While building this skill, I found a skill with 1.6M announced installs and only 47 GitHub stars, and the same "ai-image-generation" skill published by seven different unknown accounts.

Les marketplaces de skills grandissent vite et tout n'y est pas sûr. Ce skill applique une règle simple : **on lit tout avant d'installer, et rien ne s'installe sans ton accord.**

## What `optimus` does / Ce que fait `optimus`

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

Copy the folders you want from `skills/` into your agent's skills folder, or upload each `SKILL.md` as a skill in your Claude account (Settings, Capabilities, Skills). Each skill works alone; together, `optimus` routes work to the right specialist.

Copie les dossiers voulus de `skills/` dans le dossier de skills de ton agent, ou importe chaque `SKILL.md` comme skill dans ton compte Claude.

```
skills/
├── optimus/SKILL.md
├── optimus-law/SKILL.md
├── optimus-secure/SKILL.md
├── optimus-design/SKILL.md
└── optimus-growth/SKILL.md
```

> optimus-law and optimus-secure are methods, not professional advice. For high stakes, see a lawyer or a certified security expert.

## Credits / Remerciements

- Inspired by [find-skills](https://github.com/vercel-labs/skills) by Vercel (MIT), rewritten with a security-first approach.
- Grilling method adapted from [grilling](https://github.com/mattpocock/skills) by Matt Pocock (MIT).
- Figures from [Snyk's ToxicSkills research](https://research.snyk.io/blog/agent-skills-threat-landscape/).

## License

MIT © 2026 Robin Mionnet
