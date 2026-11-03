# Development v3.0.44 — Wardrive GPS prompt navigation

Published source: https://github.com/JimGat/CYM/commit/d11dc2ce94c9ba994c6e1cc970724d048058fd50

Co-developer @birolt29 supplied the cached-GPS prompt tracking, timer-first cleanup and Home/Back fix. His retained contribution is separately authored; JimGat integration corrections cover LVGL message-box backdrop ownership, built-in X deletion, safely cancellable deferred OK closure, and Clock-deferred/direct Home navigation.

The cached prompt and wait timer no longer survive navigation over the destination menu. Normal fresh GPS, Use Now, Wait-for-lock and Cancel behavior is preserved in production-callback host tests. No-data message-box orphaning was not reproduced by the contributor: it blocks touch navigation, and its changes are defensive lifetime hardening.

Final software gates: nine profiles built, 36 artifacts verified; maintained 70 entries passed; broader suite 765 passed with one explicit private-capture skip; 40 release standalone invocations passed. Focused installed-LVGL proof: 404 checks, zero failures, with a semantic mutant rejected. Portable cleanup proof: 27 checks and semantic mutation rejection. Counts overlap and are not a unique-test total.

[Copy-paste operator checklist](https://github.com/JimGat/CYM/blob/Jimgat_Dev/docs/testing/wardrive-gps-prompt-v3.0.44.txt) · [Repository tests](https://github.com/JimGat/CYM/blob/Jimgat_Dev/tests/README.md)

Birol reported NM-CYD-C5 hardware success and four builds for his supplied patch. That is contributor evidence, not independent acceptance of these corrected final artifacts. Exact-board hardware, responsiveness and runtime memory remain pending. No flashing occurred. Stable v3.0.37, board statuses, Package C behavior and flasher selection remain unchanged. Package B/D and broader Wardrive acquisition issues are outside this cycle.
