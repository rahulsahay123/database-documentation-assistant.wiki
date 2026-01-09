# Troubleshooting

Common issues and solutions for the Database Documentation Assistant.

## Quick Diagnostics

### Check Your Setup
```bash
# Verify Python version
python --version  # Should be 3.8+

# Check installed packages
pip list

# Test imports
python -c "import streamlit; import pyodbc; import anthropic; print('✅ All imports OK')"
```

---

## Database Connection Issues

### ❌ "Connection failed: Login failed for user"

**Cause:** Authentication issue

**Solutions:**

1. **Use Windows Authentication** (recommended):
```python
   CONNECTION_STRING = (
       f"DRIVER={DB_CONFIG['driver']};"
       f"SERVER={DB_CONFIG['server']};"
       f"DATABASE={DB_CONFIG['database']};"
       f"Trusted_Connection=yes;"
   )
```

2. **Enable SQL Server Authentication:**
   - Open SSMS → Right-click server → Properties
   - Security → Enable "SQL Server and Windows Authentication mode"
   - Restart SQL Server service

3. **Verify user permissions:**
```sql
   -- Run in SSMS
   SELECT name, type_desc FROM sys.database_principals
   WHERE name = 'your_username'
```

---

### ❌ "Named Pipes Provider: Could not open connection"

**Cause:** SQL Server not reachable

**Solutions:**

1. **Verify SQL Server is running:**
   - Open Services (Win+R → services.msc)
   - Find "SQL Server (SQLEXPRESS)"
   - Status should be "Running"

2. **Check server name:**
```python
   # Correct format
   server = r'COMPUTERNAME\SQLEXPRESS'  # Note the 'r' prefix
   
   # Common mistakes
   server = 'COMPUTERNAME/SQLEXPRESS'  # ❌ Wrong slash
   server = 'COMPUTERNAME\SQLEXPRESS'  # ❌ Missing 'r' prefix
```

3. **Enable TCP/IP:**
   - SQL Server Configuration Manager
   - SQL Server Network Configuration → Protocols
   - Enable TCP/IP → Restart SQL Server

---

### ❌ "Cannot open database requested by login"

**Cause:** Database doesn't exist or access denied

**Solutions:**

1. **List available databases:**
```sql
   SELECT name FROM sys.databases
```

2. **Grant access:**
```sql
   USE [AdventureWorksDW2019]
   CREATE USER [DOMAIN\Username] FOR LOGIN [DOMAIN\Username]
   GRANT SELECT ON SCHEMA::dbo TO [DOMAIN\Username]
```

3. **Check database name spelling** in config.py

---

### ❌ "ODBC Driver not found"

**Cause:** ODBC Driver 17 not installed

**Solutions:**

