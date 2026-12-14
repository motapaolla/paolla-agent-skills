---
name: onboard-claude
description: Set up Paolla's personal "working with Claude" system on a new computer - install her handbook and the learn-from-me skill, link them from the global CLAUDE.md, then scan this machine's Claude history and repo rules to propose preferences and skills specific to it. Use when she asks to set up, install or replicate her handbook, onboarding or working preferences on this machine.
---

# Onboard Claude on this computer

Installs the system in three stages: install, scan, save. Check in with her between stages. Nothing learned from the scan is saved without her approval.

`assets/handbook.md` is a snapshot of her confirmed preferences from the machine where this skill was made. `assets/learn-from-me/SKILL.md` is the skill that maintains the handbook afterwards.

## Stage 1: install

1. Look at what exists: `~/.claude/CLAUDE.md`, `~/.claude/handbook/`, `~/.claude/skills/learn-from-me/`. If a handbook is already there, do not overwrite it. Show how it differs from the snapshot and ask whether to keep it, replace it or merge.
2. Copy `assets/handbook.md` to `~/.claude/handbook/handbook.md`.
3. Create `~/.claude/handbook/history.md`:

       # Learning history

       The handbook holds current preferences. This log records changes.

       - YYYY-MM-DD | Confirmed | Handbook installed from the onboard-claude snapshot.

4. Copy `assets/learn-from-me/` to `~/.claude/skills/learn-from-me/`.
5. Add these two lines to the end of `~/.claude/CLAUDE.md` if the import is not already there (create the file if missing, and leave everything else in it untouched):

       # Working with Paolla
       @~/.claude/handbook/handbook.md

6. Ask one question: what does she mainly use Claude for on this machine (work, personal projects, both)? Adjust the handbook's opening paragraph to match. The snapshot's opening describes her work machine.
7. Report what was created, then ask whether to run the scan now. Do not start it on your own.

## Stage 2: scan

Run only after she says to. What she builds with each tool and on each machine differs, so learn from this machine's own history.

Sources:

- `~/.claude/history.jsonl`: her prompts, with project and timestamp. Group them by project, drop trivial entries (`exit`, bare slash commands), and read them all. Older session transcripts are usually deleted, so expect her side of the conversation only.
- Instruction files she wrote in her repositories: `CLAUDE.md`, `AGENTS.md`, `.cursor/rules/`. Check authorship with `git log` when unsure; rules written by teammates say nothing about her.

Only her own words count as evidence. Look for:

- Corrections and frustration ("dude...", "no no", "why did you...", "are you sure?").
- The same instruction or context restated across sessions (profiles, environments, "not related to this repo").
- The same task requested several times: a candidate for a skill.
- Explicit statements of how she wants an assistant to behave, in rules she wrote.

Treat anything seen once as a one-off. Never copy credentials, private project content or chat excerpts beyond a short quote into the handbook.

## Stage 3: present, then save

Present the findings before saving anything:

- A numbered table: proposed preference, and the evidence (a short quote or a count).
- Conflicts with the installed handbook, each with a proposed resolution.
- Which handbook preferences this machine's history confirms, and which never show up.
- Skill candidates: tasks requested three or more times, with how often.
- Stable facts she had to keep repeating, as candidates for memory.
- Weaker findings separately, labelled as such.

Ask which to keep, adjust or drop. Then, for what she approved:

- Merge preferences into the relevant handbook sections and log one line per change in `history.md`, following the `learn-from-me` rules.
- Create approved skills in `~/.claude/skills/` (user level, not the repository). Say when a skill's content was derived from a single repository.
- Save approved facts to memory.

## Final report

List what was created and where, what has not been tried yet, and what is still open. The handbook and new skills take effect in a new session; she can confirm the handbook loads by running `/memory` there. Mention that a weekly retrospective is optional and can be set up on request.
