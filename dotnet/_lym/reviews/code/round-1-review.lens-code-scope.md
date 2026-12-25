```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions that ask for them (lens code-scope).

**Decisions**

The decision record alone is the answer key. It has no `Added after Discussion` entries.

- **G1:** round a free-standing number followed by a sentence-ending full stop, in `OutputScrubber.cs`. Built by C1.
- **G2:** a number glued to a letter or a dot, such as a part of `1.2.3`, stays untouched. Built by C1: the lookahead `(?!\w|\.[\w.])` still refuses a letter, digit or underscore, and a dot followed by one of these or by another dot. The existing `version 1.2.3` and `m3/s` rows still assert it.
- **G3:** a test that fails first, in `OutputScrubberTests.cs`. Built by C2. By reading, the row fails on the old pattern: `(?![\w.])` refuses the full match before the final dot and every shorter backtracked match, so the line would come back unchanged. The range is a single commit, so the order in which test and fix were written cannot be seen. I did not run the test.

**Changes**

- **C1:** the new lookahead in `NumberPattern` (`OutputScrubber.cs:60`) traces to G1 and G2.
- **C1a:** the added comment line (`OutputScrubber.cs:59`) is forced by C1, because the existing comment alone no longer explains the dot rule.
- **C2:** the added `[TestCase]` row (`OutputScrubberTests.cs:18`) traces to G3.

No change is without a decision, and no decision is without a change. The diff touches only the two files the board entry names. Leaving a number before two or more dots untouched fits G2's "glued to a letter or a dot", so it is not extra scope.

**Findings**

None.

**Tool calls**

None made. No throwaway repository created.
