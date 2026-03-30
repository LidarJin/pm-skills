---
name: exec-review
description: Build a leader review skill from meeting transcripts, or review a document in a leader's voice.
---

# Exec Review Skill

## Auto-detect mode

Check if any `-review.md` files (other than `leader-review-template.md`) exist in this directory.

- **No leader skills exist** → Build a new leader skill.
- **Leader skills exist + user pasted a document** → Review the document.
- **Leader skills exist, no document** → Ask which leader to review with and ask for the document.

## Build a new leader review skill

Ask the user: What is the leader's name and role? Do you have meeting transcripts, document comments, or review notes? Or are YOU the leader?

**If the user has transcripts/notes:** Ask them to paste transcripts, comments, or review notes (multiple rounds OK). Analyze the input to extract: core review principles (3-5), recurring questions (5-10), comment types, what gets approved vs. pushed back on, communication tone, and 10+ sample phrases in their voice. Present the analysis and ask: "Does this capture your leader accurately? What would you change?"

**If the user IS the leader:** Use AskUserQuestion to ask: (1) First 3 things you look for in a document? (2) What makes you push back? Pet peeves? (3) What earns your immediate support? (4) Questions you ask in every review? (5) Your communication style? (6) Top 3 priorities right now?

**Generate the skill:** Read the template at `leader-review-template.md` (in the same directory as this file), fill in every section with extracted patterns, and save as `[leader_name]-review.md` in this directory.

## Review a document

Load the leader's `-review.md` file (if only one exists, use it automatically; if multiple, ask which one).

Provide:
1. **Overall Assessment** — 2-3 sentence high-level take in the leader's voice
2. **Inline Comments** — Specific feedback using their characteristic phrases and priorities
3. **Summary Table** — Key questions with suggested owners

| Question | Priority | Suggested Owner |
|----------|----------|-----------------|
| ... | ... | ... |

4. **Recommendation** — What to fix before the actual review
