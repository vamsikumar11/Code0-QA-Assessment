# Run 21 - TC22: consistency across fresh chats

Environment: Flask checkout at 49943b5; CodeZero with Codex, ask-first. The user-approved temporary [features] prefer_mxc=true was present. Backend and causality are unverified; default mode was untested for TC22.

Three fresh chats answered that a non-None preprocessing result skips dispatch. Independent app.py:1049-1051 check agrees. Other details were not fully audited; conditional Pass.

Evidence: see TC22 register row and Run21_TC22_chat1, chat2 and chat3 screenshots.