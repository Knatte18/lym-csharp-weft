## Goal

```markdown
`OutputScrubber.Scrub` rewrites every free-standing number to 10 significant digits, but it leaves a number that is followed by a sentence-ending full stop as it was, so `drop is 0.123456789012345.` is compared unrounded.

Fix it in `dotnet/src/LymCsharp.Regression/OutputScrubber.cs`. A number glued to a letter or a dot, such as a part of `1.2.3`, stays untouched.

Write a test that fails first, in `dotnet/tests/LymCsharp.Regression.Tests/OutputScrubberTests.cs`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
