# Configuration Guide

Complete guide to configuring database connections and API settings.

## Overview

The `config.py` file contains all sensitive configuration data and is **excluded from Git** by `.gitignore`. You must create this file locally.

## Step-by-Step Configuration

### 1. Create config.py from Template
```bash
copy config.template.py config.py
```

### 2. Configure SQL Server Connection

Edit `config.py` with your SQL Server details:
```python
DB_CONFIG = {
    'server': r'YOUR_SERVER\SQLEXPRESS',  # Your SQL Server instance
    'database': 'AdventureWorksDW2019',   # Your database name
    'driver': '{ODBC Driver 17 for SQL Server}'
}
```

#### Finding Your Server Name

**Method 1: SQL Server Management Studio (SSMS)**
- Open SSMS
- Server name shown in connection dialog
- Example: `NOIKPTLAP00201\SQLEXPRESS`

**Method 2: Command Line**
```cmd
sqlcmd -L
```

**Method 3: Windows Services**
- Open Services (services.msc)
- Look for "SQL Server (SQLEXPRESS)"
- Right-click → Properties → shows instance name

### 3. Configure Authentication

**Windows Authentication (Recommended):**
```python
CONNECTION_STRING = (
    f"DRIVER={DB_CONFIG['driver']};"
    f"SERVER={DB_CONFIG['server']};"
    f"DATABASE={DB_CONFIG['database']};"
    f"Trusted_Connection=yes;"  # Windows Auth
    f"TrustServerCertificate=yes;"
)
```

**SQL Server Authentication (Alternative):**
```python
CONNECTION_STRING = (
    f"DRIVER={DB_CONFIG['driver']};"
    f"SERVER={DB_CONFIG['server']};"
    f"DATABASE={DB_CONFIG['database']};"
    f"UID=your_username;"
    f"PWD=your_password;"
    f"TrustServerCertificate=yes;"
)
```

### 4. Configure Claude API Key

Get your API key from [console.anthropic.com](https://console.anthropic.com/)
```python
CLAUDE_API_KEY = "sk-ant-api03-xxxxxxxxxxxxx"
```

**Or use environment variables (more secure):**

1. Create `.env` file:
```
ANTHROPIC_API_KEY=sk-ant-api03-xxxxxxxxxxxxx
```

2. Update config.py:
```python
from dotenv import load_dotenv
import os

load_dotenv()
CLAUDE_API_KEY = os.getenv('ANTHROPIC_API_KEY')
```

## Configuration Examples

### Example 1: Local Development
```python
DB_CONFIG = {
    'server': r'LAPTOP123\SQLEXPRESS',
    'database': 'AdventureWorksDW2019',
    'driver': '{ODBC Driver 17 for SQL Server}'
}

CONNECTION_STRING = (
    f"DRIVER={DB_CONFIG['driver']};"
    f"SERVER={DB_CONFIG['server']};"
    f"DATABASE={DB_CONFIG['database']};"
    f"Trusted_Connection=yes;"
    f"TrustServerCertificate=yes;"
)

CLAUDE_API_KEY = "sk-ant-api03-xxxxxxxxxxxxx"
```

### Example 2: Network SQL Server
```python
DB_CONFIG = {
    'server': r'SERVER.domain.com,1433',
    'database': 'ProductionDB',
    'driver': '{ODBC Driver 17 for SQL Server}'
}

CONNECTION_STRING = (
    f"DRIVER={DB_CONFIG['driver']};"
    f"SERVER={DB_CONFIG['server']};"
    f"DATABASE={DB_CONFIG['database']};"
    f"UID=dbuser;"
    f"PWD=SecurePassword123;"
    f"TrustServerCertificate=yes;"
)

CLAUDE_API_KEY = os.getenv('ANTHROPIC_API_KEY')  # From .env
```

## Security Best Practices

### ✅ DO
- Use `.gitignore` to exclude `config.py`
- Use environment variables for production
- Rotate API keys regularly
- Use Windows Authentication when possible
- Keep `config.template.py` updated (without secrets)

### ❌ DON'T
- Commit `config.py` to Git
- Share API keys in code or screenshots
- Use root/admin SQL accounts
- Hardcode passwords in production
- Push `.env` files to GitHub

## Streamlit Cloud Configuration

When deploying to Streamlit Cloud, don't use `config.py`. Instead:

1. **Go to app settings** → **Secrets**

2. **Add secrets in TOML format:**
```toml
[database]
server = "your_server"
database = "your_database"

[api]
CLAUDE_API_KEY = "your_api_key"
```

3. **Update code to use secrets:**
```python
import streamlit as st

if 'database' in st.secrets:
    # Streamlit Cloud
    DB_CONFIG = {
        'server': st.secrets['database']['server'],
        'database': st.secrets['database']['database'],
        'driver': '{ODBC Driver 17 for SQL Server}'
    }
    CLAUDE_API_KEY = st.secrets['api']['CLAUDE_API_KEY']
else:
    # Local development
    from config import DB_CONFIG, CONNECTION_STRING, CLAUDE_API_KEY
```

## Testing Configuration

### Test Database Connection
```python
import pyodbc
from config import CONNECTION_STRING

try:
    conn = pyodbc.connect(CONNECTION_STRING)
    print("✅ Database connection successful!")
    conn.close()
except Exception as e:
    print(f"❌ Connection failed: {e}")
```

### Test Claude API
```python
from anthropic import Anthropic
from config import CLAUDE_API_KEY

try:
    client = Anthropic(api_key=CLAUDE_API_KEY)
    message = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=100,
        messages=[{"role": "user", "content": "Hello!"}]
    )
    print("✅ Claude API working!")
except Exception as e:
    print(f"❌ API failed: {e}")
```

## Troubleshooting

### "Login failed for user"
- Verify username/password
- Check SQL Server Authentication is enabled
- Try Windows Authentication instead

### "Named Pipes Provider error"
- Verify SQL Server is running
- Check server name spelling
- Enable TCP/IP in SQL Server Configuration Manager

### "API key invalid"
- Verify key starts with `sk-ant-api03-`
- Check for extra spaces/newlines
- Regenerate key at console.anthropic.com

**More help:** [Troubleshooting Page](Troubleshooting)

## Next Steps

✅ Configuration complete? → [Start using the app](User-Guide)