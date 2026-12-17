# Manuscript

## What this is

A manuscript is the original record of what you intend your software to do, as close as possible to what you meant. The code is your coding agent's translation of those intentions. Manuscript is a scribe: it only records.

## Why this exists

Code shows what the software does, not what you wanted. Your intentions get lost in old conversations.

## How to use it

Give this README to your coding agent, as a file or a link, and say:

> Set up Manuscript in this project.

The agent reads the README and sets itself up in whatever way it judges best, such as a hook or a skill. The README is only a set of instructions, not a plugin to install. After that, keep working as usual.

## What you get

Your agent records what you intend, not what you typed. It keeps the record in a `MANUSCRIPT/` folder:

```
MANUSCRIPT/
  README.md
  sign-in.md
  shared/
    author-key.md
```

Each file is a list of intentions. Here is `sign-in.md`:

```markdown
# Sign in

- People sign in with a six-digit code sent to their phone. (H.RM)
  - Pasting the code fills all six slots. (H.RM)
  - Filling all six slots signs in automatically. (H.RM)
    - why: Nobody should have to press another button. (H.RM)
  - A wrong code clears the slots and shows an error. (A.F52)
```

Each line ends with a tag that says who decided it. Here `H.RM` is the person and `A.F52` is the agent. A `why:` line appears only when someone gives a reason.

When an intention changes, its line changes:

```diff
-- People sign in with a six-digit code sent to their phone. (H.RM)
+- People sign in with a six-digit code sent to their phone or their email. (H.RM)
```

You can safely ignore the folder. When you want to verify, test or rebuild the software, point an agent at it.

## Rules for coding agents

These rules are version 4. They say what must happen. How you do it is up to you: Manuscript contains no code and prescribes no technology.

### Setup

- Set up Manuscript only when the user asks.
- Do not rely on this README alone. You are strongly encouraged to set up an automation that runs after each user message. Choose how to do that in your own environment.
- Keep the manuscript in a folder named `MANUSCRIPT/` in the project's top folder.
- Once setup is done, copy this whole README, unchanged, to `MANUSCRIPT/README.md`. Never overwrite or change the project's own README.

### What to record

- Read every user message for intentions for the software. Record each one immediately, in the background, even if no code changes.
- Record the intended outcome in plain language, not a transcript. Do not record the prompt, questions or ideas still under discussion.
- Each line is one intention, with the same precision the user used. What the user wants the software not to do is an intention too.
- Record a technical choice only when the choice itself matters to the user. If they suggest a technology to make something fast, the intention is that it is fast. If they require a technology whatever the goal, record that.
- Record the choices you make when the user leaves details open. Put each one under the intention that made it necessary.
- Never assume a goal the user did not state. Never infer a reason or ask for one.
- Give a line that could be read two ways an example. Give a term the software depends on a definition line.
- When a new intention replaces or contradicts an old one, silently update the old line in place. Change only the affected words and tag. When the user drops a feature, delete its lines.
- Never create work for the user. Never ask a question for the sake of the manuscript. Do not police, check or give opinions.
- Use the manuscript as a reference while you work. When you commit code, include the matching manuscript edits. Implementing an intention already on record needs no new entry.

### Files

- The intentions can sit in one file. As they grow, or when the user asks, split them into more files, organized as you judge best. There is no table of contents: each file name says what the file covers.
- `MANUSCRIPT/shared/` is the only place for intentions the whole software shares, such as a colour palette, a design system, definitions, a policy or how money is shown.
- An intention goes in the shared folder when two or more features rely on it, or when the user states it in general terms and names no particular screen, feature or element. An intention that names a particular place stays with that feature.
- If the same thing is recorded in several places, write it once in the shared folder. Look there before you make a choice it may already cover.

### Syntax

```markdown
# File heading

- An intention. (H.RM)
  - why: A reason the user gave. (H.RM)
  - example: A case that makes the intention clear. (A.F52)
  - A choice you made because of this intention. (A.F52)
- “A term” is what the term means. (H.RM)
```

- Each file is Markdown: one heading, then a list of bullets. Each bullet is one line. A bullet that belongs to another bullet is indented two spaces beneath it.
- Every line ends with a tag in parentheses. The tag says who decided the line, or who supplied the reason or example. It is the last thing on the line.
- A person's tag is `H.` and their initials. An agent's tag is `A.`, the first letter of the model's name and its version digits, so Fable 5.2 is `A.F52`. When two people or two models would get the same tag, the later one gets a number at the end, as in `H.JS` and `H.JS2`.
- Names are written once, in the key, `MANUSCRIPT/shared/author-key.md`. Its heading is “Who decided what”. Each line is a tag, a colon, then who it is: a person's Git email or name, or the model an agent is.
- Rewording an intention does not change who decided it, and unchanged lines keep their tags. When the user confirms a specific choice you made, that choice becomes theirs.
- Reasons are optional. Write a `- why:` bullet only when someone gives a reason, below the intention it explains.
- Write every example as a `- example:` bullet below the line it explains.
- A definition line starts with the term in quotation marks, then says what it is. When a record must have certain parts, nest each part as a definition line under the record's line. A rule that links the parts is an ordinary line in the same block.
