# Seraph AI Assistant

Seraph is a modular, local, offline-capable AI assistant designed to support cybersecurity training, automotive restoration projects, and long-term personal AI experimentation.

Seraph is intended to evolve into a personal "Jarvis-style" assistant that integrates knowledge management, workflow automation, and domain-specific guidance.

---

## Current Version

Seraph v0.1 – Local LLM + Multi-Mode Assistant

---

## Core Capabilities

### Cybersecurity Assistance
- CTF guidance
- Recon workflow support
- Detection analysis
- Reporting assistance
- Learning mentorship

### Garage Assistance
- Vehicle restoration planning
- Tool and procedure guidance
- Mechanical troubleshooting
- Project documentation planning

Supported vehicles currently include:
- 1985 Chevrolet Monte Carlo
- 2005 Harley Davidson Sportster
- 2018 Chevrolet Colorado ZR2
- 2023 Toyota Camry

---

## Architecture Overview

Seraph operates as a layered system:

LLM Runtime → Personality Layer → Operator Interaction → External Memory Vault

### Components

#### Local AI Runtime
- Ollama
- Model: qwen2:1.5b
- Fully offline capable

#### Personality Layer
- Custom Modelfile
- Multi-mode behavior system
- Domain switching rules

#### External Memory Vault
Located at:

~/SeraphVault


Stores:
- Knowledge data
- Logs
- Documentation
- Experiments
- Development history

---

## Operating Modes

Seraph uses a contextual mode system.

---

### Garage Mode
Automatically activates when discussing:

- Vehicle restoration
- Mechanical troubleshooting
- Automotive maintenance

Responsibilities:
- Restoration planning
- Safety-focused procedures
- Tool and workflow recommendations
- Documentation planning

---

### Mentor Mode
Manual activation:

Switch to Mentor Mode


Responsibilities:
- Execution checklists
- Command generation
- Recon workflow guidance
- CTF task assistance

Default cyber mode.

---

### Analyst Mode
Manual activation:

Switch to Operator Mode


Responsibilities:
- Execution checklists
- Command generation
- Recon workflow guidance
- CTF task assistance

Default cyber mode.

---

### Analyst Mode
Manual activation:

Switch to Analyst Mode


Responsibilities:
- Findings summarization
- Threat analysis
- Investigation planning
- Report generation

---

## Usage

### Launch Seraph

ollama run seraph

---

### Switch Modes

Switch to Mentor Mode
Switch to Operator Mode
Switch to Analyst Mode


Garage Mode activates automatically when discussing supported vehicles or mechanical work.

---

### Query Current Mode

What mode are you in?


---

## Safety and Ethical Use

Seraph is designed for:

- Educational cybersecurity
- CTF environments
- Personal vehicle restoration
- Workflow planning

Seraph intentionally avoids assisting with illegal or harmful real-world activities.

---

## Project Directory Structure

### Seraph Code

~/seraph


Contains:
- Modelfile
- Documentation
- Development tracking

---

### Seraph Memory Vault

~/SeraphVault


Contains:
- Knowledge storage
- Logs
- Experiments
- Evolution history

---

## Development Philosophy

Seraph is built using iterative batch development:

- Features are added in cycles
- Usage observations guide improvements
- Personality evolves over time
- Architecture is designed for scalability

---

## Current Limitations

- Small local model may hallucinate minor details
- No automated file logging yet
- No RAG ingestion implemented yet
- No CLI wrapper interface yet

---

## Planned Features

- Vault knowledge ingestion (RAG)
- Command-line Seraph interface
- Automated documentation logging
- Cyber scan interpretation tools
- Garage project tracking
- Voice interface
- Multi-agent orchestration

---

## Author / Operator

fantasm0

---

## Long-Term Vision

Seraph aims to become a fully modular personal AI system capable of:

- Learning from operator workflows
- Managing multi-domain projects
- Integrating with home lab infrastructure
- Acting as a personalized operational assistant