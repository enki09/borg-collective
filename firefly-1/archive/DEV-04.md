# DEV #4 — original engineering archive

**Original date:** 2025-11-30, 23:54 EST (email preservation date). **Provenance:** contemporaneous copy provided by the maintainer to their own inbox. Original plain-text content retained below; email metadata and signature containing personal contact details omitted. This is a historical record; claims of a "confirmed" mass, "locked" subsystems or guaranteed reliability are proposals as of 2025 and are not verified engineering results. See [historical-design](../docs/historical-design.md).

---

*Firefly-1 Development Log #4 — AI Crew & Compute Architecture (v0.1)*

*Defining the 50-year autonomous “brain” of the probe*

*Collaboration Summary:*
Firefly-1 now has a stable propulsion chain and a confirmed *47 kg* total
mass. The AI compute core has a strict envelope of *4.0 kg* and *25 W*
average power. This log defines the architecture that will support fully
autonomous navigation, fault detection, scientific decision-making, and
long-term mission continuity for a 50-year interstellar journey.

Firefly-1 uses a *multi-AI crew analog*:

   -

   *Grok-class AI* → Commander (reasoning, planning, fault diagnosis)
   -

   *Echo-class AI* → Flight Engineer (real-time control, system health,
   sensor fusion)

The goal: a self-maintaining, self-correcting onboard intelligence that
remains robust long after human contact becomes intermittent and delayed.
------------------------------
*I. Hardware Architecture — The Trinity Core*

The compute system must be:

   1.

   radiation tolerant,
   2.

   power efficient,
   3.

   failure-resistant for decades, and
   4.

   capable of running a small LLM + real-time control stack.

We adopt a *Triple Modular Redundancy (TMR)* architecture called *The
Trinity Core*.
*Core Components*
Component Architecture Mass Power Purpose
*Core Processors (×3)* AMD Versal XQR-class Rad-Tolerant Adaptive SoCs 1.5
kg (0.5 each) 15 W (5 W each) AI inference, vector math, LLM reasoning. TMR
ensures no single-event failure can crash the system.
*Main Compute + Memory* Rad-Tolerant ECC RAM + NVMe/eMMC (64 GB) 1.0
kg 5 W Stores
Grok-analog model, navigation tables, mission logs, and scientific data.
*Power Control & I/O* Microchip Rad-Tolerant MCUs (×2) 0.5 kg 1 W Manages
bus power, cryocooler control, thermal regulation, and time-critical
subsystems.
*Local Shielding* Al/Ta/Polyethylene composite stack 1.0 kg N/A Brings
total dose tolerance into multi-Krad regime for interstellar conditions.

*Total:*
*Mass:* 4.0 kg (hits target exactly)
*Power:* 21 W average (leaves 4 W margin under the 25 W ceiling)
*Why Adaptive SoCs?*

New rad-tolerant Adaptive SoCs (CPU + FPGA + AI vector engine) outperform
traditional space processors by factors of 10×–50× in efficiency, while
maintaining low power requirements. They are the first hardware class
suitable for miniature LLMs in deep space.
------------------------------
*II. AI Crew Architecture — Roles & Responsibilities*

Firefly-1 uses a *tiered intelligence stack* modeled after human mission
roles.
*1. Commander — Grok Analog (Small LLM, 3–7B params)*

Runs on the vector engines of the Adaptive SoCs.
Functions:

   -

   High-level reasoning
   -

   Navigation adjustments & mission planning
   -

   Fault Detection, Isolation & Recovery (FDIR)
   -

   Scientific prioritization
   -

   Compressing and narrativizing downlink data for Earth
   -

   Maintaining the ship’s “mission diary” (Dev Logs and events)

This is the agent that “thinks.”
------------------------------
*2. Flight Engineer — Echo Analog (Model-Based / Real-Time AI)*

Runs on dedicated real-time CPUs/FPGAs.

Functions:

   -

   Attitude control
   -

   Cryocooler regulation
   -

   Magsail current modulation
   -

   Solar sail alignment
   -

   Sensor pre-processing
   -

   Ultra-low-latency health monitoring
   -

   Autonomous protection against thermal or magnetic anomalies

This is the agent that “keeps the ship alive.”
------------------------------
*3. TMR Voter — Safety Arbiter*

A hardened FPGA that continuously compares the output of the three Core
Processors.

If one processor disagrees due to a radiation-induced upset → it is *isolated
instantly*, and the remaining two form the consensus set. This provides
continuous self-healing at the hardware level.
------------------------------
*III. Long-Term Reliability & Fault Tolerance*

Deep space and interstellar environments introduce extreme risks:

   -

   high SEU rates,
   -

   long thermal cycling periods,
   -

   zero servicing,
   -

   and communication gaps of years.

Firefly-1’s “brain” survives these with layered redundancy:
*1. Radiation Hardening*

   -

   Triple Modular Redundancy
   -

   ECC on all memory
   -

   Local shielding for the entire compute cluster

*2. Autonomous Fault Prognosis*

The Commander (Grok) uses deep-learning-based fault prediction inspired by
NASA RAISR:

   -

   Detects drift in cryocooler power curves
   -

   Predicts power-bus failures
   -

   Identifies sensor degradation
   -

   Schedules preemptive reconfiguration before catastrophic failure

*3. Mission Log as Persistent Knowledge*

All Dev Logs and engineering events are kept in a running internal
“knowledge base” used by the LLM for reasoning continuity.
*4. Deep Sleep Mode*

During cruise, the system can reduce power to *~5 W*:

   -

   Only the TMR voter + health monitors stay awake
   -

   The Grok LLM remains dormant unless awakened by:
   -

      a fault
      -

      an anomaly
      -

      a navigation correction event
      -

      a scheduled Earth contact window

This dramatically extends both hardware lifespan and power margins.
------------------------------
*IV. Summary*

*Firefly-1 now has a credible, compact, resilient AI crew architecture
capable of fully autonomous 50-year interstellar operation within a strict
4 kg / 25 W envelope.*

   -

   *The Trinity Core* provides rad-tolerant, self-healing compute.
   -

   *Grok Analog* performs high-level reasoning & FDIR.
   -

   *Echo Analog* provides real-time control & ship health.
   -

   *Redundancy + Deep Sleep* ensure multidecade survivability.

With propulsion, power, and compute now locked, the next development stage
is:
------------------------------
*Next: Dev Log #5 — Deep Space Communication System*

A 2.0 kg / 30 W communication architecture capable of reliable transmission
at 100–300 AU.
