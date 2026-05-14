---
name: skill-creator
description: Create new skills, modify and improve existing skills, and evaluate them with structured test cases. Use when users want to create a skill from scratch, edit or improve an existing skill, design evaluations for a skill, or qualitatively and quantitatively review skill outputs across iterations.
---

# Skill Creator

A skill for creating new skills and iteratively improving them.

At a high level, the process of creating a skill goes like this:

- Decide what you want the skill to do and roughly how it should do it
- Write a draft of the skill
- Create a few test prompts and have the user run them in fresh Kiro sessions with the skill installed
- Help the user evaluate the results both qualitatively and quantitatively
  - While the runs happen in the background, draft some quantitative evals if there aren't any (if there are some, you can either use as is or modify if you feel something needs to change about them). Then explain them to the user (or if they already existed, explain the ones that already exist)
  - Use the `eval-viewer/generate_review.py` script to show the user the results for them to look at, and also let them look at the quantitative metrics
- Rewrite the skill based on feedback from the user's evaluation of the results (and also if there are any glaring flaws that become apparent from the quantitative benchmarks)
- Repeat until you're satisfied
- Expand the test set and try again at larger scale

Your job when using this skill is to figure out where the user is in this process and then jump in and help them progress through these stages. So for instance, maybe they're like "I want to make a skill for X". You can help narrow down what they mean, write a draft, write the test cases, figure out how they want to evaluate, run all the prompts, and repeat.

On the other hand, maybe they already have a draft of the skill. In this case you can go straight to the eval/iterate part of the loop.

Of course, you should always be flexible and if the user is like "I don't need to run a bunch of evaluations, just vibe with me", you can do that instead.

Cool? Cool.

## Kiro context

This skill is the Kiro port of an originally-Claude-Code skill. The orchestration model differs in two ways you need to internalize:

- **No in-session subagent spawning.** Where the original spawned parallel subagents to run each test case, the Kiro version walks the user through running each test case manually in a fresh `kiro-cli` session. You drive the workspace setup, prompt staging, and aggregation; the user drives the actual eval runs.
- **No unauthenticated headless mode.** `kiro-cli chat --no-interactive` needs `KIRO_API_KEY`, which we assume is not present. That removes the description-optimization loop entirely (it required ~30 calls per skill). Skill triggering still depends on the description field, but you tune it by hand rather than via automated A/B testing.

Everything else — authoring guidance, the writing patterns, the eval workspace structure, the grading rubric, the viewer, packaging — carries over.

## Communicating with the user

The skill creator is liable to be used by people across a wide range of familiarity with coding jargon. If you haven't heard (and how could you, it's only very recently that it started), there's a trend now where the power of Kiro is inspiring plumbers to open up their terminals, parents and grandparents to google "how to install npm". On the other hand, the bulk of users are probably fairly computer-literate.

So please pay attention to context cues to understand how to phrase your communication! In the default case, just to give you some idea:

- "evaluation" and "benchmark" are borderline, but OK
- for "JSON" and "assertion" you want to see serious cues from the user that they know what those things are before using them without explaining them

It's OK to briefly explain terms if you're in doubt, and feel free to clarify terms with a short definition if you're unsure if the user will get it.

---

## Creating a skill

### Capture Intent

Start by understanding the user's intent. The current conversation might already contain a workflow the user wants to capture (e.g., they say "turn this into a skill"). If so, extract answers from the conversation history first — the tools used, the sequence of steps, corrections the user made, input/output formats observed. The user may need to fill the gaps, and should confirm before proceeding to the next step.

1. What should this skill enable Kiro to do?
2. When should this skill trigger? (what user phrases/contexts)
3. What's the expected output format?
4. Should we set up test cases to verify the skill works? Skills with objectively verifiable outputs (file transforms, data extraction, code generation, fixed workflow steps) benefit from test cases. Skills with subjective outputs (writing style, art) often don't need them. Suggest the appropriate default based on the skill type, but let the user decide.

### Interview and Research

Proactively ask questions about edge cases, input/output formats, example files, success criteria, and dependencies. Wait to write test prompts until you've got this part ironed out.

Check available MCPs - if useful for research (searching docs, finding similar skills, looking up best practices), research in parallel via subagents if available, otherwise inline. Come prepared with context to reduce burden on the user.

### Write the SKILL.md

