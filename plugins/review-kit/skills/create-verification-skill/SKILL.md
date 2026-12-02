---
name: create-verification-skill
description: Use when the user asks to create or update a verification skill for their project, for example "create a verify skill for this repo", "make a skill that runs and drives the app", "set up a way for Claude to check features in the real app". Also use when they want a repeatable way to launch the real app, use it like a user and capture proof that a feature works.
---

# Create a verification skill

Tests show that code does what its author expected. They do not show that the app starts and that a feature works when someone uses it. This skill writes a project-local skill in the user's repo, `.claude/skills/verify-<app>/`, that tells any later Claude session exactly how to launch the app, use it the way a user does, and capture evidence of what happened.

The reader of what you generate is another Claude session in the middle of a task. It has never seen this app and cannot ask you anything. Write for that reader: exact commands, real names from this repo, and what the output looks like when a step worked.

You write files only under `.claude/skills/verify-<app>/`, including the evidence and scratch data of your own runs. Do not change product code, and do not commit unless the user asks.

## 1. Learn the app from the repo

Answer these from the code, README, scripts and CI config. Ask the user only for what the repo cannot tell you, such as credentials or which of several apps to target.

- **Surface:** what does a user touch? A web UI, a CLI, an HTTP API, a desktop or mobile app, a library. If there are several, cover the main one and name the others in the skill as not covered.
- **Run:** how does it start locally? Prefer the repo's own documented command. Note ports, environment variables, seed data, migrations and auth.
- **Drive:** how can a session operate it? Use what the repo already has first: end-to-end specs, scripts, a debug port. Otherwise: HTTP requests for a service, commands with captured stdout, stderr and exit code for a CLI, a `tmux` session for an interactive terminal app, a browser automation tool for a web UI.
- **Observe:** what can be captured as evidence? Response bodies, terminal output, exit codes, screenshots, logs, files written, database rows.
- **Isolate:** which port, data directory, database or profile does a default run use, and how do you point a run somewhere else? The user may have the app open while a verification runs. A run must never touch that instance or their real data.

Then start the app once yourself and use it, before writing anything. What you write must come from what you saw, not from what the README says. Pay attention to the gap between "the process answers" and "the app is usable": a health endpoint can return OK while migrations or warm-up are still running.

If the app does not start from a clean checkout, stop and tell the user exactly what failed. A skill written against a broken app teaches wrong steps.

If `.claude/skills/verify-*` already exists, update it instead of replacing it: follow its steps as section 4 describes, fix what no longer matches the app, and add features that are missing from its map.

## 2. Write the skill

Write `.claude/skills/verify-<app>/SKILL.md`. It needs YAML frontmatter with `name: verify-<app>` and a `description` that names the app, its surface, and when to use the skill; without frontmatter the skill is never loaded. Give it these sections, filled with what you found. Leave no placeholders.

- **Launch:** the exact command that starts an isolated instance, on its own port and its own empty data directory, including any migrations and seed data. State how to tell it is ready by checking something a user needs, such as a real request that succeeds, not only that the process is up. For a CLI with no long-running process, launch means building or installing once; each drive then runs against its own data directory. When a server and a CLI share one store, launch the server as the run and point the CLI at the same run's data directory.
- **Doctor:** one read-only check that answers "is this the instance I started, and is it usable?": the recorded process is alive, it owns the expected port, it uses the run's data directory, and a real request succeeds. The reader runs it first whenever something looks off.
- **Drive:** how to perform user actions, with real routes, commands, selectors and prompts from this repo. Prefer stable handles (route paths, accessible names, data attributes, prompt strings) over screen coordinates or element order.
- **Evidence:** what to capture and the one place it goes: `.claude/skills/verify-<app>/runs/<run-id>/`, one directory per run. Add a `.gitignore` in the skill's directory that ignores `runs/`, so evidence and scratch data never show up as changes. A proof contains the action and the resulting state, not only the final screen. It goes through the path a user takes, not internal functions or test-only endpoints. It checks the side effect (the file, the row, the message) as well as the response, through a second route where one exists.
- **Cleanup:** how to stop what the run started and remove its scratch data. Stop processes by the process ID recorded at launch, never by name or by port, because that can kill the user's own instance. Cleanup never deletes the evidence.

If a step takes more than a few commands, ship a helper script in the skill's directory and show its exact invocation through its interpreter, for example `bash .claude/skills/verify-<app>/scripts/launch.sh`. The reader should never have to read a script to learn how to call it.

## 3. Add the feature map

The skill's body says how to operate the app. The feature map says what there is to verify. Create `features/README.md` as an index, plus one file per user-facing feature. Start with the three to five most important, found from routes, commands, menus or docs.

Each feature file uses these headings:

```markdown
# Add a note

One paragraph: what the user can do and what they see.

## How a user gets to it
Every entry point, for example the API route and the CLI command.

## How to drive it
Preconditions, then each user action paired with the exact command and the result to expect.

## What proves it works
The observable end state, including the side effect and where to look for it.

## Gotchas
Traps that waste or invalidate a run.
```

Describe behaviour as you observed it. Every command and expected result in a feature file must be one you ran and saw, at least by hand; mark anything you could not run as unobserved. If a feature does not work, or the seed data lacks something a journey needs, write that under Gotchas and tell the user. Never weaken a journey so that it passes.

## 4. Prove the skill before handing it over

A generated skill that was never executed is a draft. From a clean state, follow only what you wrote, as the cold reader would: launch, doctor, drive one mapped feature, capture evidence, clean up. One feature is enough; the map exists so that later runs cover the rest.

Then check:

- the evidence is still at the named location after cleanup;
- nothing you started is still running, and the port is free;
- `git status` shows no change outside `.claude/skills/verify-<app>/`;
- the app's default data location is as it was. Git does not show ignored paths, so check this directly: record a listing or checksum of the default data directory before the run and compare it afterwards, or confirm it still does not exist.

Fix whatever failed and run it again. Run cleanup after a failed attempt too, so that broken attempts do not leave processes and ports behind.

## 5. Report

Tell the user, briefly:

- the files you created;
- what you ran and which feature you proved, with the evidence location;
- what is not proven: features that are mapped but were not driven, surfaces not covered, and anything you assumed;
- bugs in the app that you ran into, each with the input that triggers it;
- that the skill is available in new sessions in this repo, and that committing it shares it with the team.
