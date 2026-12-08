# Lauki Phones Voice Agent 🎙️📱

Demo Video in below in:
https://lnkd.in/p/d4zWRvJg


## Voice Agent

Lauki Voice Agent is a voice-based AI customer-support assistant for a fictional telecom company. Instead of typing, customers speak their questions and hear answers back. Behind the voice layer, a LangChain agent uses retrieval-augmented generation over company PDFs and a set of tools (plans, account balance, network coverage, plan comparison, upgrade advice and human escalation). A price guardrail and an automated benchmark check that the agent never invents prices. All customer and plan data is simulated.

---

## Getting Started

### Prerequisites

- Python `>= 3.12`
- [LiveKit Cloud](https://livekit.io/) credentials (URL, API Key, API Secret)
- [Groq](https://console.groq.com/keys) API Key

### Installation

```bash
# Install dependencies
uv sync  # or: pip install -e .

# Configure environment
cp .env.example .env
# Edit .env with your LiveKit and Groq credentials

# Activate virtual env
source .venv/bin/activate

# Ingest PDF documents into vector DB
python ingest.py

# Start the voice agent
python -m voice_agent.main console
```


---

## Example Prompts

| Try saying… | What happens |
|---|---|
| *"What plans do you offer?"* | Searches plan docs via RAG |
| *"What's the 5G coverage in Bangalore?"* | Returns network status by region |
| *"I want to speak to a human"* | Creates a support ticket and escalates |

---
Copyright©️ Codebasics Inc. All rights reserved.