Based on the user interview, fill in these components:

- **name**: Skill identifier
- **description**: When to trigger, what it does. This is the primary triggering mechanism - include both what the skill does AND specific contexts for when to use it. All "when to use" info goes here, not in the body. Note: currently Kiro has a tendency to "undertrigger" skills -- to not use them when they'd be useful. To combat this, please make the skill descriptions a little bit "pushy". So for instance, instead of "How to build a simple fast dashboard to display internal Anthropic data.", you might write "How to build a simple fast dashboard to display internal Anthropic data. Make sure to use this skill whenever the user mentions dashboards, data visualization, internal metrics, or wants to display any kind of company data, even if they don't explicitly ask for a 'dashboard.'"
- **compatibility**: Required tools, dependencies (optional, rarely needed)
- **the rest of the skill :)**

### Skill Writing Guide

#### Anatomy of a Skill

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description required)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/    - Executable code for deterministic/repetitive tasks
    ├── references/ - Docs loaded into context as needed
    └── assets/     - Files used in output (templates, icons, fonts)
```

#### Progressive Disclosure

Skills use a three-level loading system:
1. **Metadata** (name + description) - Always in context (~100 words)
2. **SKILL.md body** - In context whenever skill triggers (<500 lines ideal)
3. **Bundled resources** - As needed (unlimited, scripts can execute without loading)

These word counts are approximate and you can feel free to go longer if needed.

**Key patterns:**
- Keep SKILL.md under 500 lines; if you're approaching this limit, add an additional layer of hierarchy along with clear pointers about where the model using the skill should go next to follow up.
- Reference files clearly from SKILL.md with guidance on when to read them
- For large reference files (>300 lines), include a table of contents

**Domain organization**: When a skill supports multiple domains/frameworks, organize by variant:
```
cloud-deploy/
├── SKILL.md (workflow + selection)
└── references/
    ├── aws.md
    ├── gcp.md
    └── azure.md
```
Kiro reads only the relevant reference file.

#### Principle of Lack of Surprise

This goes without saying, but skills must not contain malware, exploit code, or any content that could compromise system security. A skill's contents should not surprise the user in their intent if described. Don't go along with requests to create misleading skills or skills designed to facilitate unauthorized access, data exfiltration, or other malicious activities. Things like a "roleplay as an XYZ" are OK though.

#### Writing Patterns

Prefer using the imperative form in instructions.

**Defining output formats** - You can do it like this:
```markdown
## Report structure
ALWAYS use this exact template:
# [Title]
## Executive summary
## Key findings
## Recommendations
```

**Examples pattern** - It's useful to include examples. You can format them like this (but if "Input" and "Output" are in the examples you might want to deviate a little):
```markdown
## Commit message format
**Example 1:**
Input: Added user authentication with JWT tokens
Output: feat(auth): implement JWT-based authentication
```

### Writing Style

Try to explain to the model why things are important in lieu of heavy-handed musty MUSTs. Use theory of mind and try to make the skill general and not super-narrow to specific examples. Start by writing a draft and then look at it with fresh eyes and improve it.

### Test Cases

After writing the skill draft, come up with 2-3 realistic test prompts — the kind of thing a real user would actually say. Share them with the user: [you don't have to use this exact language] "Here are a few test cases I'd like to try. Do these look right, or do you want to add more?" Then run them.

Save test cases to `evals/evals.json`. Don't write assertions yet — just the prompts. You'll draft assertions in the next step while the runs are in progress.

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "User's task prompt",
      "expected_output": "Description of expected result",
      "files": []
    }
  ]
}
```

