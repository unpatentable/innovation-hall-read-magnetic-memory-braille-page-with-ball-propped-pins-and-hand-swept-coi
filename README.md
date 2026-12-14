# Hall-Read Magnetic Memory Braille Page with Ball-Propped Pins and Hand-Swept Coil Shuttle

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Knowledge Commons](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=knowledge-commons)

---

### Why We Invented This Technology
Blind readers suffer here: about 43 million people are blind worldwide and roughly 295 million have moderate-to-severe vision impairment (figures from memory, not checked by search), most in low- and middle-income countries. The main way to read text, maths and diagrams by touch on today's computers and phones is a refreshable braille display, which costs about $500-$4,000 for a single line and around $15,000 for multi-line tactile graphics. Part of the cause is that the dot-actuator technology comes from a few suppliers and the cheaper next-generation mechanisms (latching electromagnetic, electroactive polymer, microfluidic) are being patented by individual firms; small-volume manufacturing also keeps prices high, so patents are not the whole story. If nothing changes, another generation of blind children learns by audio only, which leaves them shut out of spelling, maths notation and STEM diagrams and, later, out of the jobs that depend on them.

### The Innovation
## Abstract
A full-page (25 × 40 cell, 6,000-dot) tactile display in which every dot is a passive pin propped rigidly by one commodity steel ball. The ball layer is treated as a magnetically readable and writable memory plane. A hand-pushed shuttle beneath the sealed floor carries about 80 commodity coils and linear Hall sensors. The Hall sensors clock the shuttle against the ball lattice, read each dot's actual state before writing, and verify it afterwards. Coils energise only for dots that must change. Passive per-dot cost is an estimated one to two cents, there is no motor, and all parts are catalogue items. Nothing has been built or tested; all figures are design calculations.

## Background & Prior Work
Commercial displays put an actuator or latch in every dot or line: piezo bimorph cells (Metec/HyperBraille), Dot Pad/APH Monarch, Orbit Reader and Canute 360. The alternative, passive dots plus a shared travelling writer, is also published:
- **BrailleCursor** (IEEE, 2019): one sliding electromagnet rewrites a row of passive pins.
- **MagnePins** (ACM, 2025): a hand-pushed carriage with electromagnets and hand-swipe erase.
- **US 4,586,904**: bistable magnetically shifted "control balls".
- **US 4,571,190** and **US 8,133,055**: balls as the dots.
- **Tactonom**: electromagnets and stacked metal balls in two chambers.
- **EP 0244793**: a rail-mounted adjusting device.

Ball props and swept electromagnets are therefore not claimed here. These systems write open-loop, as far as the retrieved abstracts show; I did not read the full texts. The differentiator is closed-loop Hall read-back of the passive page itself, used for registration, differential writing, verification and self-calibration.

## Competitive Landscape & Strategic Edge
Incumbents (HumanWare/APH, Dot Inc., Orbit Research, Bristol Braille, Inventivio, Metec) compete on cell actuators. Multi-line devices are priced in the thousands of dollars, far above the cost ceiling implied by low-income markets. Research alternatives cut actuator count but need precise motion stages or accept unverified writes. The blind spot is that the page is treated as an output device rather than as a memory that can be read. Once read-back is cheap (Hall sensors cost cents), three things follow: a variable-speed, skewed, human-powered stroke becomes accurate; loose manufacturing tolerances are calibrated out in firmware; and dropped or scrambled pages self-heal. Precision moves from mechanics into sensing, which protected actuator designs cannot easily match.

## Core Concept
**Inversions.**
- Actuators do not hold dots; a ball in pure compression does.
- The device does not remember the page; the page is the memory and is read magnetically.
- A motor does not supply positioning; the reader's hand does, and Hall sensing supplies the precision.

**Page stack.** The lattice uses common braille spacing: 2.5 mm dot pitch, 6 mm cell pitch, 10 mm line pitch, giving 80 dot columns × 75 dot rows. Dimensions are nominal design values. Bottom to top:
1. **Floor.** 0.3 mm non-magnetic laminate (FR4 or polyester), sealed, with two seat dimples per dot (Ø0.5 mm, about 0.1 mm deep).
2. **Slot layer.** 0.5 mm thick, with one slot per dot, 1.05 × 2.55 mm, at 45° to the sweep axis so it fits the 2.5 mm lattice. Each slot holds one Ø1.0 mm chrome-steel bearing ball (about 4 mg). The ball has two seated positions 1.5 mm apart: A under the pin axis and B parked.
3. **Chamber layer.** About 1.0 mm thick, with a keyhole opening: the slot plus a Ø2.0 mm bore at A.
4. **Guide plate.** 1.2 mm thick, with Ø1.55 mm holes.

