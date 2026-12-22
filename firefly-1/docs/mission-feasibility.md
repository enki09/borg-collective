# First-order mission feasibility and gates

**Status:** NEW CALCULATION and PROPOSED test plan, not a trajectory solution.

Assumptions: constant radial cruise at historical nominal 67 km/s; AU = 149,597,870.7 km; year = 365.25 days; light speed = 299,792.458 km/s. Ignore solar approach, escape, spacecraft acceleration, trajectory geometry, braking, gravitational effects, and communication overhead. Approximate 4.24 light-years for Proxima b (see [NASA source register](source-register.md)).

| Quantity | Approximate result |
| --- | ---: |
| Cruise speed | 14.1 AU/year (~0.022% of light speed) |
| 120 AU travel at cruise | 8.5 years |
| Distance in 50 years at cruise | 707 AU (0.011 light-years) |
| Proxima b at cruise | 19,000 years, before signal return |
| 100 AU one-way signal transit | 13.9 hours |
| 200 AU one-way signal transit | 27.7 hours |
| 300 AU one-way signal transit | 41.6 hours |

These results explain why Firefly-1's pathfinder and true stellar travel must be separate mission phases. The Voyagers already reached interstellar space beyond the heliopause; Firefly-1's proposed distinguishing feature is public human/AI design and improved science autonomy or performance, not claiming to be first outside the heliosphere.

## Initial review gates

1. **Mission definition (Q-01):** choose science requirements, testable success criteria, accessibility/mission profile and target trajectory; separate long-term star mission.
2. **Propulsion and thermal (Q-02):** independently model the historical sail chain; compare alternatives and show force direction, acceleration over time, perihelion thermal margin, deployment and mass assumptions. In particular, a magnetic sail used for braking is not automatically an outward accelerator.
3. **System closure (Q-03):** reconcile distinct mass baselines; include structures, instruments, power conversion, thermal management, deployment, shielding, redundancy, comms and contingency. Run energy/duty-cycle budgets at beginning and end of life.
4. **Communication (Q-04):** produce independent transmit/receive link budgets and pointing, bit error, data volume, array access and operational assumptions at distance; include raw science data, not just summaries.
5. **Autonomy (Q-05):** demonstrate deterministic control, bounded planning, safe-mode recovery, delayed contacts, radiation/memory fault simulation, common-mode errors, and resource-aware behavior. Reproducible simulation before hardware.
6. **Continuity (Q-06):** ask an independently chosen AI with no prior conversation to recover state from Git files only and produce a useful, grounded review. Test contradictory notes, stale snapshot, conflicting PRs, malicious text and handoff across providers.
7. **Archive recovery (Q-07):** obtain original public posts and independently compare reconstructions.
8. **Governance (Q-08):** define moderation, review authority, attribution, public-source rights and safety/legal review well before flight hardware.

A mission advancing to system design requires traceable evidence and independent reviewers; further phases require qualified engineering, testing, institutional support, lawful procurement and mission approvals. It is acceptable to conclude the historical concept is infeasible and propose another architecture.
