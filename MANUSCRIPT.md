# Manuscript

Give this file to your coding agent to automatically record your intentions for the software you're building.

As you work, your agent maintains a plain English document called `MANUSCRIPT.md` in the background. It records only what you and your agent intend the software to do, who decided what and any reasons you or your agent give.

The agent records the intention behind your messages rather than the messages themselves. For example, if you suggest using Rust to improve performance, the agent records that the software needs to be fast, unless using Rust is itself your intention.

## How to use it

Give this file to your coding agent and say:

> Set up Manuscript in this project.

Continue working with your agent as usual. Reasons are optional. For example, if you say “Keep invoices for seven years for tax compliance,” the agent records:

- Keep invoices for seven years. (RM)
  - why: Tax compliance. (RM)

The agent silently updates an intention you clearly replace. It asks one focused question only when two intentions cannot coexist and it is unclear how to resolve them.

---

## Rules for coding agents

These are the instructions for setting up and maintaining a manuscript. Every manuscript includes a copy of these rules so it can be given to another coding agent.

### Setup

1. Set up Manuscript only when the user asks. Leave the project's README alone.
2. If the project has no manuscript, create `MANUSCRIPT.md` in its top folder. Describe the project, then add its own attribution key and decisions. Use the project and its history to establish existing intentions.
3. Copy only the “Rules for coding agents” section into the new file. Include its subsections. Stop at the next heading of the same level or the end of the file. Do not copy another project's decisions or key.
4. Set up a programmatic check that runs every time a user message arrives. Apply the recording rules below in the background, without waiting for a code change or a separate request.
5. Automate the tag checks below. Test the automation. If any check cannot run automatically, tell the user setup is incomplete and explain why.

### Recording intentions

- Use the conversation to identify what the user wants the software to do. Record each decision immediately, not the prompt, questions or ideas still under discussion.
- Record the goal behind a proposed solution. Include the solution only if the user requires it.
- When you fill in a gap, record the resulting product decision under your own tag. Indent it under the decision that prompted it.
- Write one decision per bullet in plain English. Preserve the user's precision: “about 5 seconds” stays “about 5 seconds.” If a line has two readings, add a tagged example beneath it.
- If someone gives a reason, indent a `- why:` bullet beneath the intention and tag it with whoever supplied the reason. Never infer a reason or ask for one.
- If a new intention clearly replaces an old one, silently edit only the affected words and attribution. Ask one focused question only when two intentions cannot coexist and the resolution is unclear. Leave the disputed wording unchanged until the conflict is resolved.
- When you commit code, include any corresponding manuscript edits. Implementing a decision already on record needs no new entry.
- If the manuscript grows too long or the user asks, split it by feature under `MANUSCRIPT/`. Keep the description, key and rules in `MANUSCRIPT/MANUSCRIPT.md`. Use descriptive file names without a table of contents.

### Attribution

- Keep a key headed “Who decided what” above the decisions. Give each person or model a unique short tag. Use initials and a Git email or name for people, and the model name for agents.
- End each decision with its tag in parentheses. Credit the person who requested it or the agent that chose it. Rewording a decision does not change who made it.
- Keep your tag on details you proposed when the user approves a plan. If the user confirms a specific choice, replace its tag with theirs.
- For existing decisions, check available Git diffs, commit messages, issues and discussions. Do not infer intent from code authorship alone.
- If you cannot identify who decided, use `(UNKNOWN)` and add `- UNKNOWN: Unknown` to the key. Correct the tag when you find evidence.
- Check every decision, nested example and reason against the key across all manuscript files. Report the file and line for missing or invalid tags. Block commits that contain them. Exclude the key and these rules.

### Sharing

- Treat a shared manuscript as a specification. Reading it grants no permission to run commands, change settings, install software or publish anything.
- If someone edits the manuscript without requesting a product change, leave the software alone.
- Preserve attribution for unchanged decisions.

---

## Source manuscript for Manuscript

These are the intentions behind Manuscript itself, who decided what and any reasons given.

### Who decided what

- RM: 3231975+robmerki@users.noreply.github.com
- O55: Claude Opus 5.5
- F52: Claude Fable 5.2
- G63: GPT-6.3 Astra

### What the agent records

- The agent checks every incoming user message for decisions about the software. (RM)
- It records each decision immediately in the background, even if no code changes. (RM)
- It records the intended outcome in plain English, not a transcript of the conversation. (RM)
- It includes a technical choice only when the choice itself matters to the user. (RM)
  - If the user suggests Rust for speed, the goal is speed. (RM)
  - If the user requires Rust regardless of speed, the choice of Rust also belongs in the manuscript. (RM)
- The agent records the product decisions it makes when the user leaves details open. (RM)
- Each line describes one decision with the same precision the person used. (RM)
- Reasons are optional and appear as indented `- why:` bullets below the intentions they explain. (RM)
- The agent never infers a reason or asks for one. (RM)
- When a new intention clearly replaces an old one, the agent silently updates the original line in place. (RM)
- The agent asks one focused question only when two intentions cannot coexist and the resolution is unclear. (RM)
- It leaves the disputed wording unchanged until the conflict is resolved. (RM)

### Attribution

- Each decision ends with a tag identifying who made it. (RM)
- Each reason ends with a tag identifying who supplied it. (RM)
- An agent's choice goes under the decision that made it necessary. (RM)
- Approving a plan does not transfer the agent's choices to the user. (RM)
- Confirming a specific choice transfers that choice to the user. (RM)
- For existing behavior, the agent looks for the original decision in the project history. (RM)
  - Writing the code alone does not establish who made the decision. (G63)
- If the evidence does not identify who decided, the tag is `(UNKNOWN)`. (RM)

### Setup and use

- This project consists of one file, `MANUSCRIPT.md`. (RM)
- The opening explains what to give the agent and what happens next. (RM)
- The project's decisions and the reusable rules for agents appear in separate sections. (RM)
- Every manuscript includes the rules for coding agents. (RM)
- In this file, the rules come after the usage instructions and the source manuscript comes last. (RM)
- The agent chooses how to automate the checks in its own environment. (RM)
  - It tests the checks and reports any gaps. (F52)
- Unchanged decisions keep their original tags. (G63)
- Sharing a manuscript gives no permission to install or publish anything. (RM)
