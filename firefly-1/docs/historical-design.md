# Recovered historical design baseline (not flight specifications)

Source register: [S01–S07](source-register.md). These are historical design targets from 2025 and later recollections, not currently verified values. Figures conflict; preserve rather than reconcile by guessing.

| Topic | Recovered target / concept | Evidence status and issue |
| --- | --- | --- |
| Mission | Beyond heliopause (~120 AU); exceed Voyager speed; 30–50-year operating life; scientific return | S02, RECONSTRUCTED |
| Propulsion candidates | Solar sail, magnetic sail, ion propulsion | S02 |
| Preferred historical chain | Solar sail, then magnetic sail; close solar pass ~0.3 AU; ~25–30 m² Kapton-type sail; 60–80 km/s band, nominal 67 km/s; ~1 km magnetic loop considered at ~3–5 AU | S03/S07; physical feasibility unverified; investigate direction of plasma momentum transfer, mass, deployment and solar thermal constraints |
| Launch | Falcon 9 / Starship mentioned as candidate rides | S07; no bookings or compatibility proof |
| Mass | <50 kg, stretch <20 kg early target; 47 kg later asserted; separate recalled figure ~650 kg | S02/S04/S07; inconsistent configurations; close full as-built mass and uncertainty budget |
| Power | Initial 10–50 W; RTG/AMTEC options; ~32 kg / 130 W Stirling radioisotope concept; elsewhere 100–150 W, ~200 W peak | S02/S07; separate bus power from compute and transmitter; independently validate availability/lifetime; no nuclear hardware procurement |
| Compute | Trinity Core 4 kg / 25 W cap; 21 W nominal, ~5 W sleep proposed; three radiation-tolerant processors, ECC, shielding/TMR | S04 primary; proposed component allocations below, no test evidence |
| Autonomy | Grok-class Commander, Echo-class Flight Engineer, hardened FPGA voting/safety role; persistent onboard mission diary | S04 primary; role names do not imply use of provider's proprietary cloud models |
| Communications | 100–200 AU nominal, 300 AU stretch; #5 proposed 2 kg/30 W | S02/S04/S07; radio/optical trade, antenna/pointing/ground network/link budget not closed |
| Payload | Cameras and science sensors; science downlink prioritized | S02, later mission discussion; instrument selection not done |
| Cost | Recalled early propulsion estimate $2–5M (not a total mission price) | S07; no validated basis; don't use for budgeting |
| Timeframe | Technology horizon 2026–2030 was discussed | S02; aspiration, not a launch schedule |

## Trinity Core: historical component allocation

| Component | Mass | Power |
| --- | ---: | ---: |
| Three adaptive radiation-tolerant SoCs (Versal XQR-class mentioned) | 1.5 kg | 15 W |
| ECC memory and 64 GB storage | 1.0 kg | 5 W |
| Power control/I/O microcontrollers | 0.5 kg | 1 W |
| Local shielding | 1.0 kg | Not assigned |
| Total | 4.0 kg | 21 W |

The totals add arithmetically, but are not measured component specifications or a validated system budget. They do not explicitly close voter/board/thermal integration, ECC overhead, redundant memory, workload, fault independence, duty cycle or margin. A 3–7 billion parameter LLM was suggested; benchmark a small planner on representative hardware rather than assume feasibility. TMR protects against some independent faults, not shared design/model errors, common power faults or all radiation effects. Do not give a generative model unchecked actuator authority.

A candidate modern architecture is a safety-bounded deterministic control loop; separately sandboxed mission planner; rule/constraint validator; independently monitored safe mode; fault-injection and simulation before any hardware. This is a NEW PROPOSAL, not a recovered decision.

## Original collaboration

The initial posts described human + multi-AI design. Grok was credited with naming Firefly-1 in the recovered discussion; ChatGPT/Echo, Claude, and Gemini recur in contemporaneous or retrospective records. Claude was recruited for engineering realism; Gemini supplied a Log #4 draft. Perplexity and local Llama models were part of the broader memory-lab design discussion; exact mission-log authorship and formal roster remain unverified. A proposed FSYNC coordination scheme relayed labeled technical notes through a shared external memory. Nothing here asserts endorsement or partnerships with AI providers.