Each pin is injection-moulded acetal: Ø1.5 mm shaft, domed top, and a captive Ø1.9 mm bottom flange. The flange underside is a shallow 120° cone with a Ø0.6 mm central flat. With the ball at B, the pin rests on the slot-layer shoulders and its dome is flush. With the ball at A, the flat sits on the ball and the dome stands about 0.5 mm proud. Finger load passes pin → ball → floor in compression, so holding force is limited by material strength, not magnetics, and holding power is zero. All layers are drilled or routed laminates within ordinary PCB-fabrication capability.

**Shuttle.** A bar under the floor rides two rails and is pushed by an edge handle: away from the reader, then back. It carries:
- **Selector coils.** 80 unshielded rod-core inductors or wound steel cores (Ø2 mm pole), in two staggered ranks at 6 mm pitch, one rank per dot column of the cell. They are driven by shift-register low-side drivers with PWM.
- **Read sensors.** Two ranks of linear Hall sensors (SS49E or DRV5055 class), one per column, bracketing the coil ranks. A weak ferrite bias strip gives about 5 mT at the balls.
- **Clock sensors.** Four Hall sensors, a quadrature pair spaced 0.625 mm at each bar end. They read margin clock tracks of fixed steel balls at 2.5 mm pitch.

**Write physics.** Force on a soft-steel sphere is F ≈ (3V/μ0)·B·∇B, with V = 0.52 mm³.
- A pole 0.9 mm below the ball, with about 40 mT pole-face field, gives B·∇B ≈ 0.2 T²/m. That is F ≈ 0.25 mN, about six times ball weight (disc-pole model estimate).
- Coil power is about 55 mW (estimate). The worst case with all 80 coils on is about 4.4 W.
- An energised pole passing along the column track pulls the ball along its slot. The ball's equilibrium follows the pole's projection onto the slot, so it ends at the slot end in the direction of travel.
- The forward stroke therefore sets dots (B→A): the ball wedges under the flange edge and cone and lifts the roughly 5 mg pin. The return stroke clears dots (A→B), and the pin drops under gravity.
- Timing tolerance is about ±0.5 mm, because the ball is carried by the pole, not launched.
- Neighbouring balls are at least 1.4 mm away in 3-D, where force is under about 10 % of peak (estimate). That is below the seat-escape threshold: lateral force must exceed 0.75 × normal force for a 37° seat.

**Hall algorithm.**
1. **Clock.** The sin/cos signals from each quadrature pair give bar position by atan2 interpolation (target ≤0.1 mm). The left/right difference gives skew, and each column's firing position is linearly interpolated between the two.
2. **Read.** A biased ball produces about 1–2 mT at the sensor (dipole estimate). As a sensor crosses a slot, peak timing and amplitude give the state: a peak at y_A on-track means raised; a weaker, displaced peak means parked. Sampling runs in PWM off-time, or known coil stray field is subtracted.
3. **Diff.** Compare the actual state with the target page. Energise only columns whose dot must change, on the appropriate stroke.
4. **Verify.** The trailing Hall rank confirms each transfer. Failures are queued for the next stroke and signalled by a buzzer. Above about 0.3 m/s the firmware also asks for a repeat stroke.
5. **Self-calibrate.** Per-column PWM current is raised until transfers verify without disturbing neighbours. Values are stored to absorb coil, gap and laminate tolerances.

**Alternative-protein synthesis.** Three practices are borrowed.
- **Closed-system magnetic coupling.** Sealed bioreactor impellers are driven through the vessel wall by magnets. Here the ball plane is a sealed chamber actuated and sensed entirely through its floor. No electronics, wiring or lubricant sit in the user-contact zone. An optional replaceable 50–100 µm film over the pins mirrors single-use bioprocess liners.
- **Scaffold seeding.** Balls are poured over the slot layer, and each slot accepts exactly one. The excess is brushed off, and pins are shaker-loaded flange-up into the inverted guide plate. This replaces 12,000 pick-and-place operations.
- **Single-pass texturisation.** Extrusion structures bulk commodity in one pass through a line die instead of growing each cell. The shuttle plays that role for a passive commodity page.

**Optional embodiments.**
- A geared DC motor and belt replace the hand.
- A single Hall rank verifies on the following stroke.
- A magnetic-tipped stylus from above lets a learner set dots manually. A coils-off stroke then digitises the page, making a two-way slate. The risk is that 1.5 mm stylus placement may be too fine for novices, so a guide template is likely needed.

