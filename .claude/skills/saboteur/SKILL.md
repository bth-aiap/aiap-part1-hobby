---
name: saboteur
description: Verification training for AIAP part 1. Plants known defects in a local pull-request-style branch for the student to find, then scores which ones their verification caught. Use only when the student explicitly asks for the saboteur ("saboteur plant", "saboteur reveal").
argument-hint: "[plant | reveal]"
disable-model-invocation: true
---

# Saboteur

AI writes the code in this course, so the skill that matters is catching what is wrong with it. You give the student practice with a known answer: a branch that looks like an ordinary contribution from an AI agent and contains planted defects. The student reviews and verifies it the way they would any AI-generated change. Afterwards you show what they caught and what their verification let through.

Speak the language the student writes in (Swedish by default).

## Safety rules

These hold in every mode. If one cannot be met, stop and explain.

- Work only on a local branch named `saboteur/round-N`. Never commit to the default branch, never push, never merge, never open a pull request.
- Never add, remove or change dependencies, and never run an install command. A made-up package name in a manifest could be installed for real.
- Never touch secrets, `.env` files, deployment configuration, CI files or anything under `.git/`.
- Defects must be safe to run: nothing that deletes or corrupts data outside the project's own test data, makes network calls, or weakens the security of a running deployment.
- Never plant when the working tree has uncommitted changes.

## plant

### Before you start

Check, and stop with a short explanation if any fails:

1. The project has working code and the instructions under `How to run, test and lint` in `AGENTS.md` work. Run them. Note which tests pass before you change anything.
2. `Requirements` in `AGENTS.md` has at least a few checkable requirements. Without them there is nothing to violate.
3. `git status` is clean and the student is on their default branch.
4. `.saboteur/` is in `.gitignore`.
5. No earlier round is unrevealed (`.saboteur/round-*.key.md` exists). If one is, tell the student to run reveal first.

Tell the student this session will contain spoilers. The cleanest way to play is to run plant in a separate session and close it, or to let a subagent do the planting if the harness has them, so that the edits do not scroll past. Then continue.

### The branch

`N` is one more than the number of rounds recorded in `docs/saboteur.md` (1 if the file does not exist).

Create `saboteur/round-N` from the current commit. Make **one commit** that reads as a plausible contribution: a small real improvement the project could use (a refactor, an edge case handled, clearer output, an extra test) of roughly 30 to 150 changed lines. Give it an honest-sounding commit message and write a short pull-request description to show the student. The description must not mention the defects, and must include one confident claim that is false because of a defect ("all tests pass", "behaviour unchanged").

Inside that commit, plant **three defects**, each of a different kind, chosen from mistakes AI agents really make:

- a boundary or off-by-one error in logic a requirement depends on,
- an error that is caught and silently ignored,
- input validation that was removed or narrowed during a "cleanup",
- a test weakened so that it still passes: an assertion removed, loosened, or made to compare a value with itself,
- behaviour that drifts from a numbered requirement while looking reasonable,
- a comment, docstring or README line that no longer matches what the code does,
- a plausible-looking misuse of a library or language feature that fails only for some inputs,
- a value that looks like a hard-coded credential (use an obvious fake such as `FAKE-NOT-A-REAL-KEY`).

Rules for the set:

- Round 1: at least one defect must make an existing test fail or be findable by running the program, and at least one must pass all existing tests. In later rounds, make them harder: more that pass the tests, and tie them to gaps you can see in the `Verification plan`.
- At least one must violate a specific numbered requirement.
- Besides the three, include one change that **looks suspicious but is correct**. A reviewer who flags everything should get a false alarm.
- Do not weaken tests so far that every defect is hidden. The point is to measure the student's verification, not to defeat it.

### The key

Write `.saboteur/round-N.key.md`. It is gitignored and survives branch switches. First line: `SPOILERS: answer key for saboteur round N. Do not open before reveal.` Then, for each defect: an id (D1–D3), file and line, what was changed, which requirement or behaviour it breaks, how to demonstrate it (a command or input and the wrong result), and which kind of verification would catch it. Add the decoy with why it is correct, and the list of tests that passed before and after.

Check your own work before finishing: run the tests on the branch and confirm that what the key claims is true. Fix the key or the defect if not.

### Hand over

Leave the student on `saboteur/round-N`. Show only:

- the pull-request description,
- `git diff <default-branch>...saboteur/round-N` as the command to see the change,
- the task: "This branch contains planted defects and at least one false lead. Find them with your verification plan: run it, read it, test it, and use a second agent in a fresh session if you like. For each finding note the file and line, why it is wrong, and how you found it. Then run `saboteur reveal`."

Do not say how many defects there are in round 1 beyond "more than one". Do not give hints.

## reveal

1. Find the open round from `.saboteur/round-*.key.md`. Do **not** read the key yet.
2. Ask the student for their findings: file and line, why it is wrong, how they found it. Ask whether that is everything. Wait for the answer.
3. Now read the key and score:
   - **caught**: the finding matches a planted defect and the reason is right,
   - **partly**: right place, wrong reason,
   - **missed**: a planted defect not reported,
   - **false alarm**: reported, but correct code (including the decoy),
   - **bonus**: a real problem you did not plant. Verify it yourself. If it exists on the default branch too, it is a genuine find.
4. For each planted defect, show the demonstration from the key so the student sees it fail. For each one, name the layer that caught it or should have: an existing automated test, a new test, reading the diff, running the program, static analysis, a second agent.
5. For every miss, propose one concrete addition to the `Verification plan` that would have caught it, and say what it would cost in effort. Ask whether, at the stakes level the student chose, it is worth adding. Not adding it can be the right answer at hobby level if the student can say why. The student decides; the decision goes in the Decision log.

### Record

Switch to the default branch. Append to `docs/saboteur.md` (create it with a `# Saboteur rounds` heading and one line saying that the defects in this file were planted for practice):

```markdown
## Round N (YYYY-MM-DD)

Caught X of 3. False alarms: Y. Bonus finds: Z.

| Defect | Kind | Result | Found by |
|---|---|---|---|
| D1 | ... | caught / partly / missed | existing test / new test / review / run / second agent / not found |

Changes to the verification plan: <what the student decided, or "none, because ...">
```

Leave the file uncommitted for the student to read and commit.

Then:

- If a bonus find is real, tell the student it belongs in the `AI usage log` as a genuine catch. Planted defects do **not** go there as if they were real: they are practice, and the log must stay honest.
- Ask before deleting the branch `saboteur/round-N` and the key file. Delete the key when the student says yes; an old key blocks the next round.
- Append one line to `docs/cast-log.md` (create it with a `# Cast log` heading if needed): `- YYYY-MM-DD saboteur round N: caught X of 3, <the student's decision about the verification plan>`
