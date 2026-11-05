# Development v3.0.45 — AP suspend/resume ownership

Published source: https://github.com/JimGat/CYM/commit/2725d3efe7375fbbc4596081da698a64ca62b16e

Co-developer @birolt29 supplied Package B. His original patch is separately authored; JimGat integration corrections add checked resource ownership, atomic request admission, stale-operation reconciliation and production-boundary tests.

Portal and Rogue running screens expose Suspend AP / Resume AP. Start accepted means queued, not broadcasting. Error/uncertain teardown retains ownership; retry is explicit. Home/Back invalidates resume eligibility. The shared Evil Twin API uses the same lifecycle, but a new on-screen Evil Twin Suspend/Resume button remains deferred.

The attack lifetime reserves shared AP/STA access; Clock and file-server paths reserve before pending startup. HTTP/DNS setup and teardown are checked; DNS has one socket lifetime owner. Late successful starts are reconciled before reservation release rather than merely dropping their UI result. Owned associated deauth work stops on suspend and resumes from captured targets; this is not a global RF-silence control. Package C HAT control and persistence policy are unchanged.

[Copy-paste operator checklist](https://github.com/JimGat/CYM/blob/Jimgat_Dev/docs/testing/ap-suspend-resume-v3.0.45.txt) · [Tests and prerequisites](https://github.com/JimGat/CYM/blob/Jimgat_Dev/tests/README.md)

Final software verification: all nine profiles built, 36 artifacts verified; 63 portable and 13 SDK-native gate entries passed. Broad suite: 765 passed and one explicit private-capture skip. All 40 release standalone invocations passed. Independent parent worker/service/UI gates passed; installed-LVGL AP controls: 440 checks, zero failures, two semantic mutants rejected. These counts overlap and must not be added as unique tests.

The AP owner uses a lazy 4096-byte internal task stack plus context/TCB allocations. Allocation failure refuses admission before radio effects. Static ELF comparison does not prove runtime heap, fragmentation or stack-high-water adequacy.

Author-reported NM phone/scanner observations have no attached logs; they are observations, not independently reviewable exact-final-artifact acceptance or stop-latency measurements. Physical tests were not performed here. Stable v3.0.37 and existing board labels remain unchanged. No flashing occurred. D/E/F/H and Evil Twin running-view redesign are deferred.