## Physics & Logical Feasibility
- **Rigid support.** The ball is loaded in compression between two flats. The non-rotating pin transmits no traction, so finger shear is taken by the guide hole.
- **Force.** Magnetic force scales with B·∇B, and the 0.9 mm gap is what makes 55 mW coils sufficient. Operating from above, at about 2.4 mm, would need roughly 30 times the power by the same model, so the under-floor shuttle is primary.
- **Speed.** Available acceleration is about 50 m/s² (0.2 mN on 4 mg). The ball tracks the pole with under 1 mm lag at 0.3 m/s.
- **Energy.** A transfer takes about 20 ms × 55 mW ≈ 1 mJ. A worst-case full-page change is about 7 J (estimate), negligible against a single Li-ion cell.
- **Sensing.** The 1–2 mT signal sits on a roughly 8 mT bias. That is tens of millivolts at 1.4 mV/G, resolvable with a 12-bit ADC.

Critical assumptions:
- The device is roughly level in use (seat retention is about 0.75 g laterally).
- Friction of the pin in its hole is below pin weight.
- Laminate registration is within ±0.1 mm.

## Implementation Readiness & Key Constraints
**Roadmap (estimate):**
1. **Months 0–4.** Build a one-cell and then a 3-line × 10-cell coupon. Measure transfer-force margin, Hall signal and crosstalk.
2. **Months 4–10.** Build a full shuttle and a 9-line page. Write firmware for clocking, diff and verify, plus a text-file reader and an HID braille interface to existing screen readers.
3. **Months 10–18.** Build the 25-line page, run drop, dust and humidity tests, and run reading trials with braille users and teachers.
4. **Months 18–24.** Release open hardware files and a pilot batch through PCB fabs and one pin mould.

The budget estimate is $350–450k, within the ceiling. Tooling is one multi-cavity pin mould plus laminate panels.

**Constraints:**
- Pins may stick under dust or humidity.
- The coil-drive window is narrow, with enough force for transfer but under about six times ball weight to protect neighbours.
- Thin slot walls (about 0.27 mm) are fragile.
- The refresh gesture takes roughly 3–5 seconds per page.

## Utility & Purpose
The device targets blind and deafblind readers who currently have no tactile reading device, especially schoolchildren in low-income countries. One device replaces shelves of embossed volumes: textbooks, exam papers and local-language material load from an SD card or phone. Because dots are rigidly propped, they feel like embossed paper and do not yield as magnetically held pins do. A full page preserves the spatial layout that single-line displays destroy: tables, maths, music and indentation. Immediate users are schools for the blind, inclusive-classroom resource rooms, libraries and NGOs distributing learning materials. Workshops with PCB and moulding access could assemble and repair units.

## Potential Applications & Impact
Beyond books, the same page renders coarse tactile graphics by using all 6,000 dots as a raster within the braille lattice, and a uniform 2.5 mm variant suits diagrams. The read-back function supports automated self-test at manufacture, remote diagnostics, and (with the stylus embodiment) two-way worksheets and examinations where a teacher's device reads what a pupil set.

More broadly, a passive mechanical bit-plane written and read through a sealed wall is a general pattern. It could serve tactile signage, tactile maps at transit stops, rugged status panels and educational abacus-style tools. An openly published, verified swept-writer architecture also lowers the barrier for others to pair cheap passive pages with their own writers, moving the field from proprietary cells to interoperable pages.

## Market/Adoption Feasibility (If Applicable)
An estimated bill of materials at pilot volume:
- balls at roughly $0.002 each;
- pins at roughly $0.005 each;
- laminates $15–25;
- 80 coils and about 170 Hall sensors at $0.05–0.30 each;
- microcontroller, battery and housing.

The total is roughly $80–150, against thousands of dollars for multi-line commercial devices. Every process (PCB drilling and routing, injection moulding, bulk ball supply, through-hole assembly) exists in most regions. Compatibility comes from presenting as a standard USB/Bluetooth HID braille display and reading BRF or text files. Barriers are procurement through ministries and NGOs, durability evidence, and user acceptance of a manual refresh stroke.

## Risk & Counterarguments
- **Sticking pins.** A raised pin whose ball has left may stay up until touched, giving a ghost dot that Hall sensing cannot see because it reads balls, not pins. Heavier brass pins or a wiper are mitigations.
- **Shock and tilt.** Drops or steep tilt can unseat balls. Read-back repairs this only on the next stroke.
- **Dry-steel and seat variability.** These may narrow the force window below what calibration can absorb.
- **Stray magnets.** Phone cases and similar magnets could scramble dots.
- **Prior art.** MagnePins already shows hand-pushed electromagnetic writing, so the novelty rests on the Hall read-back architecture, which full-text review may narrow.
- **Regulation.** Requirements are light (consumer electrical and battery safety, small-parts containment for children).
- **Refresh speed.** It is slower than piezo displays.

