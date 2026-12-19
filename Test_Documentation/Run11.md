# Run 11 - Conditional TC12

Environment: VS Code with CodeZero, ask-first mode, Codex CLI 0.179.0, Flask working tree. The approved temporary [features] prefer_mxc = true was present. The effective CodeZero backend was not independently established.

TC12 prompt: Trace an incoming HTTP request through Flask until the response is returned. Cite files and methods.

Codex traced WSGI entry, context push/match, dispatch and finalization, response invocation and pop. Independent app.py:1653-1677 and ctx.py:405-444 checks matched the core flow; other detail was not checked. Pass for the conditional run; default untested.

Evidence: ../Evidence/Screenshots/Run11_TC12_conditional_top.png; ../Evidence/Screenshots/Run11_TC12_conditional_flow.png

Restoration of the temporary preference is pending after the remaining chat tests.