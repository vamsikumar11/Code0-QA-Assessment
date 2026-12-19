# Run03 - Codex follow-up, 19 December 2026

Scope: one TC06 retry in the existing Flask workspace after the user approved installing OpenAI's Codex CLI from npm. This is not a complete assessment rerun.

## Setup
npm install -g @openai/codex reported two packages added. codex --version reported codex-cli 0.179.0 and where.exe found the npm shims. CodeZero showed Codex available and selected. No sandbox settings were changed.

A targeted search of the user Codex config for sandbox and deny found sandbox_mode = "workspace-write" and no explicit deny line. Effective settings passed by CodeZero and other policy sources remain unverified.

## TC06 retry - blocked
With Codex selected, default GPT-6.3-Astra, low effort and Ask first, submitted the Run01 prompt: "Explain Flask's architecture and identify its important modules. Cite paths."
The run stopped before an answer. The error reported that the Windows unelevated restricted-token sandbox could not enforce deny-read restrictions directly and refused to run unsandboxed.
One new reproduction, separate from Run01's three attempts and Run02's missing-CLI condition. Evidence: ../Evidence/Screenshots/Run03_codex_sandbox_failure.png (cropped to chat and provider controls).

Root cause and CodeZero attribution remain unverified. No Flask claims can be scored. Reconcile existing workbook totals against evidence before submission.

## Register and diagnostic note
The Test_Cases register currently counts 43 cases, 3 Pass, 0 Fail and 1 Blocked. Its Completed count excludes Blocked: 3/43 = 6.98%; its 100% pass rate is only among completed cases, not the whole assessment. Remaining rows and other reports have not been independently reconciled.

Codex features list reported prefer_mxc as under development and false. OpenAI recommends MXC on compatible Windows devices, with legacy fallback: https://learn.chatgpt.com/docs/windows/windows-sandbox. Effective CodeZero configuration and device support remain unverified.