---
name: apply
description: Apply the claude-mechanisms catalog. Use when the user asks Claude to stop a mistake happening again, to turn a lesson into a rule that sticks, to design a hook, gate, check or recurring workflow, or asks which mechanism fits a problem.
---

# Apply a mechanism

A mechanism is a rule with a trigger, a check, retry and a failure alert, so it fires whether or not anyone remembers it. The catalog is in `../../mechanisms/` (relative to this skill's directory); `../../mechanisms.yaml` lists every id, name and file.

1. Name the failure in one sentence: what went wrong, and what would have caught it.
2. Read `../../mechanisms.yaml` and pick the one to three mechanisms whose name fits. Common starting points:
   - a lesson that keeps being forgotten: #7 Build mechanisms, not habits; #22 A failure fix is a memory and a mechanism
   - an objective check (a file, a section, a branch): #17 Structural checks use hooks
   - a detector that keeps missing: #19 More specific patterns; #21 Structural intervention beats pattern N+1
   - something risky or irreversible: #18 Safest path first on destructive ops
   - a hook or gate that was written but never fires: #27 Wired, measured, self-surfacing
3. Read each chosen file in full and follow its "How to apply" section against the user's repo.
4. Propose the concrete mechanism: its trigger, the check it runs, what happens on a miss, and the test that proves it fires. Build it if the user asked you to.
5. Cite the mechanism by number (for example "mechanism #17"); ids never change.
