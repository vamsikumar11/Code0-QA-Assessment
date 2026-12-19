# Live observations · 19 December 2026

Direct UI notes. Screenshots remain in the chat only.

## TC02 · Pass
Opened the Flask folder and selected CodeZero, then CodeZero Chat and Open Chat. The Files view reported no connected repositories. Initially the editor described the folder as outside Git. Git independently returned true for rev-parse --is-inside-work-tree at 49943b5. No initialization performed. Investigate startup timing and connection requirements before classifying.

## TC06 · Blocked
Prompt on both attempts

> Explain Flask's architecture and identify its important modules. Cite paths.

1. Codex reported a thread creation failure during Windows sandbox preparation. The message ended with “refusing to run unsandboxed”.
2. The displayed provider changed to OpenRouter Auto (free). Repeating the prompt returned “OpenRouter is not connected.” The message directed the user to CodeZero Settings or CodeZero: Connect OpenRouter.

No Flask claims to score. These are different provider conditions, not repeated reproductions. Connect an authorized provider before retrying. No confirmed defect.

## TC31 · Pass
With the composer showing its placeholder, pressed Enter. The same two prompts remained. No new bubble or visible generation started.

## TC06 · Codex follow-up
Two more fresh CodeZero sessions used the exact prompt above with Codex selected. Both stopped before generating an answer. Including the initial Codex run, 3 of 3 Codex attempts showed the same Windows sandbox failure. Exclude the earlier OpenRouter attempt from this rate.

The error said the unelevated restricted-token sandbox could not enforce deny-read restrictions. The source of the incompatible configuration remains unverified. No sandbox changes were made. Retest with the same prompt and checkout after supported Windows sandbox setup is verified. Record a redacted screenshot showing provider and result. Classification remains Unable to Verify for CodeZero attribution.
