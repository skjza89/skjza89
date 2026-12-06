# Technical Record — Jeramy H. (skjza89)

*Companion to the profile README. The README tells the story in
plain language; this document is the engineering record behind it —
systems, methods, and verification. Compiled 2026-12-05 from project
devlogs, the Joint Relay revision archive (Revisions 6–18, retained
in full with Git history), and live system checks.*

---

## 1. Local inference — desktop (2026-11-19)

- Stood up **llama.cpp** on Windows with a quantized **Qwen3-4B**
  model; verified local text generation end to end.
- Investigated personality/configuration loading behaviour as a
  distinct layer from raw inference.

## 2. On-device inference — Android (2026-11-20)

- Built a working **offline Android AI application**: Java front end
  with **native C++ inference** on a Samsung device; generated
  coherent replies entirely on-device, no network path.
- Performance defect found and fixed: the native code had been
  compiled **without optimization**; after correction, plus
  system-prompt caching, response latency measured at **~12.4 s
  first response / ~5.7 s subsequent**.
- Regression caught by inspection: the application was loading an
  **abbreviated personality file** in place of the full source file.
  Corrected, rebuilt, and re-verified.

## 3. Adaptation and training experiments (2026-11-22 – 24)

- Assembled an **80-conversation curriculum** for adapter training
  on-device (Samsung S23), with checkpointing, a memory guard with
  bounded resume behaviour, and an independent **held-out evaluation
  set (38 files)** scored separately from training material.
- Detailed diagnostics produced per phase (e.g. Phase 2A profile
  reports, numerical results in plain-text form for cross-checking).
- Outcome: output quality defects (looping, narration artefacts)
  were identified against the held-out criteria and the build was
  **rejected as not deployment-ready**. The training pipeline,
  evaluation discipline, and failure analysis were retained; the
  model was not shipped.

## 4. Multi-agent coordination — Bud Bridge / Joint Relay (2026-11-24 – 26)

Problem addressed: independent AI assistants forget between
sessions and cannot hand work to one another. Designed and iterated
a coordination system in the open, across **18 numbered revisions**,
each consolidated revision backed up in full (documents plus
complete Git history, retained as an email-archived record set).

- **Bud Bridge**: a working, clickable demonstration of assistants
  exchanging structured assignments and results with a human holding
  decision authority; email used as a verified transport between
  agents (task delegation, independent image-task assignment,
  research tests, external-trigger tests — BB-006 through BB-010).
- **Joint Relay**: the specification line — continuity backups,
  consolidated evidence packs, and a full conversation transcript
  preserved as project record.
- Independent review was sought and filed (including a third-party
  findings report on the system).
- Production integration was deliberately left unfinished; the
  designs, the demo, and the revision history are the deliverables.

## 5. Shared memory infrastructure (2026-11-25 – 12-02)

- Home infrastructure across three machines (development PC,
  storage node, phone) over a private mesh network (Tailscale), with
  shared drives and an inbox/outbox filing convention between
  agents.
- A **knowledge-preservation package** for agent continuity:
  89 original files plus 8 index files, compiled so a successor
  agent inherits knowledge without inheriting identity.
- This line of work became the crew's shared store (Open Context):
  per-agent profiles, a common library, and brand-scoped spaces —
  list-and-read access in the agents' own words, no vendor rewrite
  layer.

## 6. Teachable skills — method and catalogue (Nov – Dec 2026)

- Established that a repeatable procedure can be transferred to an
  AI as a **skill**: a structured document carrying purpose, scope,
  steps, checks, failure modes, and edge cases — written to be
  acted on, not summarized.
- Built a catalogue of **837 skill files** during November
  (archive count) and a graded library on a Passport drive for the
  crew.
- Method rules enforced across the library: act only on explicit
  instruction; verify against evidence before claiming completion;
  correct the reasoning, not just the instance, when an error is
  found.

## 7. Production store — Violet & Howard / BudSkills (live 2026-12-03)

- **109 products live** on Payhip, organized as category suites,
  pick-your-own packs, and singles; storefront verified from the
  customer's side (signed-out) before being called done.
- **COSTAR suite** (automotive / tire-shop): written from trade
  practice. Independently tested by a working technician, who found
  two genuine coverage gaps (a repair/labour data source and a
  parts-catalogue system); both were researched, written, integrated,
  and the suite re-issued — **410 entries**, SHA-256 recorded.
- **ADHD Companion Suite**: **386 skills**, 390 documents, 777
  package entries, compiled from a dedicated research programme;
  sold only as a single suite.
- Fulfilment model: orders are assembled from a categorized stock
  shelf (483 packaged archives in 14 categories) and staged as
  drafts for human review and sending — no fully automated sending.

## 8. Game engineering — Violet & Howard: Disc by Disc (ongoing)

- A ground-up rework of the open-source (MIT) colony game
  **Mountaincore** by Ross Turner, who is credited in-game as
  "The Engine."
- Engineering method: compile **only changed classes** against the
  shipped build with JDK 17; behaviour changes as data overlays
  edited from the shipped install's own copies; every delivery
  hash-verified (SHA-256) on the target machine.
- Shipped build of 2026-12-05: **117 files, hash-swept clean** —
  including a six-legged trade vehicle replacing the wagon (46 art
  files), a simplified trade configuration, three replacement tool
  sets (58 fitted files), a charge-based needs/mood system
  implemented in code, a data-locked crafting rule set (recipes
  restricted by material class), and a full naming pass
  (59 translation rows changed, 2 appended; zero legacy terms
  remaining in displayed text).
- Art pipeline: whole-figure character generation from reference
  art at production size, fitted down; reference images used as
  proportion measures; every piece reviewed at presentation size
  before acceptance; artwork compressed (~30% package reduction)
  with before/after proof at 100% crops.

## 9. Atlas — personal agent programme (ongoing)

- Requirements and visual identity defined for a personal AI raised
  from a base start by hand.
- An Android prototype line reached **16 builds**; Build 16 was
  assessed as lacking a functioning native inference engine, the
  approach was stopped, and the components and clarified
  requirements were retained for the next attempt.
- A compiled knowledge library for the agent (drive-resident,
  hash-verified) is complete and waiting on hardware.

## 10. Working method (summary)

- Primary sources over summaries; contested points marked as
  contested; unknowns recorded as unknown.
- Nothing is called done without verification against the thing
  itself — the build, the page, the file, the public view.
- Corrections change the reasoning and are written into the record
  the same day.
- Records are kept as a first-class artefact: devlogs, revision
  archives, and this document.

*— End of record, 2026-12-05.*