## Open Questions & Future Research Directions
- What is the measured transfer-force margin and neighbour disturbance across laminate tolerances?
- How reliably can ball state be classified from peak timing versus amplitude at hand speeds, and does one Hall rank suffice?
- How do pins and seats wear over 10⁵–10⁶ cycles?
- What reading speed and comfort do users achieve compared with embossed paper and commercial displays?
- Can the coil double as the bias source, removing the ferrite strip?
- Can sensing the pin flange (a steel insert) close the ghost-dot gap?
- Are polarised drives (uniform bias plus small gradient coils) worth their complexity for lower power?
- How should stylus-input templates be designed?
- Would uniform-pitch graphics pages and multi-page cartridge formats sharing one shuttle be practical?

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is [MagnePins](https://dl.acm.org/doi/10.1145/3746059.3747692) (hand-pushed electromagnet carriage, passive pins), [BrailleCursor](https://ieeexplore.ieee.org/document/8816128/) (single sliding electromagnet) and [US 4,586,904](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4586904) (bistable control balls). The search showed that swept writing and ball elements are published, so the concept was narrowed. What is new relative to these is the combination of:
- Hall sensing of soft-steel prop balls through a sealed floor, with state decoded from peak timing against lattice clock tracks;
- skew-compensated firing for a hand-driven shuttle;
- read-before-write differential bidirectional strokes;
- read-after-write repair and per-column drive self-calibration;
- stylus-set page digitisation.

The search results did not disclose this combination. Full texts were not reviewed.

## References & Prior Art Checks
Found by search:
- [MagnePins, ACM](https://dl.acm.org/doi/10.1145/3746059.3747692)
- [BrailleCursor, IEEE 2019](https://ieeexplore.ieee.org/document/8816128/)
- [US 4,586,904](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4586904)
- [US 4,571,190](https://patents.google.com/patent/US4571190A/en)
- [US 8,133,055](https://patents.google.com/patent/US8133055)
- [EP 0244793 A1](https://patents.google.com/patent/EP0244793A1/en)
- [US 6,776,619](https://patents.google.com/patent/US6776619B1/en)
- [US 11,854,423](https://patents.google.com/patent/US11854423B1/en)
- [Tactonom, BayFOR project page](https://www.bayfor.org/en/projects/projects-with-thematic-filter/tactonom.html)

From recall, without URLs: Canute 360, Orbit Reader 20, Dot Pad/APH Monarch, Metec/HyperBraille piezo cells.

**Prior art searched:**
1. "Tactonom tactile graphics display steel balls magnetic mechanism how the 10,591 dots are set" — used the BayFOR page, US 4,586,904, US 4,571,190 and EP 0244793.
2. "refreshable braille display passive pins steel ball support under pin moved laterally by traveling magnet carriage patent" — used BrailleCursor, US 8,133,055, US 6,776,619 and US 11,854,423.
3. "low-cost full-page braille display manually swept write bar electromagnet selectors Hall sensor position latching pins" — used MagnePins.

Only search summaries were reviewed, not full texts.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/hall-read-magnetic-memory-braille-page-with-ball-propped-pins-and-hand-swept-coil-shuttle)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-hall-read-magnetic-memory-braille-page-with-ball-propped-pins-and-hand-swept-coil-shuttle)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-hall-read-magnetic-memory-braille-page-with-ball-propped-pins-and-hand-swept-coil-shuttle)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Hall-Read-Magnetic-Memory-Braille-Page-with-Ball-Propped-Pins-and-Hand-Swept-Coil-Shuttle.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Hall-Read-Magnetic-Memory-Braille-Page-with-Ball-Propped-Pins-and-Hand.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Hall-Read-Magnetic-Memory-Braille-Page-with-Ball-Propped-Pins-and-Ha.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/Vucvf0qLDe-AfSLrjsuEfimbuzZrfAI9vgNCCMJY-lQ)
- [View Implementation Guide on Arweave](https://arweave.net/pyuDdZbnfSgmN3-5JRo_VjoyGgFp1j9NqeJvrOhPy8A)

**Suggested Citation:**
> Unpatentable.org (2026). *Hall-Read Magnetic Memory Braille Page with Ball-Propped Pins and Hand-Swept Coil Shuttle.* Defensive Publication Series.
> https://unpatentable.org/innovation/hall-read-magnetic-memory-braille-page-with-ball-propped-pins-and-hand-swept-coil-shuttle

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Knowledge Commons",
  "published": "2026-12-13",
  "arweave_main_tx": "Vucvf0qLDe-AfSLrjsuEfimbuzZrfAI9vgNCCMJY-lQ",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "pyuDdZbnfSgmN3-5JRo_VjoyGgFp1j9NqeJvrOhPy8A",
  "value_unlocked": "$23B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
