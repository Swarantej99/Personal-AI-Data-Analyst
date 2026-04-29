# Personal AI Data Analyst
 
A local, privacy-friendly AI data analyst built with Python, Jupyter, and Ollama. Upload any CSV, ask questions in plain English, and get instant insights — no cloud, no API keys, no data leaving your machine.
 
---
 
## What It Does
 
Most "chat with your data" tools fail because they ask the AI to do math — and AI hallucinates numbers. This project takes a smarter approach:
 
> **Ask the AI to write Python code → execute that code → return the real answer.**
 
This means results are always accurate, reproducible, and explainable.
 
---
 
##  Features
 
-  **Supports CSV, Excel, and JSON** files out of the box
-  **Auto-detects column types** — numeric, categorical, and datetime
-  **Smart prompt suggestions** generated automatically from your data
-  **Deterministic engine** — handles common analyses instantly without LLM
-  **LLM-powered custom queries** via local Ollama (Llama 3.1)
-  **Rich outputs** — tables, charts, and text results
-  **Fully local** — your data never leaves your machine
---
 
##  Tech Stack
 
| Tool | Purpose |
|---|---|
| Python 3.14 | Core language |
| Pandas | Data manipulation |
| Matplotlib | Charts and visualizations |
| NumPy + SciPy | Statistics and anomaly detection |
| Ollama + Llama 3.1 | Local LLM for custom queries |
| Jupyter Notebook | Interactive interface |
 
---
 
##  Project Structure
 
```
ai-data-analyst/
│
├── ai_data_analyst.ipynb   # Main notebook
├── car_price.csv           # Sample dataset
├── requirements.txt        # Dependencies
└── README.md               # You are here
```
 
---
 
##  Getting Started
 
### 1. Clone the repository
 
```bash
git clone https://github.com/your-username/ai-data-analyst.git
cd ai-data-analyst
```
 
### 2. Create a virtual environment
 
```bash
python3 -m venv venv
source venv/bin/activate
```
 
### 3. Install dependencies
 
```bash
pip install -r requirements.txt
```
 
### 4. Install Ollama and pull Llama 3.1
 
```bash
# Install Ollama from https://ollama.com
ollama pull llama3.1
ollama serve
```
 
### 5. Open the notebook
 
```bash
jupyter notebook ai_data_analyst.ipynb
```
 
---
 
##  Example Analyses
 
Here are some things you can ask:
 
**Built-in (no LLM needed):**
- `"Summarize the dataset in 5 bullet points"`
- `"Show summary statistics for numeric columns"`
- `"Show the correlation matrix heatmap for numeric columns"`
- `"Find rows that look like anomalies using z-score > 3"`
**Custom (uses local LLM):**
- `"What is the average price by fuel type?"`
- `"Show a bar chart of average price by manufacturer for top 10 manufacturers"`
- `"Which gear box type has the highest average kilometers driven?"`
- `"Is there a relationship between kilometers driven and price?"`
---
 
##  Sample Dataset
 
The project is demonstrated using a **Car Price dataset** with 4,819 rows and 16 columns including manufacturer, fuel type, production year, kilometers driven, and price.
 
**Key insights found:**
- Diesel cars have the highest average price (~287,792)
- Petrol cars come second (~217,126)
- CNG cars are the most affordable (~122,451)
---
 
##  How It Works
 
```
User Prompt
     │
     ▼
Deterministic Mapper ──── matched? ──→ Run Code → Result
     │
  not matched
     │
     ▼
Ollama LLM (Llama 3.1)
     │
     ▼
Extract Python Code Block
     │
     ▼
Execute Code Safely
     │
     ▼
Return Table / Chart / Text
```
 
---
 
##  Important Notes
 
- The `exec()` function is used to run LLM-generated code. This is safe for **local/personal use only** — do not expose this to untrusted users in a production environment.
- Ollama must be running (`ollama serve`) for custom LLM prompts to work.
- Built-in deterministic prompts work without Ollama.
