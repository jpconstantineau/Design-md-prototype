---
name: ui-design-heuristics
description: Use when designing a UI flow, reviewing an interface for usability, or comparing layouts. Diagnose misleading grouping, hard-to-find actions, decision friction, and unclear feedback with Laws of UX and Gestalt heuristics.
---

# UI design heuristics

Use heuristics to make testable design decisions. They predict where to look; they do not prove what users will do. Apply the product's design system and accessibility requirements.

1. **Frame the task.** Identify the user, the outcome, the current state, and the surface where the next decision happens. Inspect the screen, prototype, or design files if available. For each surface, name what the user must find or understand without explanation. Distinguish observed behavior from assumptions.
2. **Choose the lens.** For grouping, hierarchy, or navigation, read [Perceptual grouping](references/perceptual-grouping.md). For choices, inputs, targets, response time, interruption, or prioritization, read [Interaction and decision-making](references/interaction.md). Load both if both failure modes are present. Identify the smallest set of principles that explains each problem; one finding can combine several principles.
3. **Propose a structural fix.** State the cue, the meaning it wrongly implies, and the change that corrects it. Change relationships, ordering, labels, or feedback before changing decoration. For competing layouts, compare them with the same task and content, including a realistic dense state; recommend one for each materially different condition when appropriate. For a new flow, specify the task entry, decision, confirmation, and recovery, not just the initial screen.
4. **Verify the outcome.** Define a task a person can attempt without being told where to click. For each material finding, state the expected observable result. Check relevant narrow and wide layouts, alternate inputs, and empty, loading, error, and interrupted states. Use programmatic structure, reading/focus order, and text cues to communicate relationships independently of color and placement. Mark checks as observed, failed, or not run; a static review is not a user test or an accessibility audit.
5. **Hand off the decision.** For a review, order findings by risk to task completion or recovery, and give location → observed cue → likely user mistake → proposed change → check. For a design, return the recommended structure, meaningful alternatives and tradeoffs, and which assumptions to validate. For both, separate decisions from open questions.

Example: If Inbox, project links, and a program board look like sibling rows, users may infer they are all projects. Put workspace views in their own named group, nest projects under their program, then ask users to find the place to process a capture and to identify which project belongs to the program. Repeat with a long project list and a board with wide columns.
