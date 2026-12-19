# Run 24 - TC25 context retention

CodeZero/Codex ask-first on Flask 49943b5 with temporary prefer_mxc=true. Default untested; effective backend unverified.

In a fresh chat, TC10, TC08 and TC15 were asked sequentially. The follow-up "Return to the first method. Which exception handler does it call?" named Flask.full_dispatch_request and self.handle_user_exception(ctx, e), citing app.py:1052-1053. This core matched the prior independent source check.

Evidence: ../Evidence/Screenshots/Run24_TC25_followup.png. See the register for conditional status. Restoration completed afterward: removed the 28 appended characters, saved the 3,210-character Unix LF config, and verified CLI prefer_mxc false. VS Code was reloaded; effective backend remains unverified.