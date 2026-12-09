# Contributing

Thanks for helping improve this skill. The skill is a set of Markdown instructions, so most contributions are edits to text, and the bar for a change is whether it makes the skill's reasoning better in a way a test can show.

## Ground rules

1. **Keep the skill a reasoning skill.** No scripts unless a deterministic step clearly needs one.
2. **Keep `SKILL.md` lean.** Put depth in `references/` and link to it from `SKILL.md`, saying when to read it. Aim for `SKILL.md` under 500 lines.
3. **Keep the boundaries.** This skill plans and frames; it does not profile data, run tests, engineer features, train models, compute validation metrics, build LLM/agent apps, design pipelines or quantify ROI. Hand those off.
4. **Never add fabricated content.** No invented benchmarks, citations, statistics or business results. Teaching numbers must be labelled "illustrative, not real data".
5. **Explain why.** Instructions that give a reason generalise better than bare commands.

## Making a change

1. Edit the files under `data-science-problem-solver/`.
2. Check that the front matter in `SKILL.md` is valid: `name` is lowercase with hyphens, and `description` is at most 1024 characters.
3. Check that every relative link in the Markdown files resolves and that no reference file is orphaned.
4. Add or update a test case under `data-science-problem-solver/evals/<case-name>/` (`prompt.md`, `case.yaml`, and one file per assertion in `graders/`). See `docs/testing.md`.
5. Run the cases with and without your change and compare. A change that is not visible in any test should be justified in the pull request.

## What makes a good test case

- A realistic prompt, written the way a person would type it, with the context a real user would give.
- Assertions about the response itself, each one verifiable and worded to read clearly in a results viewer.
- At least some adversarial cases: a wrong assumption planted in the prompt, a request to fabricate, a problem that needs no model.

## Reporting issues

Please include the prompt, the tier you expected (Clarify-first, Quick Take, Standard or Full), what the skill produced, and what you expected instead.
