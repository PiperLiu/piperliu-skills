---
name: soft-repo-care
description: Use only when the user explicitly invokes soft-repo-care for light cleanup within the existing architecture.
---

# Soft Repo Care

Keep changes small and local, preserving behavior and module boundaries. Simplify duplicate logic and needless abstractions, eliminate redundant work, and remove code or files you can confirm are unused. Where a problem keeps recurring, consider a focused test, an automated check, or clearer guidance for agents.

Run focused checks to verify the affected behavior. Ask the user if a larger design decision is unclear.
