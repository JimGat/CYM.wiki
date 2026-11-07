# Development v3.0.46 — power persistence and live restoration

Published source: https://github.com/JimGat/CYM/commit/573e2b76fde6545bb109d3b03adb27bc44217b19

Co-developer @birolt29 supplied Package D. The original contribution is separately authored; JimGat integration corrections add validated capture, lifecycle serialization, coherent worker results and expanded regression tests.

Settings -> TX Power Mode offers Normal and Max. Low is reserved, not exposed. Normal restores a validated pre-Max baseline, including on already-active radios through asynchronous owner admission. Requested policy, per-radio applied/deferred/failed status and saved state remain separate. Inactive radios consume the latest policy on startup; busy operations reconcile without performing SDK/NVS work in the UI power callback.

Plain Wi-Fi stop/start preserves the prior baseline; a successful fresh initialization starts a new capture generation. Retirement invalidates applied state, and late obsolete results cannot certify a new controller generation. Getter failures prevent override; partial setter/readback failures are not reported as fully applied.

Legacy Normal/Max migration is explicit. Wrong-type/unreadable/invalid settings are not fresh-install success. A partially failed two-key save can leave downgrade behavior different; no atomic multi-key transaction or rollback guarantee is made. No NVS erase, Low mapping, generic TX-off key or HAT persistence is introduced.

[Operator guide and physical checklist](https://github.com/JimGat/CYM/blob/Jimgat_Dev/docs/operators/power-policy-v3.0.46.md) · [Repository tests](https://github.com/JimGat/CYM/blob/Jimgat_Dev/tests/README.md)

Final software verification: nine profiles built; 36 artifacts verified. Maintained gates: 83 passed (365 unittest cases and 53 harness invocations counted separately); broader suite: 765 passed with one explicit private-capture skip; all 40 release standalone invocations passed. Clean-source portable: 67 gates passed. Popup proof: 3,920 checks across 160 cases. Parent independently reran all seven focused power gates and package verification. Counts overlap and are not additive unique tests.

The internal power worker uses a 4096-byte stack plus TCB; small internal lifecycle allocations and allocator overhead are additional. These remain allocated until reboot. Static fits and host tests do not establish physical heap/DMA minima, fragmentation, stack high-water or responsiveness. SDK configuration/readback is not calibrated radiated power or battery-life evidence. Exact-artifact bench acceptance remains open.

Stable v3.0.37 and all existing board classifications are unchanged. No flashing or RF tests occurred.