1. **Download and install:**
   - [Microsoft ODBC Driver 17](https://learn.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server)

2. **Verify installation:**
```python
   import pyodbc
   print(pyodbc.drivers())
   # Should list: 'ODBC Driver 17 for SQL Server'
```

3. **Alternative drivers:**
```python
   # Try older version if 17 not available
   'driver': '{ODBC Driver 13 for SQL Server}'
   # Or
   'driver': '{SQL Server}'
```

---

## API / Claude Issues

### ❌ "API key invalid" or "401 Unauthorized"

**Cause:** Invalid or missing API key

**Solutions:**

1. **Verify API key format:**
```python
   # Correct format
   CLAUDE_API_KEY = "sk-ant-api03-xxxxxxxxxxxxx"
   
   # Check for issues
   print(len(CLAUDE_API_KEY))  # Should be ~100+ characters
   print(CLAUDE_API_KEY[:10])  # Should start with 'sk-ant-api'
```

2. **Get new key:**
   - Go to [console.anthropic.com](https://console.anthropic.com/)
   - API Keys → Create Key
   - Copy and paste carefully (no extra spaces)

3. **Environment variable:**
```python
   import os
   print(os.getenv('ANTHROPIC_API_KEY'))  # Check if set
```

---

### ❌ "Rate limit exceeded"

**Cause:** Too many API calls too quickly

**Solutions:**

1. **Wait a few minutes** - Limits reset
2. **Upgrade plan** at console.anthropic.com
3. **Use caching** - App already implements session caching

---

### ❌ "Token limit exceeded"

**Cause:** Input too large for model

**Solutions:**

1. **Process in batches:**
```python
   # Already implemented - first 10 tables only
   for table in tables[:10]:
       process(table)
```

2. **Reduce max_tokens:**
```python
   max_tokens=4000  # Reduce from 8000
```

3. **Truncate input:**
```python
   sp_definition_short = sp_definition[:2000]
```

---

## Streamlit Issues

### ❌ "No module named 'streamlit'"

**Cause:** Package not installed

**Solution:**
```bash
pip install -r requirements.txt

# Or individually
pip install streamlit==1.40.0
```

---

### ❌ "Port 8501 is already in use"

**Cause:** Another Streamlit instance running

**Solutions:**

1. **Kill existing process:**
```bash
   # Windows
   taskkill /F /IM streamlit.exe
   
   # Linux/Mac
   pkill -f streamlit
```

2. **Use different port:**
```bash
   streamlit run app.py --server.port 8502
```

---

### ❌ "Session state not persisting"

**Cause:** Page refresh or navigation

**Solution:**
```python
# Initialize in session state
if 'glossary' not in st.session_state:
    st.session_state.glossary = {}

# Always use session state
st.session_state.glossary = generate_glossary()
```

---

### ❌ "Mermaid diagram not rendering"

**Cause:** streamlit-mermaid not installed or error in syntax

**Solutions:**

1. **Install package:**
```bash
   pip install streamlit-mermaid==0.1.0
```

2. **Use fallback (mermaid.live):**
   - Copy code from "View/Copy Mermaid Code" section
   - Paste at https://mermaid.live
   - View with full controls

3. **Check diagram syntax:**
```mermaid
   erDiagram
       TableName {
           datatype columnname
       }
```

---

## Data Profiling Issues

### ❌ "Charts not displaying"

**Cause:** Plotly not installed

**Solution:**
```bash
pip install plotly
```

---

### ❌ "Column profiling very slow"

**Cause:** Large table

**Solutions:**

1. **Sample data** (already implemented):
```sql
   SELECT TOP 1000 * FROM table ORDER BY NEWID()
```

2. **Profile smaller tables first**

3. **Create indexes** on frequently profiled columns

---

## Git / GitHub Issues

### ❌ "config.py in Git"

**Cause:** .gitignore not working

**Solutions:**

1. **Remove from Git:**
```bash
   git rm --cached config.py
   git commit -m "Remove config.py"
```

2. **Verify .gitignore:**
```bash
   git check-ignore -v config.py
   # Should show: .gitignore:15:config.py
```

3. **Check .gitignore format:**
```
   # Must be named exactly .gitignore (no .txt)
   config.py
```

---

### ❌ "Push rejected"

**Cause:** Remote has changes

**Solution:**
```bash
git pull origin main --allow-unrelated-histories
git push origin main
```

---

## Performance Issues

### ❌ "App is slow / freezing"

**Causes & Solutions:**

1. **Database query timeout:**
```python
   # Add timeout to connection string
   Connection Timeout=30;
```

2. **Large result sets:**
```python
   # Limit rows in queries
   SELECT TOP 1000 * FROM table
```

3. **Clear cache:**
```python
   # In Streamlit app
   st.cache_data.clear()
   st.cache_resource.clear()
```

4. **Restart app:**
```bash
   # Stop: Ctrl+C in terminal
   # Start: streamlit run app.py
```

---

## Installation Issues

### ❌ "pip install fails"

**Solutions:**

1. **Upgrade pip:**
```bash
   python -m pip install --upgrade pip
```

2. **Use --user flag:**
```bash
   pip install --user -r requirements.txt
```

3. **Install individually:**
```bash
   pip install streamlit
   pip install pyodbc
   pip install anthropic
   pip install pandas
```

---

### ❌ "Virtual environment issues"

**Solutions:**

1. **Create fresh venv:**
```bash
   python -m venv venv
   venv\Scripts\activate  # Windows
   pip install -r requirements.txt
```

2. **Check activation:**
```bash
   which python  # Should show venv path
```

---

## Common Error Messages

### "AttributeError: 'NoneType' object has no attribute"

**Cause:** Query returned no results

**Check:**
- Table/column names spelled correctly
- User has permissions
- Data exists in table

---

### "UnicodeDecodeError"

**Cause:** Non-UTF8 characters in database

**Solution:**
```python
# Already handled in code
cursor.execute(query)
for row in cursor.fetchall():
    value = str(row.column_name).encode('utf-8', errors='ignore')
```

---

### "JSONDecodeError: Expecting value"

**Cause:** Claude response not valid JSON

**Solution:**
```python
# Clean response (already implemented)
if "```json" in response_text:
    response_text = response_text.split("```json")[1].split("```")[0]
```

---

## Getting Help

### Still stuck?

1. **Check logs:**
```bash
   streamlit run app.py --logger.level=debug
```

2. **Test components individually:**
   - Test database connection separately
   - Test API key separately
   - Test imports separately

3. **Open GitHub Issue:**
   - Go to repository
   - Issues tab → New Issue
   - Include: error message, steps to reproduce, screenshots

4. **Common resources:**
   - [Streamlit Forum](https://discuss.streamlit.io/)
   - [Anthropic Discord](https://discord.gg/anthropic)
   - [Stack Overflow](https://stackoverflow.com/questions/tagged/streamlit)

---

## Preventive Maintenance

### Regular Checks

✅ **Update packages monthly:**
```bash
pip install --upgrade -r requirements.txt
```

✅ **Rotate API keys** every 90 days

✅ **Monitor API usage** at console.anthropic.com

✅ **Backup config.py** (but never commit it!)

✅ **Test connection** after SQL Server updates

---

## Debug Mode

**Enable verbose logging:**
```python
# Add to top of app.py
import logging
logging.basicConfig(level=logging.DEBUG)
```

**Run with debug:**
```bash
streamlit run app.py --logger.level=debug
```

---

**Need more help?** Contact via [GitHub Issues](https://github.com/rahulsahay123/database-documentation-assistant/issues)