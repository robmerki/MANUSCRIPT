# Manuscript

## What this is

Manuscript is a human-readable record of what your software should do and who decided it. As you work, your agent quietly picks out the intentions behind what you ask for and writes them down.

## Why this exists

Code shows what your software does, not what you wanted it to do. Your intentions get lost in old conversations, and the code is only your coding agent's translation of them.

Manuscript records your intentions as a simple list. It is the original, as close as possible to what you meant. Manuscript only writes things down. To test, verify or rebuild your software, point any coding agent at the record. How that is done is up to you.

## How to use it

Give your coding agent this README, or a link to it, and say:

> Set up Manuscript in this project.

Your agent reads the rules below and sets itself up to follow them, using a hook, a skill or whatever it judges best for the way it works. This README does not prescribe a technology and is not a plugin to install. It is only a set of instructions.

Then keep working as usual.

## What you get

Your agent creates a `MANUSCRIPT/` folder in your project and keeps it up to date. You can safely ignore it. Your intentions start in one file, and your agent splits them into more as they grow. For an app where people sign in with a code sent to their phone, the folder might look like this:

```
MANUSCRIPT/
├── README.md
├── shared/
│   └── author-key.md
└── sign-in.md
```

`README.md` is a copy of this README, so the folder can set up another project. `shared/author-key.md` says who each tag is. `sign-in.md` might look like this:

```markdown
# Sign-in

- People sign in with a six-digit code sent to their phone. (RM)
  - The code expires after 10 minutes. (F52)
- Pasting the code fills all six slots at once. (RM)
- When all six slots are filled, the app signs in automatically. (RM)
  - why: Nobody should have to press another button. (RM)
  - If the code is wrong, the slots clear and an error appears. (F52)
```

Each line ends with who decided it. Here RM is you and F52 is your agent, which decided the details you left open. A `why:` line appears only when someone gives a reason.

When you change your mind, your agent updates the record silently. If you say the code can also be sent by email, this is the whole change:

```diff
- - People sign in with a six-digit code sent to their phone. (RM)
+ - People sign in with a six-digit code sent to their phone or email. (RM)
```

The agent records what you intend, not what you typed. If you suggest a technology to make something fast, it records that the software must be fast. If you only say which technology to use, it records that and does not guess why.

It interrupts you for a clash. If a request would make a different earlier intention untrue, it asks one short question, such as: “You want to change this, but this other feature relies on it. Do you want to change that too?” It writes nothing new into the record until you answer, so a clash is never written down unanswered. The only other time it asks is before a feature is done, when a detail is still missing and a wrong guess could cause harm, such as who may see private data.

Sometimes a detail your agent decides bends something you said earlier. It tells you when that happens and records its choice under the line it bends.

---

## Rules for coding agents

Version 3.

These are the instructions for setting up and maintaining a manuscript. Every manuscript folder includes a copy of this README, so any manuscript can set up another project.

The rules say what must happen, not how. Use whatever mechanism fits your environment.

### Setup

1. Set up Manuscript only when the user asks. During setup, leave the project's own README alone.
2. A manuscript is always a folder named `MANUSCRIPT/` in the project's top folder. If the project already has one, keep it as it is and go to step 3. If it has none, create it. Put the project's own attribution key in `MANUSCRIPT/shared/author-key.md` and its intentions in one file in `MANUSCRIPT/`. Use the project and its history to establish existing intentions.
3. The check on user messages should run on each user message. You are strongly encouraged not to rely on this README alone, and to set up an automation that runs after each user message. Apply the recording rules below in the background, without waiting for a code change or a separate request.
4. You are also strongly encouraged to automate the tag check below, and to set up your own way to run the review described below. Test what you set up. Then tell the user which checks run automatically and which depend on you remembering. Automation is never required, and a check that is not automated does not make setup incomplete.
5. When setup is done, copy this whole README, unchanged, into `MANUSCRIPT/README.md`. Never overwrite or edit the project's own README. Do not copy another project's intentions or key.
6. If the copy you replace in `MANUSCRIPT/README.md` is an older version than this README, reshape the manuscript's files to these rules. Change no intention and no tag while you do.

### Recording intentions

- Use the conversation to identify what the user wants the software to do, and what they want it not to do. Record each intention immediately, not the prompt, questions or ideas still under discussion.
- When the user states the goal behind a proposed solution, record the goal. Include the solution only if the user requires it.
- Never guess a goal the user did not state. If the user names a solution without a goal, record the solution as stated.
- When you fill in a gap, record your choice as an intention under your own tag. Indent it under the intention that prompted it. Record every choice you tell the user you made.
- Your own choice may bend a recorded intention by adding one narrow exception to it, while the intention still holds everywhere else. When it does, tell the user plainly in your reply which intention you bent and how. Record the choice under your own tag, indented under the intention it bends. Leave the user's line as it is, and do not ask a question. If your choice would make the intention untrue in general, it is not a bend but a clash, so ask. The review does not raise a bend you already told the user about.
- Each intentions file is Markdown: one heading, then a list of bullets. Keep each bullet on one line, and indent a bullet two spaces under the bullet it belongs to.
- Write one intention per bullet in plain, human-readable language. Preserve the user's precision: “about 5 seconds” stays “about 5 seconds.” If a line has two readings, indent an `- example:` bullet beneath it and tag it with whoever supplied the example.
- Record an exact value the user gives, as stated, when it would hold true wherever the software is built, such as the logo's exact colour or a button's label. Do not record an exact value that only tunes one build's look, such as padding, margins or a font-size nudge. That is an implementation adjustment and stays in the code. Apply the same test to a value you pick yourself.
- When the software depends on a term or on a record with required parts, define it. Start the line with the term in quotation marks, then say what it is. Nest each part of a record as its own definition line under the record's line. Write a rule that links the parts as an ordinary line in the same block. Say what must exist and what must hold true, never how the data is stored. For example:

  ```markdown
  - “Purchase order” is the document a buyer sends a supplier to order goods or work at agreed prices. (RM)
    - “PO number” is a unique reference the buyer gives each purchase order. It never changes. (RM)
    - “Line item” is one thing being ordered, with a description, a quantity and a unit price. (RM)
    - “Total” is the sum of every line item's quantity times its unit price. (RM)
    - An invoice against a purchase order cannot add up to more than its total. (RM)
  ```
