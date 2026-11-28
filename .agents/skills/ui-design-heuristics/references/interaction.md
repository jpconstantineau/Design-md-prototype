# Interaction and decision-making

Pick a principle by the user mistake it helps explain. First remove avoidable work, then make necessary choices, state, and recovery visible. Numerical slogans are starting points for investigation, not specifications.

## Finding and choosing

| Principle | Design move and check |
| --- | --- |
| Jakob’s Law | Start with familiar patterns and vocabulary for the audience’s task. If departing from convention, test whether the new pattern is discoverable without training. |
| Hick’s Law | Group meaningful alternatives, expose the decisions needed now, and defer optional complexity. Compare decision time and wrong turns; adding steps may make a familiar task slower. |
| Miller’s Law | Chunk related information and show values people would otherwise have to remember. Verify a user can resume without reconstructing context. The historical 7 ± 2 figure is not a cap on menu items or columns. |
| Fitts’s Law | Size and separate interactive targets for the pointers people use; put frequent controls near the relevant work. Check missed taps, keyboard operation, and accidental activation of neighboring controls. Use applicable accessibility target-size rules, not a number inferred from Fitts’s Law. |
| Serial Position Effect | Give high-value items deliberate positions within a sequence. Preserve meaningful ordering such as chronology or rank; verify users find the important action without guessing. |
| Von Restorff Effect | Reserve strong visual distinction for a truly exceptional action or state. If several elements compete for attention, compare first choices instead of adding louder emphasis. |

## Acting, waiting, and resuming

| Principle | Design move and check |
| --- | --- |
| Doherty Threshold | Show that an action was received, then distinguish pending, success, and failure. Measure feedback latency on a representative device and slow connection. The historical 400 ms example is not a universal budget, and acknowledgment is not completion. |
| Postel’s Law | At the UI boundary, normalize equivalent inputs such as incidental whitespace where safe; explain what was changed and reject ambiguous values. Validate data, permissions, and invariants at the trust boundary. Never silently guess a date or identity. |
| Tesler’s Law | Move repeatable mechanical work into the system using inspectable defaults. Leave consequential choices to the user, with preview or undo where appropriate. Check that the shortcut handles exceptions without hiding the system state. |
| Zeigarnik Effect | Treat interrupted or unfinished work as a cue to support resumption: preserve a draft, show the last confirmed state, and offer a clear next step. Test re-entry after interruption; don't rely on a memory effect or create artificial urgency. |

## Evaluating and prioritizing

| Principle | Design move and check |
| --- | --- |
| Aesthetic–Usability Effect | Separate impressions from outcomes. In addition to perceived ease, measure completion, errors, and recovery; a polished surface can hide an interaction problem. |
| Occam’s Razor | When options meet the same needs, prefer fewer assumptions and interaction rules. Retain distinctions that prevent mistakes, especially permissions, state, and destructive actions. |
| Pareto Principle | Prioritize friction in frequent or consequential tasks using actual usage and failure evidence. Keep rare but serious accessibility, safety, or data-loss cases in scope; don't assume an 80/20 distribution. |
| Parkinson’s Law | Timebox exploration and define the decision it must resolve. Use this as a planning heuristic, not a reason to make users rush or to skip verification. |

The other five of Todaro’s 19 chapters are in [Perceptual grouping](perceptual-grouping.md).

## Optional lenses from the current Laws of UX site

- **Choice Overload, Chunking, Cognitive Load, Working Memory:** When a task feels dense, distinguish too many alternatives from too much remembering. Test grouped choices separately from visible context or resumable drafts.
- **Mental Model, Paradox of the Active User:** When orientation fails, watch how people attempt the real task before reading help. Put task-specific guidance at the decision, not only in documentation.
- **Selective Attention, Cognitive Bias:** When people miss important information, test where they look under realistic conditions. Present comparable options fairly and keep consequences visible.
- **Flow, Goal-Gradient Effect, Peak-End Rule:** When work spans several steps, reduce interruption, show truthful progress when known, and make completion or recovery unambiguous. Don't manufacture urgency or bury failures behind a pleasant ending.

**Sources:** [Joseph Todaro, The Laws of UX: 19 Psychological Design Principles](https://www.youtube.com/watch?v=fYs2Mdyasuc) and [Jon Yablonski, Laws of UX](https://lawsofux.com/). The 19-chapter lineup was checked against the video’s English captions and chapter list; the supplemental concepts are from the site, not attributed to the video. The recommendations and checks are original adaptations.
