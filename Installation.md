# 📥 Installation Guide

## System Requirements
- Python 3.10+
- 1GB+ RAM
- 5GB Disk Space

## Step-by-Step Setup

1. **Clone Repository**
   ```bash
   git clone https://github.com/Shiva-Nadiminti/tavily-mcp.git
   cd tavily-mcp
   ```

2. **Create Virtual Environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   venv\Scripts\activate     # Windows
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment**
   ```bash
   cp .env.example .env
   nano .env  # Edit with your Tavily API key
   ```

5. **Start Server**
   ```bash
   uvicorn app.main:app --reload
   ```