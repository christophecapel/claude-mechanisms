# Least reading load

> Anything a person reads from your system (an email, a brief, a doc, a sheet, a page, a calendar entry) carries the fewest things to read: symbols over words, only what they act on, said once, and the same defaults everywhere.

## The mechanism

Every output a human reads is designed for the least reading load, with one shared set of defaults.

1. **Symbols over words.** Where a symbol is unambiguous (a target, a status dot, a pause), use it instead of a sentence.
2. **One symbol set.** Symbols and status colours are defined once, in the same file as the thresholds they encode, and every output uses them. A symbol never means two things in two places.
3. **Only what they act on, said once.** No action means one symbol, not a zero or a placeholder. No line repeats another section.
4. **Domain rules are children, not siblings.** Rules specific to one domain (design, marketing) live in their own short numbered list, build on this principle and the shared symbols, and never restate them. A new domain list is a new file, not a new system.

Enforce it where plans are reviewed: a plan for anything a person reads cites the domain rules it applies, and the review gate denies a design section that cites none.

## Why this exists

A daily investing brief arrived as plain-text email built from markdown tables, so the reader saw raw pipe characters, prices instead of weights, and "1 alert" with no alert named. Three rounds of feedback on a mock turned it into one aligned line per holding with a target, a coloured dot and the next action. The first attempt to keep that feedback put it in a separate design rule list with its own symbols, and within an hour its "on target" tick contradicted the scorecard meaning of the same tick ("task done"). That is the drift that had already happened across dashboards, each with its own captions and thresholds. The fix was structural: one general principle, one symbol set, and domain lists that inherit from both.

## How to apply

Add to your `CLAUDE.md`:

```
Least reading load: anything a person reads from the system carries the fewest things
to read. Symbols over words, only what they act on, said once, and the same defaults
everywhere. Symbols and colours are defined once, beside the thresholds they encode.
Domain rules (design, marketing) live in their own short numbered lists that build on
this and never restate it; plans cite the domain rules they apply.
```

Back it with a plan-review check that a plan's design section cites at least one domain rule (`HW<letter> #n`), so a new domain list needs no gate change.
