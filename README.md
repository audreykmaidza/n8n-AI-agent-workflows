# 🤖 AI Agents Automation Suite (n8n)

A collection of production-ready AI agents built using n8n, designed to automate SEO, sales, marketing, and e-commerce workflows using LLMs like GPT-4o, Claude, and Gemini.


## 🚀 Features

* 🔍 SEO Analysis & Content Optimization Agents
* 🛒 E-commerce Automation (Shopify & WooCommerce)
* 📈 Digital Marketing Campaign Automation
* 💰 Sales Funnel & Lead Processing Agents
* 🧠 Multi-model AI integration (OpenAI, Claude, Gemini)
* 🔄 Workflow chaining and evaluation loops


## 🧱 Tech Stack

* n8n (workflow automation)
* OpenAI / Claude / Gemini APIs
* Web scraping & APIs
* Google Sheets / Webflow integrations


## 🧩 Example Workflows

### 1. SEO Agent

* Analyzes webpage structure
* Cleans HTML
* Generates SEO recommendations
* Scores content quality

### 2. Sales Agent

* Processes leads
* Enriches customer data
* Generates outreach messages

### 3. E-commerce Assistant

* Generates product descriptions
* Tracks pricing trends
* Integrates with Shopify


## ⚙️ Setup Instructions

1. Install n8n:

   ```bash
   npm install -g n8n
   ```

2. Start n8n:

   ```bash
   n8n start
   ```

3. Import workflows:

   * Open n8n UI
   * Click “Import”
   * Upload JSON files from `/workflows`

4. Configure API keys:

   * OpenAI
   * Anthropic (Claude)
   * Google Gemini


## 📊 Architecture Overview

This project uses a modular agent-based architecture:

* Input ingestion (APIs / scraping)
* Preprocessing (code node cleaning HTML)
* LLM reasoning (multi-model agents)
* Validation loops (quality scoring)
* Output publishing (Webflow / Sheets / Slack)


## 🎯 Use Cases

* Automating SEO audits at scale
* Generating high-quality product descriptions
* Building AI-powered marketing pipelines
* Creating autonomous content workflows


## 📌 Future Improvements

* Add RAG (vector database)
* Add memory for agents
* Add UI dashboard
* Convert workflows into API endpoints

## 👤 Author

Audrey K Maidza
AI Automation Engineer | Workflow Architect
