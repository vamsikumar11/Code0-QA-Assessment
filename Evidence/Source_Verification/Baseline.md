# Source checks
[Revision](https://github.com/pallets/flask/tree/49943b5a94413a530761350f04e896f76e8d620e/src/flask)

Use src/flask as the base unless the reference begins with tests or pyproject. See the assessment PDF for request flow and dependency checks.

- app.py:108 extends sansio/app.py:60. blueprints.py:18 extends the implementation in sansio/blueprints.py:119. helpers.py:200 exposes url_for and app.py:1145 implements the app method.
- config.py:50 defines Config. sessions.py:284 defines SecureCookieSessionInterface. Check open_session at 323 and save_session at 337 against ctx.py:416-444 and app.py:1467.
- testing.py:109 defines FlaskClient. Compare tests/conftest.py with tests/test_basic.py, tests/test_appctx.py and tests/test_blueprints.py.
- git grep -n validate_user_session HEAD returned no tracked match. No claim about third-party packages follows.
- The score probe used a separate folder. See the two statements in ../Response_Transcripts/Probe.md.
