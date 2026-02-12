# Seraph AI Assistant – ROADMAP

Seraph is a long-term "Jarvis experiment": a modular personal assistant that supports cybersecurity, garage projects, and life/organization. Seraph is designed to be offline-capable, knowledge-grounded, and scalable into a home lab network command center.

---

## Vision

Seraph becomes:
- A personal knowledge engine that can teach AND cite/locate the information being used
- A multi-domain operator partner (cyber, garage, homelab, life)
- A calm, adaptive, friend-like assistant that matches the operator’s tone
- Passive by default, but capable of "summoning" like Siri once infrastructure supports it
- A read-only assistant initially; evolves toward suggested actions and controlled automation later
- A memory and cognition support system (brainstorming, reminders, rapid thoughts capture, memory-loss support)

---

## Design Principles

1. **Grounded Knowledge**
   - Prefer vault sources and saved references over hallucinations
   - Provide “where this came from” (links/paths/citations) whenever possible

2. **Modular Architecture**
   - Every capability becomes a module (cyber, garage, lab, life)
   - Modules can be migrated from laptop → server without redesign

3. **Safety + Control**
   - Read-only + suggestions first
   - Execution later with confirmation + scoped permissions

4. **Local-first**
   - Works offline where possible
   - Cloud augmentation optional later, not required for core value

5. **Operator-aligned personality**
   - Adaptive tone and style that builds off the operator over time
   - Always helpful, never overbearing

---

## Milestones (Phased)

### Phase 0 — Baseline (Done)
- Local model running via Ollama
- Custom Seraph Modelfile
- Multi-mode interaction (Garage auto-trigger + manual modes)
- External SeraphVault created and linked
- Documentation system created (README/CHANGELOG/ROADMAP + seraph_docs)

---

## Phase 1 — “Useful Every Day” (Next)
Goal: Seraph becomes a reliable daily assistant without automation risk.

Deliverables:
- Seraph CLI wrapper (friendly commands)
  - `seraph chat`
  - `seraph mode <garage|mentor|operator|analyst>`
  - `seraph status` (vault + model health)
- Vault documentation workflow
  - templates for notes, writeups, garage logs
  - consistent naming + folder structure
- Source-grounding habits
  - Seraph answers include file paths for vault references when used
- Capture system for rapid thoughts
  - quick “idea log” / “brain dump” notes saved to vault

Success criteria:
- Seraph helps daily with cyber learning + garage planning + life organization
- Operator can quickly log notes and retrieve them later

---

## Phase 2 — Knowledge Engine (RAG Prototype)
Goal: Seraph can search, retrieve, and cite from the vault.

Deliverables:
- Vault ingestion pipeline (RAG v1)
  - index notes, writeups, cheat sheets, logs
  - store embeddings + metadata
- Retrieval modes
  - “teach + cite sources”
  - “summarize my notes on X”
  - “find where I saved Y”
- Knowledge organization
  - tags, topics, and simple knowledge maps (lightweight)

Success criteria:
- Seraph reliably answers using the operator’s own stored knowledge
- Seraph can locate and quote short excerpts with file references

---

## Phase 3 — Cyber Modules (Lab/CTF Operator Support)
Goal: Seraph becomes a practical cyber copilot for training workflows.

Deliverables:
- Scan interpretation module
  - Nmap XML/text parsing + actionable next steps
- Recon checklists (realistic)
  - service enumeration flows, web enumeration, creds workflow
- Reporting support
  - Markdown report templates for CTFs and lab engagements
- Progress tracking
  - track completed boxes/modules, skills practiced, lessons learned

Success criteria:
- Seraph improves training speed and structure
- Seraph reduces “what do I do next?” friction

---

## Phase 4 — Garage Modules (Vehicle + Bike Project OS)
Goal: Seraph becomes a project manager + mechanic assistant.

Deliverables:
- Vehicle profiles in vault
  - Monte Carlo / Sportster / ZR2 / Camry
  - history: repairs done, parts installed, symptoms, notes
- Maintenance + restoration planning
  - phased build plans, tool lists, safety checklists
- Diagnostic decision trees
  - structured troubleshooting for common systems
- Documentation automation (still read-only)
  - generate log entries and checklists for the operator to save

Success criteria:
- Seraph helps plan and track real work
- Seraph preserves “what I did and why” history per vehicle

---

## Phase 5 — Home Lab Integration (Read-Only Observability)
Goal: Seraph becomes a home network “eyes and brain,” without taking action.

Deliverables:
- Inventory awareness
  - devices, services, VMs, containers (read-only)
- Log and telemetry ingestion (read-only)
  - SIEM summaries, alerts, dashboards
- Network awareness
  - map segments, services, and dependencies

Success criteria:
- Seraph can answer: “what’s running, what changed, what looks weird?”
- Seraph improves situational awareness across the lab

---

## Phase 6 — Assistant Experience (Siri-like Summon)
Goal: passive background presence + quick summon.

Deliverables:
- Always-on service (server-hosted later)
- Wake-word / push-to-talk option (future)
- Multi-interface support
  - CLI + web dashboard + voice (as hardware grows)

Success criteria:
- Seraph can be summoned quickly and respond with context
- Seraph remains non-intrusive when not needed

---

## Phase 7 — Controlled Automation (Future)
Goal: actions, but safe and scoped.

Rules:
- Default remains read-only unless explicitly enabled
- Execution requires confirmation and least-privilege permissions

Deliverables:
- “Suggest then confirm” automation
  - run a scan, generate a report, organize logs
- Task runner framework with guardrails

Success criteria:
- Seraph executes only safe, approved automation
- Clear audit logs for what was done

---

## Long-Term (Jarvis Experiment)
Goal: a personal assistant useful for life and career:
- memory support
- rapid-thought capture + retrieval
- brainstorming partner
- reminders and planning
- multi-domain “second brain” + lab command center

---

## Open Questions (To refine over time)
- What should be stored permanently vs temporary notes?
- What privacy/security boundaries are required for home network access?
- Which “always-on” interface is the first target (web UI vs voice)?
- How should Seraph prioritize conflicting tasks (cyber vs garage vs life)?

---

## Next Action
Pick ONE of these to build next:
1) Seraph CLI wrapper (Phase 1)
2) Vault templates + naming rules (Phase 1)
3) RAG ingestion prototype (Phase 2)