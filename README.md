# ReconDart: OSINT Cybersecurity Platform

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![React 18+](https://img.shields.io/badge/React-18%2B-61DAFB)](https://react.dev/)

Automated threat intelligence platform with AI-powered analysis and interactive visualization. Scan IPs, domains, emails, and files to map risks using 10+ security APIs and MITRE ATT&CK mappings.


## Features

- Unified scans for IP, domain, email, phone, and file targets
- Interactive attack graphs powered by ReactFlow
- AI-driven recommendations via Google Gemini
- Static file analysis using Mandiant Capa
- PDF report generation (planned)


## Tech Stack

**Frontend:** React, TypeScript

**Backend:** Python, Flask


## Setup

```bash
# Clone and install dependencies
git clone https://github.com/yourusername/ReconDart.git
cd ReconDart
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# Configure environment variables
echo "NUMVERIFY_API_KEY=your_key
VITE_GEMINI_API_KEY=your_gemini_key
VITE_BACKEND_URL=http://localhost:5000" > .env && cp .env FE/.env

# Install frontend dependencies
cd FE && npm install
```

## Usage

```bash
# Start the backend
python src/main.py

# Start the frontend (from /FE)
npm run dev
```
