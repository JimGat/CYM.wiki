# Development v3.0.43 — checked HAT TX and PN532 ownership

Published source: https://github.com/JimGat/CYM/commit/0a91e303f56116fb61b5233dd0b91a494a6a493c

Co-developer @birolt29 supplied the PN532 patch/native harness and HAT inhibition design. His original patch is a separately authored commit; JimGat owns integration corrections.

[HAT TX operator guide](HAT-TX-Control) · [PN532 ownership](PN532-Ownership)

Nine profiles rebuilt, 36 package artifacts verified. Maintained gates: 68 passed (365 unittest cases and 38 harness invocations, separate counts). Broader suite: 765 passed, one private-capture skip. All 40 release standalone invocations passed. Native LVGL: 1,985 checks, zero failures. These counts overlap and must not be summed as unique tests.

Boot permits explicit HAT TX starts; runtime inhibition controls CC1101/nRF24/IR/RF433 only. Wi-Fi/BLE/AP/802.15.4 are not silenced. Long-press HAT TX for screenshots on supported boards; short-tap controls inhibition. Failed stop retains resources for checked retry; removing inhibition never automatically resumes cancelled work.

No physical RF/optical silence, stop-latency, runtime memory or input-responsiveness acceptance is claimed. Original NM PN532 no-card detection remains open. Stable v3.0.37 and all existing board classifications are unchanged. No flashing occurred.
