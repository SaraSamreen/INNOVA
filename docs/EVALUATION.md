# Evaluation protocol

[Back to README](../README.md)

This evaluation plan provides a repeatable method for assessing workflow performance, output quality, and usability. It describes the measurement approach; benchmark results will be added after execution.

## What to measure

| Workflow | Procedure | Record | Acceptance check |
| --- | --- | --- | --- |
| Script to avatar video | Use five fixed product briefs; repeat each three times with the same provider/model, voice and avatar | Submission-to-ready time, successful/failed jobs, provider error, billed cost where available | Output plays, narration matches approved script, failures remain visible |
| Video export | Use three redistributable fixtures: landscape with audio, portrait with audio, silent clip; repeat each edit three times | Input duration/resolution/size, edits, export time, output metadata | Trim within an agreed tolerance, visible overlays, correct orientation, expected audio, playable output |
| Market research | Use ten fixed queries covering general, comparison, timing, unknown and empty inputs | Query, timestamp, timeframe, raw returned data, classification, fallback status | Calculations match source data; fixed advice is not presented as measured evidence |
| Draft ownership and chat | Use two isolated test users | Save/reload/delete outcomes, attempted cross-user reads and room joins | Each user accesses only authorized records and conversations |
| Scheduling | Use test/mocked publication first; restart worker before due time | Intended/actual time, timezone, retries, duplicate attempts | No lost or duplicate publication; failure state is visible |
| Payments | Use Stripe test mode and manipulated client requests | Server price validation, confirmation state, ownership checks | Access granted only after verified payment; client cannot choose the authoritative price |

Run provider-backed tests only with authorized accounts and a budget. Publishing to a real social account is a separate explicit test action, not part of an automatic benchmark.

## Fair reporting

- Record commit SHA, date, OS, CPU/RAM, runtime versions, model/provider identifiers and configuration.
- Separate local processing time from provider/network latency where possible.
- Report completed runs / attempted runs and all exclusions. Keep timeouts and failures in the denominator.
- Report median and range for small samples. Use p95 only with enough observations and disclose the sample size.
- Preserve anonymized logs and sample outputs. Never include tokens, private prompts or account data.
- Google Trends interest is a normalized index, not absolute demand, sales, or engagement.
- The analyzer's fixed timing/engagement percentages and fallback trending topics must be marked as heuristics/fallbacks or removed before a credible evaluation.
- Do not report predictive accuracy without a defined ground truth and held-out evaluation.

## Optional usability study

Recruit consenting participants who resemble the intended users. Give everyone the same task and product assets. Compare INNOVA with a defined manual workflow, counterbalance task order, and record completion, time, errors and a short ease-of-use rating. Report participant count and recruitment limitations. An informal small study supports usability observations, not broad claims about marketing effectiveness.

## Results template

Copy one row per attempt into a results file; leave missing measurements empty.

| Commit | Date | Workflow / fixture | Run | Environment / provider | Elapsed seconds | Outcome | Error / fallback | Evidence path |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

Summarize completed runs with sample size, median timing, completion rate, and links to representative outputs. Keep results traceable to the recorded environment and commit.