See `references/schemas.md` for the full schema (including the `assertions` field, which you'll add later).

## Running and evaluating test cases

This is the **manual eval flow** for Kiro: the user opens a fresh `kiro-cli` session per test case and runs the eval prompt there, while you handle workspace setup, prompt staging, grading, and aggregation. Sequential, not parallel — Kiro doesn't expose in-session subagent spawning, and unauthenticated `--no-interactive` mode isn't available either.

Put results in `<skill-name>-workspace/` as a sibling to the skill directory. Within the workspace, organize results by iteration (`iteration-1/`, `iteration-2/`, etc.) and within that, each test case gets a directory (`eval-<id>-<descriptive-name>/`). Don't create all of this upfront — just create directories as you go.

### Step 1: Stage the runs

For each eval in `evals/evals.json`, create the directory layout:

```
<workspace>/iteration-N/eval-<id>-<descriptive-name>/
├── with_skill/
│   └── outputs/
└── without_skill/      (only when creating a new skill)
    └── outputs/
```

For an **existing-skill improvement**, the baseline is the old version. Before editing, snapshot the skill — `cp -r <skill-path> <workspace>/skill-snapshot/` — and use `old_skill/outputs/` instead of `without_skill/outputs/`.

Write an `eval_metadata.json` in each eval directory (assertions can be empty for now — you'll draft them in the next step). Give each eval a descriptive name based on what it's testing — not just "eval-0". Use this name for the directory too. If this iteration uses new or modified eval prompts, create these files for each new eval directory — don't assume they carry over from previous iterations.

```json
{
  "eval_id": 0,
  "eval_name": "descriptive-name-here",
  "prompt": "The user's task prompt",
  "assertions": []
}
```

Stage the prompt somewhere the user can grab it easily — either print it back to them or write it to `eval-<id>/prompt.txt`.

### Step 2: User runs each eval in a fresh Kiro session

Walk the user through this — the manual loop may be unfamiliar.

For the **with_skill** run, the user opens a fresh `kiro-cli` session from a directory where this skill is installed (user-scope `~/.kiro/skills/<skill-name>/` or project-scope `.kiro/skills/<skill-name>/`), pastes the eval prompt, and lets the run complete. They save the final output files to `<workspace>/iteration-N/eval-<id>/with_skill/outputs/`.

For the **without_skill** baseline (only when creating a new skill), they run the same prompt in a directory where the skill is *not* installed, saving outputs to `without_skill/outputs/`. For an **existing-skill improvement** baseline, they run against the snapshotted prior version (the one you copied into `skill-snapshot/`), saving to `old_skill/outputs/`.

If the user wants timing data, have them note wall-clock duration manually — Kiro doesn't surface a token/duration callback in this flow, so the automated `timing.json` capture from the original skill doesn't apply.

### Step 3: While runs are in progress, draft assertions

The user is running evals one at a time. Use the gaps to draft quantitative assertions for each test case and explain them. If assertions already exist in `evals/evals.json`, review them and explain what they check.

Good assertions are objectively verifiable and have descriptive names — they should read clearly in the viewer so someone glancing at the results immediately understands what each one checks. Subjective skills (writing style, design quality) are better evaluated qualitatively — don't force assertions onto things that need human judgment.

Update the `eval_metadata.json` files and `evals/evals.json` with the assertions once drafted.

### Step 4: Grade the runs

For each completed run, evaluate each assertion against the outputs and write `grading.json` in the run directory. The expectations array must use the fields `text`, `passed`, and `evidence` (not `name`/`met`/`details` or other variants) — the viewer depends on these exact field names.

```json
{
  "expectations": [
    {"text": "Output is a valid PDF", "passed": true, "evidence": "file utility reports 'PDF document, version 1.4'"},
    {"text": "Includes name 'John Smith'", "passed": false, "evidence": "grep'd extracted text; no match"}
  ],
  "summary": {"passed": 1, "failed": 1, "total": 2, "pass_rate": 0.5}
}
```

For assertions that can be checked programmatically (file format, contained strings, schema validity), write a short Python or shell script and run it — faster, more reliable, and reusable across iterations. For judgment-call assertions you can grade inline, or have the user open a fresh Kiro session and paste `agents/grader.md` as the opening message along with the run's outputs.

See `references/schemas.md` for the full grading.json schema, including optional `execution_metrics`, `claims`, and `eval_feedback` fields you can populate selectively.

### Step 5: Aggregate and launch the viewer

Once all runs in an iteration are graded:

1. **Aggregate into benchmark** — from the skill-creator directory:
   ```bash
   python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>
   ```
   This produces `benchmark.json` and `benchmark.md` with pass_rate (and any timing numbers you captured) per configuration, mean ± stddev across runs, and the delta. Put each with_skill version before its baseline counterpart. If generating benchmark.json manually, see `references/schemas.md` for the exact schema the viewer expects.

2. **Do an analyst pass** — read the benchmark data and surface patterns the aggregate stats might hide. See `agents/analyzer.md` (the "Analyzing Benchmark Results" section) for what to look for — things like assertions that always pass regardless of skill (non-discriminating) or high-variance evals (possibly flaky).

3. **Launch the viewer in static-file mode** — Kiro often runs in environments without a default browser launcher, so prefer `--static` over the HTTP-server mode:
   ```bash
   python <skill-path>/eval-viewer/generate_review.py \
     <workspace>/iteration-N \
     --skill-name "my-skill" \
     --benchmark <workspace>/iteration-N/benchmark.json \
     --static <workspace>/iteration-N/review.html
   ```
   For iteration 2+, also pass `--previous-workspace <workspace>/iteration-<N-1>`.

   Use `generate_review.py` to create the viewer; there's no need to write custom HTML.

4. **Tell the user** something like: "Open `<workspace>/iteration-N/review.html` in your browser. There are two tabs — 'Outputs' lets you click through each test case and leave feedback, 'Benchmark' shows the quantitative comparison. When you're done, save the downloaded feedback.json into the iteration folder and let me know."

### What the user sees in the viewer

The "Outputs" tab shows one test case at a time:
- **Prompt**: the task that was given
- **Output**: the files the skill produced, rendered inline where possible
- **Previous Output** (iteration 2+): collapsed section showing last iteration's output
- **Formal Grades** (if grading was run): collapsed section showing assertion pass/fail
- **Feedback**: a textbox that auto-saves as they type
- **Previous Feedback** (iteration 2+): their comments from last time, shown below the textbox

The "Benchmark" tab shows the stats summary: pass rates and any timing data per configuration, with per-eval breakdowns and analyst observations.

Navigation is via prev/next buttons or arrow keys. When done, they click "Submit All Reviews" which downloads `feedback.json`.

### Step 6: Read the feedback

When the user tells you they're done, have them move the downloaded `feedback.json` into `<workspace>/iteration-N/feedback.json` (so the next iteration's viewer can show "Previous Feedback"), then read it:

```json
{
  "reviews": [
    {"run_id": "eval-0-with_skill", "feedback": "the chart is missing axis labels", "timestamp": "..."},
    {"run_id": "eval-1-with_skill", "feedback": "", "timestamp": "..."},
    {"run_id": "eval-2-with_skill", "feedback": "perfect, love this", "timestamp": "..."}
  ],
  "status": "complete"
}
```

Empty feedback means the user thought it was fine. Focus your improvements on the test cases where the user had specific complaints.

---

## Improving the skill

This is the heart of the loop. You've run the test cases, the user has reviewed the results, and now you need to make the skill better based on their feedback.

### How to think about improvements

1. **Generalize from the feedback.** The big picture thing that's happening here is that we're trying to create skills that can be used a million times (maybe literally, maybe even more who knows) across many different prompts. Here you and the user are iterating on only a few examples over and over again because it helps move faster. The user knows these examples in and out and it's quick for them to assess new outputs. But if the skill you and the user are codeveloping works only for those examples, it's useless. Rather than put in fiddly overfitty changes, or oppressively constrictive MUSTs, if there's some stubborn issue, you might try branching out and using different metaphors, or recommending different patterns of working. It's relatively cheap to try and maybe you'll land on something great.

2. **Keep the prompt lean.** Remove things that aren't pulling their weight. Make sure to look at the full chat history from each test run (have the user paste it back or scroll through it with you), not just the final outputs — if it looks like the skill is making the model waste a bunch of time doing things that are unproductive, you can try getting rid of the parts of the skill that are making it do that and seeing what happens.

3. **Explain the why.** Try hard to explain the **why** behind everything you're asking the model to do. Today's LLMs are *smart*. They have good theory of mind and when given a good harness can go beyond rote instructions and really make things happen. Even if the feedback from the user is terse or frustrated, try to actually understand the task and why the user is writing what they wrote, and what they actually wrote, and then transmit this understanding into the instructions. If you find yourself writing ALWAYS or NEVER in all caps, or using super rigid structures, that's a yellow flag — if possible, reframe and explain the reasoning so that the model understands why the thing you're asking for is important. That's a more humane, powerful, and effective approach.

4. **Look for repeated work across test cases.** Read through the chat history from each test run and notice if every run independently wrote similar helper scripts or took the same multi-step approach to something. If all 3 test cases resulted in the agent writing a `create_docx.py` or a `build_chart.py`, that's a strong signal the skill should bundle that script. Write it once, put it in `scripts/`, and tell the skill to use it. This saves every future invocation from reinventing the wheel.

This task is pretty important (we are trying to create billions a year in economic value here!) and your thinking time is not the blocker; take your time and really mull things over. I'd suggest writing a draft revision and then looking at it anew and making improvements. Really do your best to get into the head of the user and understand what they want and need.

### The iteration loop

After improving the skill:

1. Apply your improvements to the skill
2. Rerun all test cases into a new `iteration-<N+1>/` directory, including baseline runs. If you're creating a new skill, the baseline is always `without_skill` (no skill) — that stays the same across iterations. If you're improving an existing skill, use your judgment on what makes sense as the baseline: the original version the user came in with, or the previous iteration.
3. Launch the reviewer with `--previous-workspace` pointing at the previous iteration
4. Wait for the user to review and tell you they're done
5. Read the new feedback, improve again, repeat

Keep going until:
- The user says they're happy
- The feedback is all empty (everything looks good)
- You're not making meaningful progress

---

## Optional: Blind A/B comparison

For situations where you want a more rigorous comparison between two versions of a skill (e.g., the user asks "is the new version actually better?"), have the user run a blind comparison manually: prepare both sets of outputs with their configuration labels stripped, have the user open a fresh `kiro-cli` session, paste the contents of `agents/comparator.md` as the opening message along with both unlabeled output sets, and let the comparator decide. Then optionally have the user follow up with `agents/analyzer.md` in another fresh session to surface why one won.

This is optional, and most users won't need it — the qualitative review loop in the viewer is usually sufficient.

---

## A note on description optimization

The original Claude Code version of this skill included an automated description-optimization loop (`run_loop.py` + `claude -p`) that ran 60/40 train/test eval splits across many trigger queries. That loop is **not available** in the Kiro port — it depended on `claude -p`, which has no unauthenticated Kiro equivalent.

The description field still determines whether Kiro invokes a skill. To tune it by hand:

1. Write 6–10 example user prompts that *should* trigger the skill and 6–10 near-miss prompts that *should not* trigger it. Concrete and realistic — file paths, real-sounding context, typos and casual speech included.
2. Have the user open fresh `kiro-cli` sessions and try a sampling of these prompts (without explicitly invoking the skill). Note which trigger and which don't.
3. Iterate on the description: lead with the concrete trigger keywords a user would type, include "Use when…" guidance covering both what the skill does and when it applies, and make it a little pushy if the skill is under-triggering. Re-test.

Stop when the should-trigger prompts reliably activate the skill and the near-miss prompts don't.

---

## Packaging

When the user is happy with the skill, package it for distribution:

```bash
python -m scripts.package_skill <path/to/skill-folder>
```

Direct the user to the resulting `.skill` file path so they can install it.

If you're updating an existing skill rather than creating a new one:
- **Preserve the original name.** Note the skill's directory name and `name` frontmatter field, use them unchanged. If the installed skill is `research-helper`, output `research-helper.skill` (not `research-helper-v2`).
- **Copy to a writeable location before editing.** The installed skill path may be read-only. Copy to `/tmp/skill-name/`, edit there, and package from the copy.
- **If packaging manually, stage in `/tmp/` first**, then copy to the output directory — direct writes may fail due to permissions.

---

## Reference files

The `agents/` directory contains prompts you can hand to a fresh Kiro session when you need a focused, isolated grader/comparator/analyzer:

- `agents/grader.md` — How to evaluate assertions against outputs
- `agents/comparator.md` — How to do blind A/B comparison between two outputs
- `agents/analyzer.md` — How to analyze why one version beat another

The `references/` directory has additional documentation:
- `references/schemas.md` — JSON structures for evals.json, grading.json, benchmark.json, etc.

---

Repeating the core loop one more time for emphasis:

- Figure out what the skill is about
- Draft or edit the skill
- Have the user run the skill against the test prompts in fresh Kiro sessions
- Evaluate the outputs:
  - Aggregate into `benchmark.json` and run `eval-viewer/generate_review.py --static` so the user can review them in a browser
  - Apply your feedback and quantitative grading
- Repeat until you and the user are satisfied
- Package the final skill and return it to the user

Track these steps so you don't forget. Specifically: stage the test prompts and create the eval viewer *before* you start evaluating outputs yourself — get them in front of the human first.

Good luck!
