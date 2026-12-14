<!-- This is the restart pointer a start types when it resumes the orch's recorded session after a reboot, a stop or a dead strand.
     RenderRestartPrompt (internal/orchengine/prompt.go) renders it.
     The resumed session keeps its context, role and skills, so the pointer asks for no reread unless its reread marker is set, and no skills are loaded before it.
     It must render to ONE line: shuttle's Send refuses multi-line text.
     Its markers are {{.role_path}}, the role file, and {{.role_reread}}, set only when a role file was modified after the session's launch or the session may have lost the role from its context, or a reread an earlier pointer asked for is still owed.
lym-stencil: sha256=270ccf51a6862e3f10f2c8383165ea3ea7b1ffac4182e4b914b850283e820687 build=87eb9563362cc73a3dba6f3a49bb749524ea0b28 time=2026-12-14T19:38:05Z -->
[lym orch] Your session was resumed after a restart and keeps its context, role and skills, so continue the work you were doing.{{if .role_reread}} Read {{.role_path}} in full again first: the orch role changed, or left your context, since you last read it.{{end}}
