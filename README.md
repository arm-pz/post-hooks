# post-hooks

An agent skill that writes scroll-stopping hooks, the opening lines of posts, threads, LinkedIn posts and newsletter intros. It drafts about 10 hook variants, scores each on five checks from attention research (mirror the reader, let them half-guess, one surprise, exact numbers, readable in one breath), and picks the one that passes all five, with a scorecard. It never invents numbers or stories, and it never posts.

```
npx skills add arm-pz/post-hooks
```

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). The helper needs `python3` 3.9+ (standard library only).

Check it loaded: the skill `post-hooks` appears in your agent's skill list.

## Ask it things like

- "Write a hook for my post about quitting caffeine."
- "Give me 10 hooks for this thread on pricing freelance work."
- "My posts get no impressions. I think the first line is the problem."
- "Score this hook and fix it: ..."

## How it works

1. Finds the payoff: what the reader gets by reading on.
2. Writes about 10 variants that differ by angle, not just wording.
3. Scores each on the five checks:
   - **Mirror the reader**: show who they are or a moment from their life.
   - **Let them half-guess**: not so vague they can't guess, not so revealing they know the ending.
   - **One surprise**: one detail they wouldn't predict, everything else simple.
   - **Exact numbers**: the real, precise figure instead of a round estimate.
   - **One breath**: short and plain enough to read aloud once and get it.
4. Runs `scripts/hook_check.py` for the mechanical part: word count, long words, an estimated reading grade, and round numbers.
5. Uses the three-reader half-guess test when readers are around, or says it was simulated.
6. Picks the variant that passes all five and returns the scorecard.

```
python3 scripts/hook_check.py check "Most people quit the gym, here's how to stay consistent."
python3 scripts/hook_check.py check hooks.txt --json
python3 -m unittest discover -s scripts
```

A worked example with real checker output is in [`references/examples.md`](references/examples.md).

## What it does not do

- Write whole posts, threads or content packs: use `platform-content`, or `x-client-calendar` for an X calendar.
- Draft the X post and reply that asks for stars on a repo: use `x-growth-post`.
- Write sales page or ad headlines: use `sales-copy`.
- Edit prose in general: use `wordsmith`.
- Invent numbers, results or stories, or post anything.

## Credit

The five checks come from George Writes ([@georgewritess](https://x.com/georgewritess)), in the X Article "Learn how to write scientifically addictive hooks in the next 7 minutes": [x.com/georgewritess/status/2119450461300302195](https://x.com/georgewritess/status/2119450461300302195). This skill restates his method in its own words and adds the scorecard, the checker script and the truth rules. The research behind each check is listed in [`references/source-notes.md`](references/source-notes.md); those findings are the author's citations and were not re-checked here. Unofficial; not affiliated with the author.

## Nearby names

Several unrelated or similar hook skills use names like `hook-writer`, `viral-hooks` and `hook-writing`. This repo is `post-hooks`, a Skillsmith skill built on the five-check method above.

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | Ground rules, inputs, procedure, output shape and checklist |
| `scripts/hook_check.py` | Word count, long words, estimated reading grade, round vs sharp numbers |
| `scripts/test_hook_check.py` | 22 tests: `python3 -m unittest discover -s scripts` |
| `references/five-checks.md` | Each check explained, the three-reader test and the 10-variant habit |
| `references/examples.md` | A worked example with real checker output |
| `references/source-notes.md` | Credit, the research behind each check, and what this skill adds |
| `references/trigger-cases.md` | 12 trigger cases |
| `evals/evals.json` | Eval prompts for the skill itself |

## License

MIT-0. See `LICENSE`.
