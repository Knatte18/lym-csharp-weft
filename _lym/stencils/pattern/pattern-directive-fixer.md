<!-- This is the RoleFixer directive: the variant internal/pattern.Directive renders for a cold gate fixer,
     which fixes the failures a gate reports and is judged by the gate's re-run.
     internal/pattern.Directive reads this file through stencilstore.Read and strips this banner with stencil.StripLeadingComment.
     It fills the optional pattern_changes marker with the task's declared PATTERN changes.
     A fix of a failing test or lint finding rarely meets a rule the failing check does not already hold,
     so the fixer gets no inlined overview: it reads PATTERN.md when a fix goes beyond the lines a failure names.
     The rendered text is injected as a producer template's optional pattern_directive marker value,
     so it is never itself passed through stencil.Fill again.
     This file declares one marker, the optional pattern_changes, and no other.
lym-stencil: sha256=58a2d82444111bb4e1ba02846e396c00299ea8de4cbc224a0162e1bed54e3e26 build=87eb9563362cc73a3dba6f3a49bb749524ea0b28 time=2026-12-14T19:38:05Z -->

## Constraints — check a fix that goes beyond a failure against these

- The repository's rules are the entries of `PATTERN.md` at its root, each with a background file under pattern/.
{{.pattern_changes}}

- Before a fix that changes more than the lines a failure names, read the entries of `PATTERN.md` and the background files under pattern/ that touch what it changes.
- These constraints are BINDING: a fix that violates one is wrong even if the gate passes after it.
- If a constraint conflicts with anything else in this prompt, the constraint wins — say so in your reply instead of silently picking one.
