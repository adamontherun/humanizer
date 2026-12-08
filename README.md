# Humanizer

A portable Markdown skill for editing and drafting natural prose in the author's voice. It focuses on writing quality, reader context, and factual fidelity rather than trying to prove authorship or beat AI detectors.

## Installation

### Skills CLI

Install with the cross-agent skills CLI:

```bash
npx skills add adamontherun/humanizer
```

Update an existing install:

```bash
npx skills update humanizer
```

To install into every supported agent harness:

```bash
npx skills add adamontherun/humanizer --agent '*'
```

To target one configured harness, pass its agent name:

```bash
npx skills add adamontherun/humanizer --agent <agent-name>
```

### Claude Code plugin

Claude Code users can also install Humanizer as a plugin:

```
/plugin marketplace add adamontherun/humanizer
/plugin install humanizer@humanizer
```

The skill is then invoked as `/humanizer:humanizer`.

### Manual

Any agent harness can use the skill directly because the runtime artifact is `SKILL.md`. Install it wherever your harness expects skill directories, or copy `SKILL.md` into an existing skill folder.

For example:

```bash
git clone https://github.com/adamontherun/humanizer.git /path/to/your/skills/humanizer
```

Or, if you already have this repo cloned:

```bash
mkdir -p /path/to/your/skills/humanizer
cp SKILL.md /path/to/your/skills/humanizer/
```

## Usage

Invoke the skill however your agent harness exposes installed skills. Common forms include a slash command or a direct request:

```
/humanizer

[paste your text here]
```

```
Please humanize this text: [your text]
```

### Voice Calibration

To match your personal writing style, provide a sample of your own writing:

```
/humanizer

Here's a sample of my writing for voice matching:
[paste 2-3 paragraphs of your own writing]

Now humanize this text:
[paste AI text to humanize]
```

The skill will analyze your sentence rhythm, word choices, and quirks, then apply them to the rewrite instead of producing generic "clean" output.

## 29 patterns detected

Version 4.1.0 incorporates the November 2026 upstream 4.0.0 skill and retains this fork's custom technical vocabulary and additional patterns. Structural editing comes first; vocabulary and punctuation are weaker signals and depend on the writer and medium.

| # | Pattern |
|---|---|
| 1 | Not X but Y |
| 2 | One-line closers and dramatic fragments |
| 3 | Sayings that sound deep |
| 4 | Staged run-up before the point |
| 5 | Arguing with no one |
| 6 | Forced triads |
| 7 | Repeated sentence openings |
| 8 | Dashes as the universal connector |
| 9 | Stacked qualifiers |
| 10 | Hyphenated pairs everywhere |
| 11 | Passive voice and missing subjects |
| 12 | Overused AI words |
| 13 | Inflated significance |
| 14 | Vague connection or association |
| 15 | Shallow -ing phrases |
| 16 | Sales language |
| 17 | Borrowed authority |
| 18 | Avoiding is, are, and has |
| 19 | Bold as decoration |
| 20 | Decorative headings |
| 21 | Curly quotation marks |
| 22 | Chatbot residue |
| 23 | Knowledge-limit disclaimers and guesses |
| 24 | A heading repeated in the first sentence |
| 25 | Writing about the document instead of its subject |
| 26 | Re-explaining what the reader knows |
| 27 | Synonym cycling |
| 28 | False ranges |
| 29 | Filler phrases |

See [SKILL.md](SKILL.md) for examples, priorities, and the workflow.

## Example

**Before:**
> It's not just about improving performance; it's about delivering a smoother experience. Caching reduced median response time from 8 seconds to 2 seconds. That's the real win.

**After:**
> Caching reduced median response time from 8 seconds to 2 seconds, making the app more responsive.

The rewrite retains the metric without inventing a cause beyond the one given, a customer reaction, or a new measurement.

## Evaluation

