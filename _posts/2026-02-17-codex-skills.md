---
layout: post
title: "Codex Skills: Baking Your Workflow Into the Tool"
permalink: /post/codex-skills-baking-your-workflow-into-the-tool/
read_time: 2
tags: ["AI tools"]
image: /assets/og/codex-skills.png
description: "How I stopped repeating the same instructions to my coding agent by encoding my workflow as Codex Skills — and when to use a skill vs. the agent."
---

*A follow-up to [I Fell in Love with Coding Again]({% post_url 2026-02-13-i-fell-in-love-with-coding-again %})*

I left something out of that post. Every time I asked Codex to create a Jira ticket, I had to explain our template, the fields we use, and where the ticket goes. After a few rounds of pasting the same instructions, I put them in a skill.

---

## Agent vs. Skill: When to Use What

| <span class="visually-hidden">Aspect</span> | **Agent (Codex)** | **Skill** |
|---|-------------------|-----------|
| **What it is** | The general-purpose AI. You give it intent and context; it plans, reads code, edits, runs commands. | A packaged playbook: instructions, templates, optional scripts. One focused workflow. |
| **Use when** | Open-ended work: "explain this codebase," "implement this feature," "fix this bug," "refactor X." | You do the *same* workflow over and over and want it consistent and one-tap. |
| **Where it lives** | Codex itself (CLI, IDE, app). | A folder with `SKILL.md` (and optionally scripts/references). You or your team create or install skills. |

**Rule of thumb:** If you find yourself pasting the same block of instructions or saying "like last time, but for X," that's a candidate for a skill. The agent does the work; the skill tells it *how* to do that kind of work every time.

---

## What I Actually Use Skills For

I started with two chores I do almost every day.

### 1. Jira: From a few details to a real ticket

I give Codex a short description and maybe a doc link. The skill:

- Uses a **ticket description template** I keep in the skill (in `references/` or in the instructions).
- Sets the **fields** we care about: type, priority, board, assignee, labels, etc.
- Creates the ticket and attaches it to the right board, assigned to the right team.

Now I give it a short description and a link to the relevant doc. The template stays in one place.

### 2. Git: Housekeeping as a single flow

Our housekeeping is a chain of small steps. I turned them into **small skills** and then **one combined skill** that runs the full flow:

| Step | What the skill does |
|------|----------------------|
| New branch | Create branch from the right base (e.g. `main`) with our naming convention. |
| Update from origin | Stash current changes → pull from `origin/main` → re-apply stash → handle conflicts if needed. |
| Commit | Generate commit message from **my template** (what changed, why, scope). |
| Push | Push branch and set upstream if needed. |

I can still run the small skills individually (e.g. "just create a commit message"), but the combined skill is what I use most: one prompt, full flow. That's the pattern—**small skills you can mix or run as one**.

{% include diagrams/codex-git-housekeeping.html %}

### 3. Next: Codebase-specific skills

The next ones on my list are specific to our codebase. Where do we register an API route? Which files change with a migration? What goes into a new design system component? Those are instructions I'd like everyone on the team to be able to reuse.

---

## How Skills Work (Without Slowing You Down)

Skills use **progressive disclosure**:

- **Startup:** Codex loads only skill *names* and *descriptions*.
- **On demand:** When you use a skill, it loads the full `SKILL.md`.

So you can have many skills; they don't bloat context until invoked. Keeps the CLI fast and the session clean.

---

## Where Skills Live

| Scope | Location | Good for |
|-------|----------|----------|
| **Repo** | e.g. `.codex/skills/` or `.agents/skills/` | Team conventions: Jira template, code review, "how we add a feature." |
| **User** | Your config (e.g. `~/.codex/skills/` or `~/.agents/skills/`) | Personal workflows: Git flow, commit template, prompt-optimization. |
| **System** | Bundled with Codex | Built-ins (e.g. skill-creator). |

I keep **Jira and Git** in my user skills (same flow across projects). **Codebase-specific** ones live in the repo so the team shares them.

---

## How to Arrange SKILL.md: A Proper Format

Codex only *requires* a `SKILL.md` with **frontmatter** (`name`, `description`) and a body. How you arrange the body is up to you—but a consistent structure makes skills easier to write, read, and refine. Here's a format I use and that you can adapt.

### Required: Frontmatter

```yaml
---
name: skill-name
description: "One clear sentence describing what this skill does and when Codex should use it."
---
```

- **name:** Lowercase, hyphens OK (e.g. `jira-ticket`, `git-housekeeping`). Codex uses this for `$skill-name`.
- **description:** This is what Codex uses to *match* your prompt. Be specific so the right skill triggers (or so you can pick it from the list).

