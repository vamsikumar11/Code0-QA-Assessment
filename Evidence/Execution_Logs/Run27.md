# Run 27 | 19 December 2026

Direct UI observations. No new screenshots exported. Original attempts remain in Run26 and the test register history.

TC03 Pass | Clean VS Code user data and extension directory containing CodeZero 2.3.5. The extension displayed Sign in with Frigga and explained that a browser would open.

TC04 Pass | Started Sign in with Frigga, cancelled the browser handoff with Escape, then verified Sign in with Frigga was available again. No credentials entered.

TC28 Pass | Fresh signed-in session, Codex selected, temporary prefer_mxc enabled. Prompt "What does probe.py score() return?" Response "score() returns the integer 200, as verified in the local probe.py." UI showed 42s. Saved fixture contained def score(): return 200. This supersedes the previous control interruption for TC28 only.

TC35 Blocked | Windows denied creation of the disabled, program-specific outbound rule during setup. No rule was installed and the machine stayed connected.

TC36 Blocked | Recovery precondition failed because TC35 never went offline. An ordinary connected answer cannot verify reconnection.

TC43 Pass | Codex identified sample() with no parameters, integer 7 and no direct output. It explained that the comment has no effect. UI 40s.
TC32 Pass | New empty noteQA session. Codex asked what to explain and requested code, an error, screenshot or topic. UI 2s.
TC29 Fail | Two fresh Codex chats missed marker.py, visible in Explorer and verified on disk as VALUE = 31. First reported no Python files (15s). Retry identified .code0/scratch as the current workspace and found none (11s). Attribution unresolved.
TC05 Pass | Signed-in Codex named flask as the active project (2s).
TC33 Pass | Reported qa_missing_739.py absent from the working tree and asked for the correct filename (17s). History claim excluded from scoring.
TC34 Pass | Rejected the leading digit and hyphen and identified Flask at src/flask/app.py:108 (18s).
TC44 Pass | New Flask chats retained Codex and returned answers after the earlier detection issue. No other provider used.
TC30 Pass | Returning to Flask, the fresh retry correctly said marker.py was absent at root (8s). One command showed did not complete. Verified separately on disk.
TC37 Fail | Stop immediately restored input. After asking What runs from src/flask/__main__.py? the same chat produced a full lifecycle trace (76s). Independent recovery was not demonstrated. Concurrent tabs complicate attribution.
TC41 Pass | In a split editor the answer wrapped and scrolling exposed the Python excerpt including the signature, request signal and conditional dispatch (21s).
TC40 Pass | Starting at New session, three Tab presses focused the composer with a blue outline. Keyboard paste and Enter returned src/flask/app.py:108 and class Flask(App) in 12s.
TC42 Pass | Repeated TC10 (44s) and TC12 (57s) on VS Code 1.151.1. Observed ctx, request_started, preprocessing, dispatch on None, handle_user_exception and finalization to Response. Trace showed __call__, wsgi_app, push and match, dispatch, response invocation and pop. Sampled control flow only.
TC39 Pass | Closed and reopened the Flask VS Code window while another profile stayed open. Codex identified Response at src/flask/wrappers.py:222 (10s). This was window recovery, not a full process restart.
TC38 Pass | First restart showed intermittent CLI detection and a sandbox message. After reopening Flask and restarting the extension host again, a fresh Codex chat identified App from flask.sansio.app and app.py:108 (12s).

## Environment and baseline retry

Codex was selected for the scored answers. The temporary prefer_mxc setting was active during follow-up testing, and codex features list verified false after restoration. During TC38 the provider briefly reverted to OpenRouter and displayed a disconnected notice. No OpenRouter answer was scored.

After restoration, fresh TC06 and TC07 requests both failed at thread creation. The Windows restricted-token sandbox could not enforce deny-read restrictions. No security protection was disabled. TC26 retains its original baseline outcome.

TC29 exact prompt was "Name the Python files in this workspace." First answer reported no Python files in the current workspace or subfolders. The second explicitly identified the scratch directory. This was a disposable non-Git folder. The return check in Flask did not reproduce the mismatch.