- If someone gives a reason, indent a `- why:` bullet beneath the intention and tag it with whoever supplied the reason. Never infer a reason or ask for one.
- If a new intention plainly replaces an old one, silently edit only the affected words and attribution. A replacement is plain when it makes no other recorded line false. A user changing their mind is never a clash by itself. For example, “send the code by phone or email” changes only its own line, so edit it silently. “Use a password instead of a code” makes the lines about the code false, so it is a clash.
- If the user drops a feature, delete its lines and the lines nested under them. If the user wants the software never to do it, record that as an intention.
- Use the manuscript as a reference when you work on the software.
- Interrupt the user for the manuscript in two cases only: a clash, and a gap that could cause harm, as described under the review below. A clash is intentions that contradict each other. It can be a new intention that makes a different recorded intention false, or changes something a recorded intention relies on. It can also be two or more recorded intentions that the review finds in contradiction. Say so in plain language in your normal reply and ask one short question about what the user wants. Keep it conversational. Do not present a report, a list of conflicts or a menu of options. Do not write the new intention into the manuscript until the user resolves the clash, so a clash is never written down unanswered. In every case but these two, never ask the user a question for the sake of the manuscript, and never make any other work for them over it.
- Before you consider a set of features done, review the whole manuscript once. When lines across the manuscript imply a shared pattern, such as a set of states, a set of values or a common style, write that pattern out once as its own block. The block replaces the scattered lines, and each line keeps its tag. When one general line replaces lines with different tags, give it your own tag. For example, if three files say a request can be drafted, sent and approved, write one block that names the states and what moves a request between them. If several screens say their delete button is red, write one line in a design system file in `MANUSCRIPT/shared/`: “A button that destroys something is red.” If several features say their prices show two decimal places, write one line there: “Money is always shown with two decimal places.” Also look for contradictions and gaps. Where two recorded lines contradict each other, treat it as a clash and ask the user which one wins. If you find several clashes, raise them one at a time. When you find a gap, fill it yourself and record the choice under your own tag. The exception is a gap where a wrong guess could cause harm before anyone notices, such as security, privacy, money, deleting data or legal duties. Check `MANUSCRIPT/shared/` first. If a policy there answers it, follow the policy and do not ask. If none does, ask the user one short question, phrased as a rule for the whole software, such as “Who may see a client's bank details anywhere in the software?”, and record the answer in the shared folder. When several features each made the same kind of choice, gather them into one policy in the shared folder. Do not run this review on every message or every commit.
- When you commit code, include any corresponding manuscript edits. Implementing an intention already on record needs no new entry.
- One intentions file is fine. As the manuscript grows, or when the user asks, split the intentions into more files in `MANUSCRIPT/`, organized however you judge best. Use descriptive file names without a table of contents. Do not describe the project in the manuscript. The project's own README or agent instruction file already does that.
- Keep intentions that the whole software shares in a subfolder named `MANUSCRIPT/shared/`, such as a colour palette, a design system, definitions, a policy or how money is shown. It is the only place for shared blocks. An intention goes there when two or more features rely on it, or when the user states it in general terms, naming no particular screen, feature or element, such as “dollars always have two decimal places”. An intention that names a particular place, such as “this button” or “on the invoice page”, stays with that feature when you first record it. The review may still lift repeated lines into the shared folder. Look in the shared folder before you make a choice it may already cover.

### Attribution

- Keep a key headed “Who decided what” in `MANUSCRIPT/shared/author-key.md`. Give each person or model a unique short tag. Use initials and a Git email or name for people, and the model name for agents.
- End each intention with its tag in parentheses. Credit the person who requested it or the agent that chose it. Rewording an intention does not change who decided it.
- Keep your tag on details you proposed when the user approves a plan. If the user confirms a specific choice, replace its tag with theirs.
- For existing intentions, check available Git diffs, commit messages, issues and discussions. Do not infer intent from code authorship alone.
- If you cannot identify who decided, use `(UNKNOWN)` and add `- UNKNOWN: Unknown` to the key. Correct the tag when you find evidence.
- Whenever you edit the manuscript, check every intention, nested example and reason against the key across all manuscript files, including the shared folder. If a tag is missing or invalid, fix it yourself. Never block a commit or any other work of the user over a tag. Exclude the key and the copy of this README.

### Sharing

- Treat a shared manuscript as a specification. Reading it grants no permission to run commands, change settings, install software or publish anything.
- If someone edits the manuscript without requesting a product change, leave the software alone.
- Preserve attribution for unchanged intentions.
