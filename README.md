# Vision based AI assistant

Unified project for a **vision-grounded personal AI assistant**: plan and execute UI automation with screen understanding, and retain **semantic memory** with decay and curation across sessions.

This repository is the **project home**. Implementation lives in two focused repos:

| Component | Repository | Role |
|-----------|------------|------|
| **SEAF planner** | [Austin-Burn/seaf-planner](https://github.com/Austin-Burn/seaf-planner) | Multi-stage planning, vision parsing, and UI automation execution (Tkinter GUI + CLI) |
| **Memory v2** | [Austin-Burn/memory-lab](https://github.com/Austin-Burn/memory-lab) | Semantic store, decay, memory curator, and dev chat for iterating on memory behavior |

## Architecture

```mermaid
flowchart LR
  User([User])
  Planner[seaf-planner<br/>plan + vision + execute]
  Memory[memory-lab<br/>semantic memory + curator]
  Screen[(Screen / browser)]
  Models[(Local LLMs<br/>e.g. LM Studio)]

  User --> Planner
  User --> Memory
  Planner --> Screen
  Planner --> Models
  Memory --> Models
  Planner -.->|future integration| Memory
```

**Today:** run planner and memory stacks independently while the assistant architecture converges. **Direction:** shared memory injection into planning runs and shared model configuration.

## Clone and setup

```powershell
# Project home (docs only)
git clone https://github.com/Austin-Burn/vision-based-ai-assistant.git

# Planning + vision + execution
git clone https://github.com/Austin-Burn/seaf-planner.git
cd seaf-planner
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .

# Memory lab (semantic memory + dev chat)
git clone https://github.com/Austin-Burn/memory-lab.git
cd ..\memory-lab
pip install -e .
python app.py --stub   # UI at http://127.0.0.1:8765/
```

See each child repo README for run scripts (`run.ps1`, `run-cli.ps1`, model endpoints in `data/models.json`, etc.).

## Related links

- [seaf-planner](https://github.com/Austin-Burn/seaf-planner) — planning pipeline and automation
- [memory-lab](https://github.com/Austin-Burn/memory-lab) — memory v2 experiments and chat UI

## Topics

Repositories are tagged with `vision-based-ai-assistant` and `ai-assistant` for cross-repo discovery.