# Global skills

## skills.sh

Install each with `npx skills add <source> -g -y --skill <name>`.

| Skill | Source | Use |
| --- | --- | --- |
| agent-browser | vercel-labs/agent-browser | Drives a real browser to check, record and debug UI changes. |
| better-layout | jakubkrehel/skills | Fixes grouping, alignment and responsive structure in a UI. |
| better-writing | jakubkrehel/skills | Writes and reviews UI copy: labels, errors, empty states. |
| domain-modeling | mattpocock/skills | Keeps the project glossary and ADRs current as terms change. |
| extract-taste | ibelick/skills | Turns a visual reference into palette, type and key elements to build from. |
| grill-me | mattpocock/skills | Short alias that starts a `grilling` session. |
| grill-with-docs | mattpocock/skills | Grills a plan and writes the glossary and ADRs during the session. |
| grilling | mattpocock/skills | Stress-tests a plan or design one question at a time before I build it. |
| handoff | mattpocock/skills | Compacts a long chat into a document for a fresh session. |
| modern-web-guidance | GoogleChrome/modern-web-guidance | Gives current HTML, CSS and browser API practices. |
| reframe | cursor/plugins | Gives me the expert terms for what I build, then rewrites my description with them. |
| retro | mattpocock/skills | Reviews a coding session to find what to change in my setup. |
| show-me | humanlayer/skills | Explains a topic with diagrams and small HTML artifacts. |
| teach | mattpocock/skills | Teaches me a concept in lessons inside the current workspace. |
| writing-for-agents | mattpocock/skills | Guides how I write skills and `AGENTS.md` files. |

## This repo

Use the script, not `npx skills add`. The script links the skills, so edits here are live.

```bash
git clone https://github.com/satejbidvai/skills.git ~/Work/Personal/skills
~/Work/Personal/skills/scripts/link-skills.sh
```

### Required by this repo

The skills in this repo use these skills. Install them with `npx skills add <source> -g -y --skill <name>`.

| Skill | Source | Used by |
| --- | --- | --- |
| impeccable | pbakaus/impeccable | `finishing-touch` reads `reference/clarify.md` for its Copy Agent. |

## Other sources

| Skill | Install |
| --- | --- |
| rex | `rex skill setup` |
| find-animation-opportunities, motion-brief, prototype, review-animations (Emil Kowalski) | [animations.dev/learn/skills](https://animations.dev/learn/skills) |