See [EVALS.md](EVALS.md) for regression fixtures and a repeatable human-review protocol. The cases are not a claim of measured model performance. Use naturalness, factual fidelity, voice preservation, and appropriate edit size rather than detector scores.

## References

- [Upstream Humanizer](https://github.com/blader/humanizer) (baseline: [`a32f24407364`](https://github.com/blader/humanizer/commit/a32f24407364c74c812b43c15926d638bee1e072))
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [A Systematic Analysis of Linguistic Features in AI-Generated English Text Detection Across Domains and Models (2026)](https://arxiv.org/abs/2606.04177), cited by upstream

## Version History

- **4.2.0 (2026-12-08)** - Adds reply drafting to the comments profile: start from one concrete detail, say when there is nothing worth adding, match the thread's register, and explain what your own product does before disclosing it. Adds draft checks for paste-anywhere replies, repetition across a batch, and over-cutting, plus an opt-in strict mode that turns the dash, quote, vocabulary, and sales-word lists into hard bans with their known false positives. §16 gains seamless, streamline, supercharge, elevate, unlock, leverage, and game changer. These come from a blind evaluation of AI-written Reddit comments, where borrowing style from popular comments on other posts lost to matching the thread being answered, and a disclosure attached to an "If you want X" clause was the most disliked pattern. 29 patterns.

- **4.1.0 (2026-12-03)** - Incorporates upstream 4.0.0 including November 19 informal-text guidance; prioritizes structure, context and naturalness; retains fork-specific coding-agent vocabulary, synonym cycling, false ranges and filler; makes dash rules conditional; strengthens factual fidelity and adds regression fixtures. 29 patterns. Version numbers are local to this fork.

- **2.9.1** - Tightened pattern #7: construction metaphors (load-bearing, scaffolding, hinge, etc.) are cut, not treated as acceptable sparse technical diction. Still 33 patterns.
- **2.9.0** - Extended pattern #7 with coding-agent vocabulary (Claude construction metaphors and shared Claude/Codex dialect). Shortened the skill frontmatter description to routing-only WHAT/WHEN triggers. Still 33 patterns.
- **2.8.2** - Replaced the full before/after example with a first-person Lisbon trip recap. The after now keeps the same topic, perspective, and rough length as the before while removing the AI tells without becoming clipped or slogan-like. No change to the 33 patterns.
- **2.8.1** - Added cross-agent installation docs, optional Claude Code plugin packaging, and a compact secondhand-text false-positive guard. No change to the 33 patterns.
- **2.8.0** - Added style/cadence patterns #31-33 for manufactured punchlines, aphorism formulas, and conversational rhetorical openers; expanded #20 to catch offer-to-continue chatbot closers. 33 patterns total.
- **2.7.0** - Added pattern #30 (diff-anchored writing); made em/en dashes a hard cut rather than "overuse"; expanded #21 to cover speculative gap-filling ("maintains a low profile"). 30 patterns total.
- **2.6.0** - Cleanup pass: consolidated the duplicated workflow sections, gated the personality guidance to content where voice is wanted, removed the model-fingerprinting subsection, and condensed the worked example. No change to the 29 patterns.
- **2.5.1** - Added a passive-voice / subjectless-fragment rule, raising the total to 29 patterns
- **2.5.0** - Added patterns for persuasive framing, signposting, and fragmented headers; expanded negative parallelisms to cover tailing negations; tightened wording around em dash overuse; fixed frontmatter wording to use "filler phrases"
- **2.4.0** - Added voice calibration: match the user's personal writing style from samples
- **2.3.0** - Added pattern #25: hyphenated word pair overuse
- **2.2.0** - Added a final "obviously AI generated" audit + second-pass rewrite prompts
- **2.1.1** - Fixed pattern #18 example (curly quotes vs straight quotes)
- **2.1.0** - Added before/after examples for all 24 patterns
- **2.0.0** - Complete rewrite based on raw Wikipedia article content
- **1.0.0** - Initial release

## License

MIT. Upstream attribution retained.
