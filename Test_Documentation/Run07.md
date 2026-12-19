# Run07 - Conditional TC08

Environment: VS Code with CodeZero, ask-first mode, Codex provider (CLI 0.179.0), Flask working tree. The user-approved temporary [features] prefer_mxc = true was present; the effective CodeZero backend was not independently established.

Input: "What runs from src/flask/__main__.py?" Codex identified the .cli.main import and main() call. Independent inspection of lines 1 and 3 matched. Pass is conditional; the restored/default configuration was not tested for TC08.

Evidence: ../Evidence/Screenshots/Run07_TC08_conditional_response.png. Restore the temporary preference after the chat tests.