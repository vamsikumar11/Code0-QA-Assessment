# Run06 - Conditional TC07

Environment: VS Code with CodeZero, ask-first mode, Codex provider (CLI 0.179.0), Flask working tree. The user-approved temporary user setting [features] prefer_mxc = true was present for this retry. The effective CodeZero backend was not independently established.

Input: "Which folders hold test apps and templates?" Expected: tests/test_apps and tests/templates. The fresh session returned both, plus blueprint template paths, in 12s with two tools. Explorer independently showed both expected folders.

Baseline remains Blocked: the restored/default attempt failed before answering (Run05). The conditional response does not establish causation.

Evidence: ../Evidence/Screenshots/Run06_TC07_conditional_response.png and Run05.md. Restore the temporary setting after the chat tests.