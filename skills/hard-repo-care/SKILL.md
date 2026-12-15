---
name: hard-repo-care
description: Use only when the user explicitly invokes hard-repo-care for an architectural review and substantial refactoring backed by tests.
---

# Hard Repo Care

Trace important workflows across the repository. Look for places where module boundaries, dependencies, or data flow cause repeated work, fragile changes, or measurable slowdowns. If the right direction depends on an unresolved product or architecture tradeoff, ask the user first.

Establish how those workflows behave today, adding regression tests where coverage is thin. Refactor across modules when the evidence warrants it, preserve external behavior, and remove obsolete paths. Where useful, reinforce the new boundaries with automated checks or concise guidance for agents.

Run the project's full test suite and build checks, exercise affected workflows end to end, and measure any claimed performance gains against the baseline. Report what improved, what you verified, and any remaining risks.
