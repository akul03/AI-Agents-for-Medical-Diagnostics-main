# AI Agents for Medical Diagnostics

This repository illustrates how specialized language model agents can be applied to medical diagnostics.  
The system ingests medical case reports, applies structured reasoning through multiple agents, and produces a consolidated diagnostic assessment.  

⚠️ **Disclaimer**: This is a **research and educational project only**. It is not a substitute for professional medical advice or clinical use.

---

## Features
- Modular design with lightweight, domain-specific LLM agents.  
- Automated parsing of medical case reports.  
- Aggregated outputs stored in a dedicated results folder.  
- Easy to extend with new agent workflows or different model providers.  

---

## Installation & Setup

1. **Python Version**  
   Ensure you have **Python 3.10 or higher** installed.

2. **Create Virtual Environment**  
   ```bash
   python -m venv .venv
   # macOS/Linux
   source .venv/bin/activate
   # Windows
   .venv\Scripts\activate
pip install -r requirements.txt
OPENAI_API_KEY=your_api_key_here


AI-Agents-for-Medical-Diagnostics/
│
├── Main.py             # Main entrypoint to run the agents
├── requirements.txt    # Python dependencies
├── apikey.env          # API key storage (not committed to GitHub)
├── Results/            # Directory where outputs are saved
├── data/               # (Optional) Sample input case reports
├── models/             # (Optional) Model weights or configurations
└── README.md           # Project documentation

