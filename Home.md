# 🧠 Tavily MCP Server Wiki

Welcome to the official documentation for the Tavily MCP Server - a specialized API bridge between Tavily Search and Klavis AI systems.

## 📚 Getting Started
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


## 🔍 API Reference

# 📡 API Endpoints

## `POST /search`
**Basic search functionality**

Request Body:
```json
{
  "query": "string",
  "max_results": 5
}

## 🛠 Advanced Usage
{
  "query": "string",
  "filters": {
    "domains": ["arxiv.org"],
    "date_range": {
      "start": "2024-01-01",
      "end": "2024-06-01"
    }
  }
}



---

### Docker Deployment (`Docker-Deployment.md`)
````markdown
# 🐳 Docker Deployment

## Prerequisites
- Docker 20.10+
- Docker Compose 2.0+

## Quick Start
1. Build image:
   ```bash
   docker build -t tavily-mcp .

## 🚀 Deployment
- [Docker Setup](Docker-Deployment)
version: '3.8'
services:
  tavily-mcp:
    image: tavily-mcp
    ports:
      - "8000:8000"
    env_file:
      - .env
    restart: unless-stopped

- [AWS EC2 Guide](AWS-Deployment)
- [Monitoring](Monitoring-and-Logs)

## ❓ Support
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Community Support](Community-Support)