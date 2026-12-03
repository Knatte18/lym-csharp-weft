<!-- This is the Claude engine's copy of the background-command engine block:
     how a session on Claude runs a long lym command and learns that it ended.
     A stencil pulls it in after "Run `lym …`" with {{template "engine-background-command"}}.
     internal/stencilstore reads it for the launch's engine.
     It declares no marker.
lym-stencil: sha256=9fb6d932dfdb6f0a934ecc880f0fe4ed1b0d1a374f1838a6dc516b2aed5cdadc build=3e7c123d1d1c5e5246772e0a8c96bc57d81df7c6 time=2026-12-03T15:33:24Z -->
as a **backgrounded** Bash command, never in the foreground, end your turn, and act on the command's completion notification
