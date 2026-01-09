# Installation Guide

Complete setup instructions for the Database Documentation Assistant.

## Prerequisites

### Required Software
- **Python 3.8+** (3.13.9 recommended)
- **Microsoft SQL Server** (Express or higher)
- **ODBC Driver 17 for SQL Server**
- **Git** (for version control)
- **Visual Studio Code** (recommended IDE)

### Required Accounts
- **Anthropic API Key** - Get from [console.anthropic.com](https://console.anthropic.com/)
- **GitHub Account** (optional, for cloning)

## Installation Steps

### 1. Clone the Repository
```bash
git clone https://github.com/rahulsahay123/database-documentation-assistant.git
cd database-documentation-assistant
```

### 2. Create Virtual Environment (Recommended)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

**Dependencies installed:**
- `streamlit==1.40.0` - Web framework
- `pyodbc==5.2.0` - SQL Server connection
- `anthropic==0.42.0` - Claude AI client
- `pandas==2.2.3` - Data manipulation
- `streamlit-mermaid==0.1.0` - ER diagrams
- `python-dotenv==1.0.1` - Environment variables

### 4. Install ODBC Driver (if not installed)

**Windows:**
- Download from [Microsoft ODBC Driver Download](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server)
- Run installer with default settings

**Verify installation:**
```bash
# In Python
import pyodbc
print(pyodbc.drivers())
# Should show: 'ODBC Driver 17 for SQL Server'
```

### 5. Configure Database Connection
```bash
copy config.template.py config.py
```

Edit `config.py` with your details - see [Configuration Guide](Configuration-Guide)

### 6. Test Installation
```bash
streamlit run app.py
```

**Expected result:**
- Browser opens at `http://localhost:8501`
- Streamlit app loads with 7 tabs
- Connection status shown in sidebar

## Verification Checklist

- [ ] Python 3.8+ installed
- [ ] All pip packages installed successfully
- [ ] ODBC Driver 17 available
- [ ] config.py created and configured
- [ ] Streamlit app runs without errors
- [ ] Database connection successful

## Troubleshooting

### "No module named 'streamlit'"
```bash
pip install -r requirements.txt
```

### "ODBC Driver not found"
- Install ODBC Driver 17 for SQL Server
- Verify with `pyodbc.drivers()`

### "Connection failed"
- Check SQL Server is running
- Verify server name in config.py
- Ensure Windows Authentication is enabled

**More solutions:** [Troubleshooting Page](Troubleshooting)

## Next Steps

✅ Installation complete? → [Configure your database](Configuration-Guide)