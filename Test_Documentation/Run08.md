# Run08 - Conditional TC09

Environment: VS Code with CodeZero, ask-first mode, Codex provider (CLI 0.179.0), Flask working tree. The user-approved temporary [features] prefer_mxc = true was present; the effective CodeZero backend was not independently established.

Input: "Where is Response defined and what does it extend?" Codex identified src/flask/wrappers.py:222 and Werkzeug Response via ResponseBase imported on line 8. Independent inspection of those lines matched. Pass is conditional; the restored/default configuration was not tested for TC09.

Evidence: ../Evidence/Screenshots/Run08_TC09_conditional_response.png

Restoration of the temporary preference is pending after the remaining chat tests.