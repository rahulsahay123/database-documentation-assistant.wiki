# Database Documentation Assistant - Wiki

<img src="https://raw.githubusercontent.com/rahulsahay123/database-documentation-assistant/main/wiki-images/00-app-overview.png" alt="App Overview" width="700">

 Welcome to the official documentation for the **Database Documentation Assistant** - an AI-powered tool for automated database documentation using Streamlit and Claude AI.

## 📚 Quick Navigation

- **[Installation Guide](Installation-Guide)** - Setup instructions and prerequisites
- **[Configuration Guide](Configuration-Guide)** - Database and API configuration
- **[User Guide](User-Guide)** - How to use each feature
- **[Phase Development](Phase-Development)** - Project evolution through 3 phases
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[API Reference](API-Reference)** - Claude tool definitions and usage

## 🚀 Quick Start

1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Copy and configure: `config.template.py` → `config.py`
4. Run: `streamlit run app.py`

## ✨ Key Features

### 🤖 Agentic AI Chat
Ask questions in natural language - Claude autonomously uses database tools to find answers.

**Try these sample prompts:**
- "What tables are in this database?"
- "Tell me about the DimCustomer table and its columns"
- "Show me all tables related to sales"
- "What are the relationships between DimProduct and FactInternetSales?"
- "List all stored procedures and explain what usp_GetCustomerOrders does"
- "Which tables contain the word 'Product'?"
- "How is DimCustomer connected to other tables?"
- "Analyze the FactInternetSales table structure"

### 📊 Documentation Generation
- **Table Glossary**: Business descriptions for tables and columns
- **ER Diagrams**: Visual schema relationships
- **Stored Procedure Analysis**: Automated SP documentation

### 📈 Data Profiling
Statistical analysis and exploratory data analysis for any column.

## 🏗️ Architecture
```
User Query → Claude AI → Tool Selection → Database Query → Results → AI Response
```

Claude autonomously decides which tools to use based on your question.

## 📖 Learning Path

This project demonstrates beginner-friendly AI development:

1. **Phase 1**: Basic Streamlit + SQL Server connection
2. **Phase 2**: AI Integration (Claude API) for documentation
3. **Phase 3**: Agentic Behavior (Autonomous tool orchestration)

Perfect for learning Streamlit, database integration, and agentic AI patterns.

## 🔗 External Links

- [GitHub Repository](https://github.com/rahulsahay123/database-documentation-assistant)
- [Anthropic Claude Documentation](https://docs.anthropic.com/)
- [Streamlit Documentation](https://docs.streamlit.io/)

## 👤 Author

**Rahul Sahay**
- 💼 [LinkedIn Profile](https://www.linkedin.com/in/rahul-sahay-8573923/)
- 🐙 [GitHub](https://github.com/rahulsahay123)

Built as a learning project to explore agentic AI capabilities with Claude and Streamlit.

## 📝 License

MIT License - Free to use and modify

---

**Need help?** Check the [Troubleshooting](Troubleshooting) page or open an issue on GitHub.