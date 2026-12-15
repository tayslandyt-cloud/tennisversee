# Universal Winning Formula Analyzer

A reusable, evidence-based YouTube channel intelligence system. It learns from a channel's own videos and available analytics to identify repeatable patterns in titles, hooks, storytelling, thumbnails, audience interests, and performance.

## TennisVersee workspace

- **[Open the TennisVersee Title Analyzer](./tennisversee-title-analyzer.html)** — What works, what to avoid, test-next patterns, video evidence, and a quick title checker.
- Channel: [TennisVersee](https://youtube.com/@tennisverseee)
- Channel URL supplied by owner: https://youtube.com/@tennisverseee?si=6MWk0gH9jLp4FGL3
- Handle: @tennisverseee
- Configuration: `channels/tennisversee.yaml`

The analyzer is designed to be niche-agnostic. TennisVersee is the first pilot, not a hard-coded assumption about the engine.

## What it analyzes

1. Title structures and topic framing.
2. Thumbnail words, focal points, expressions, composition, and title-thumbnail complementarity.
3. Opening hooks and their curiosity gaps.
4. Story mechanisms: conflict, mystery, transformation, escalation, and payoff.
5. Channel identity pillars and audience interests.
6. Performance relative to channel baselines and comparable publication ages.

## Evidence rules

- Separate public video statistics from private YouTube Analytics.
- Never invent impressions, CTR, retention, watch time, or subscriber gains.
- Compare like with like: format, video age, topic, and publishing period.
- Views alone do not prove that a title, hook, or thumbnail caused success.
- Label every finding as OBSERVED, HYPOTHESIS, or UNTESTED.
- Require repeated evidence before promoting a pattern to a high-confidence recommendation.
- Keep long-form, Shorts, and livestream analysis separate.

## Planned architecture

- Data ingestion: YouTube/vidIQ-connected sources where authorized.
- Feature extraction: title, transcript, thumbnail, and performance features.
- Analysis: descriptive statistics and interpretable comparisons first.
- Machine learning: TensorFlow experiments only after a sufficient, consistently labeled dataset exists.
- Storage: versioned channel data and a winning-ingredients database.
- Reporting: channel audit, pattern library, pre-production evaluator, and post-upload learning report.

## Repository layout

- `channels/`: channel-specific configuration; keep separate from the universal engine.
- `docs/`: methodology, architecture, and evaluation rules.
- `data/`: documented data schemas and local-only datasets (do not commit private analytics or credentials).
- `analyzer/`: analysis modules.
- `machine-learning/`: feature engineering, model experiments, and validation.
- `reports/`: generated findings and scorecards.

## Current status

The TennisVersee title tab is an initial working dashboard populated with the sample video results supplied in the project conversation. Its current observations are preliminary; it is not yet a validated model or a complete channel audit.