## AI Agents for Medical Diagnostics

A lightweight Python project demonstrating specialized LLM-based agents that analyze medical case reports and produce a combined assessment.

### Setup

1. Python 3.10+
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Add your API key in `apikey.env` (e.g., `OPENAI_API_KEY=...`).

### Usage

Run the main entrypoint:
```bash
python Main.py
```

Outputs will be written to the `Results/` directory. This project is for research/education only and not for clinical use.