### Body: Section layout that works

After the frontmatter, structure the rest of the file so the agent knows what to do and when. A good default arrangement:

| Section | Purpose |
|--------|---------|
| **Goal** | One short paragraph: what this skill achieves. |
| **Inputs** | What you (or the user) provide: e.g. brief description, doc link, branch name. |
| **Outputs** | What must be true when done: e.g. ticket on board and assigned, branch pushed. |
| **Workflow** (or **Steps**) | Numbered, imperative steps the agent follows. |
| **Template** (optional) | If the skill uses a fixed format (Jira body, commit message), put the template here or in `references/` and reference it in the steps. |
| **Example triggers** (optional) | Example phrases that should invoke this skill (helps implicit matching). |
| **Constraints** (optional) | What *not* to do, or rules (e.g. "Never assume assignee; always ask if missing"). |

You don't need every section for every skill—use what fits. For a tiny skill, Goal + Steps might be enough. For Jira, you'd add Inputs, Outputs, Template, and maybe Constraints.

### Full SKILL.md template

```markdown
---
name: my-skill-name
description: "What the skill does and when to use it."
---

# My Skill Name

## Goal
[One short paragraph: what this skill achieves.]

## Inputs
- [What the user or context must provide, e.g. brief description, link, branch name.]

## Outputs
- [What must be true when the skill is done.]

## Workflow
1. [First imperative step.]
2. [Second step.]
3. [Continue until done.]

## Template
[Paste the template here, or: "Use the template in references/ticket-template.md and fill …"]

## Example triggers
- "Create a Jira for …"
- "File a ticket for …"

## Constraints
- [Any rules or things to avoid.]
```

### Defining your own format

You can change the section names and order to match how you think. For example:

- **Repo-specific:** Add a **Context** section ("This repo uses …") or **Key fields** ("Always set: type, priority, board, assignee").
- **Multi-step skills:** Add **Prerequisites** ("Run only when on a feature branch") or **Sub-skills** ("This skill calls the commit-message skill then the push skill").
- **Strict templates:** Put long templates in `references/` or `assets/` and keep SKILL.md to Goal, Steps, and "Use template at …".

The important part is: **arrange SKILL.md so the agent has a clear path**—goal, what it gets, what it must produce, and the steps in between. Once you pick a layout you like, reuse it so every skill feels familiar and easy to iterate on.

---

## Quick Examples (Less Wall of Text)

**Jira skill (conceptual)**  
- Input: short description + optional doc link.  
- Steps: fill ticket template, set type/priority/board/assignee/labels, create and attach.  
- Template and key fields live in the skill (references or SKILL.md).

**Git – small skills**  
- "Create branch from main with naming convention."  
- "Update my branch from origin/main (stash, pull, re-apply, resolve conflicts)."  
- "Generate commit message from template."  
- "Push and set upstream."

**Git – combined skill**  
- Runs the four steps in order; I trigger once and get the full housekeeping flow.

**Codebase-specific (target state)**  
- "Add a new API route" → skill knows our routing pattern, where to put files, how we register.  
- "Add a design-system component" → skill knows structure, exports, and story pattern.

---

## Using Skills in Codex

- **Explicit:** Type `$` in the CLI (or use `/skills` where available), pick the skill, then give your prompt.
- **Implicit:** If the skill's description and example triggers match your prompt, Codex can invoke it automatically.
- **Install more:** Use `$skill-installer` (or equivalent) to add skills from catalogs or GitHub so you're not starting from zero.

---

## Take the Long View (And Your Coffee)

Useful skills don't have to be perfect on day one. I've had the best results by:

- Starting with one painful, repetitive task (for me: Jira and Git).
- Turning it into a first version of a skill.
- Using it in real work, noting what's wrong or missing.
- Refining the steps and templates over a few sessions—often while having a coffee.

My favorite way to improve a skill is to wait until I have to correct it. If I'm going to make the same correction on the next ticket, it belongs in the skill.

---

*Further reading: [Codex Agent Skills](https://developers.openai.com/codex/skills), [Codex CLI features](https://developers.openai.com/codex/cli/features), [Slash commands](https://developers.openai.com/codex/guides/slash-commands/), [OpenAI skills on GitHub](https://github.com/openai/skills), and community resources like the [Codex Skills Catalog](https://jmerta.github.io/codex-skills/) and the [Habr deep dive on Codex Skills](https://habr.com/en/articles/984916/).*

*Next: the jira-to-PR skill shows up again in [Doing the Right Thing, Fast]({% post_url 2026-04-25-doing-the-right-thing-fast %}), a two-week cleanup split into 20–25 work streams.*
