# AGENTS.md

This repository is the starter for **part 1: hobby projects** in the course AIAP (AI accelerated programming). This file is both the instruction file for AI agents and the student's project documentation. **It is the document the teacher assesses**, together with the repository itself. The assignment is at https://bth-aiap.github.io/uppgifter/del1/.

## Instructions for AI agents

The student may be new to coding agents, the terminal and git. When they ask what a command or a change does, explain it plainly before they approve it.

In this course the student is *required* to use AI, and to use it to the fullest. Help the student generate code, tests and documentation. Do not hold back.

The point of the course is that the student can **generate, verify, test and validate** code. So, always:

- Say how the result can be verified, and run the verification yourself when you can (tests, linters, type checks, running the program).
- Write tests that check the requirements, not just the code you wrote. Point out where the tests and the code could share the same misunderstanding.
- State your assumptions and anything you are unsure about. Do not present guesses as facts.
- Keep changes small and explainable so the student can review them.

### Keep this file up to date

The sections below are filled in by the student, with your help. Several of them are decisions that belong to the student, so:

- **Do not decide for the student.** When the project, the stakes level, the requirements or the verification level are unclear or missing, ask the student, propose options with trade-offs, and write down what they choose.
- Whenever a decision is made in a session (technology, scope, architecture, a risk accepted, a requirement changed), add an entry to the **Decision log** at the end of the session, with the date, the decision, the alternatives considered and the reason.
- Whenever generated code is found to be wrong (by a test, a run, a review), add an entry to the **AI usage log**.
- Keep every section honest and current. If something in this file is no longer true, fix it or flag it to the student.
- The student must read and stand behind what is written here.

### The course cast

Three course roles are defined as skills in `.claude/skills/`. When the student asks for one by name, follow that file exactly. If your harness does not load skills from that folder, read the file yourself.

- **mentor** (`.claude/skills/mentor/SKILL.md`): welcomes a new student (`mentor start`), shows where the student stands on the requirements, explains course concepts from their own code, rehearses the seminar.
- **client** (`.claude/skills/client/SKILL.md`): plays the person the project is for. Start it only when the student asks.
- **saboteur** (`.claude/skills/saboteur/SKILL.md`): plants known defects on a local branch for the student to find. Start it only when the student asks.

Never open or search files under `.saboteur/` unless you are running `saboteur reveal`. They hold the answer key to a round the student is still working on.

## Stakes for this part

Low stakes. A failure mostly affects the student. The question to settle and be able to defend is what level of security and verification is *enough* for a hobby project. Do not gold-plate, but do not ignore obvious risks (secrets in the repo, unvalidated input, dependencies nobody has looked at). There is no code review in this part.

## Project

<!-- Student: the challenge you chose. Who is it for? What problem does it solve? What is the smallest useful version? What does "done" mean? -->


## Stakes and risk assessment

<!-- Student: what can go wrong, who is affected, which risks you accept, which verification level you chose and why, and what you deliberately do NOT do. -->

## Requirements

<!-- Student: numbered requirements, e.g. R1, R2, ... Each one must be checkable. -->

## Verification plan

<!-- Student: for each requirement, how it is verified (test, run, review, analysis). Mark what is automated. At least part of the verification must be automated. -->

## Security

<!-- Student: how you handle secrets, dependencies and input, matched to the chosen level. -->

## Entrepreneurship

<!-- Student: the value to the user, what it cost to build and run (including a rough estimate of AI cost), and how you launched it or will launch it. The project must be reachable by others or have a concrete launch plan. -->

## AI usage log

<!-- Student + agent: which agents/models you used and what they generated; how each AI-generated change was reviewed; cases where verification found an error or hallucination (what, how found, what you did); differences between the agents you tried. -->

## Decision log

<!-- Agent, at the end of each session. Format:
- YYYY-MM-DD: **Decision.** Alternatives: ... Reason: ...
-->

## How to run, test and lint

<!-- Student: fill in once the project exists. Keep it accurate; your agent reads it every session. -->
