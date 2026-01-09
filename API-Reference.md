# API Reference

Complete reference for Claude's autonomous tools and their implementation.

## Overview

The Database Documentation Assistant uses Claude's **tool use** capability to enable agentic behavior. Claude autonomously selects and orchestrates these tools based on user queries.

## Tool Architecture
```
User Query → Claude Analysis → Tool Selection → Python Function → 
Database Query → Results → Claude Synthesis → Response
```

---

## Available Tools

### 1. list_all_tables

**Purpose:** Returns a list of all tables in the database with their schemas.

**When Claude Uses It:**
- "What tables are in this database?"
- "Show me all tables"
- "How many tables do we have?"

**Input Schema:**
```json
{
  "type": "object",
  "properties": {},
  "required": []
}
```

**No parameters required.**

**Output Format:**
```json
{
  "tables": [
    {
      "schema": "dbo",
      "name": "DimCustomer"
    },
    {
      "schema": "dbo",
      "name": "FactInternetSales"
    }
  ],
  "count": 25
}
```

**Implementation:**
```python
def execute_tool(tool_name, tool_input):
    if tool_name == "list_all_tables":
        conn = get_database_connection()
        tables_df = get_tables_list(conn)
        
        tables_list = []
        for _, row in tables_df.iterrows():
            tables_list.append({
                "schema": row['TABLE_SCHEMA'],
                "name": row['TABLE_NAME']
            })
        
        return {
            "tables": tables_list,
            "count": len(tables_list)
        }
```

---

### 2. get_table_details

**Purpose:** Gets detailed information about a specific table including all columns, data types, and nullability.

**When Claude Uses It:**
- "Tell me about the DimCustomer table"
- "What columns does FactInternetSales have?"
- "Describe the structure of DimProduct"

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "table_name": {
      "type": "string",
      "description": "The name of the table (e.g., 'DimCustomer')"
    }
  },
  "required": ["table_name"]
}
```

**Example Input:**
```json
{
  "table_name": "DimCustomer"
}
```

**Output Format:**
```json
{
  "schema": "dbo",
  "table_name": "DimCustomer",
  "columns": [
    {
      "name": "CustomerKey",
      "data_type": "int",
      "nullable": "NO"
    },
    {
      "name": "FirstName",
      "data_type": "nvarchar",
      "nullable": "YES",
      "max_length": 50
    }
  ],
  "column_count": 15
}
```

**Implementation:**
```python
elif tool_name == "get_table_details":
    table_name = tool_input.get("table_name")
    conn = get_database_connection()
    tables_df = get_tables_list(conn)
    
    # Find schema
    table_row = tables_df[tables_df['TABLE_NAME'].str.lower() == table_name.lower()]
    if table_row.empty:
        return {"error": f"Table '{table_name}' not found"}
    
    schema = table_row.iloc[0]['TABLE_SCHEMA']
    columns_df = get_table_columns(conn, schema, table_name)
    
    columns_list = []
    for _, row in columns_df.iterrows():
        col_info = {
            "name": row['COLUMN_NAME'],
            "data_type": row['DATA_TYPE'],
            "nullable": row['IS_NULLABLE']
        }
        if pd.notna(row['CHARACTER_MAXIMUM_LENGTH']):
            col_info["max_length"] = int(row['CHARACTER_MAXIMUM_LENGTH'])
        columns_list.append(col_info)
    
    return {
        "schema": schema,
        "table_name": table_name,
        "columns": columns_list,
        "column_count": len(columns_list)
    }
```

---

### 3. search_tables_by_keyword

**Purpose:** Searches for tables whose names contain a specific keyword.

**When Claude Uses It:**
- "Show me all tables with 'Product' in the name"
- "Which tables are related to sales?"
- "Find tables containing customer data"

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "keyword": {
      "type": "string",
      "description": "The keyword to search for (e.g., 'Customer', 'Sales')"
    }
  },
  "required": ["keyword"]
}
```

**Example Input:**
```json
{
  "keyword": "Product"
}
```

**Output Format:**
```json
{
  "keyword": "Product",
  "matching_tables": [
    {
      "schema": "dbo",
      "name": "DimProduct"
    },
    {
      "schema": "dbo",
      "name": "DimProductCategory"
    }
  ],
  "count": 2
}
```

**Implementation:**
```python
elif tool_name == "search_tables_by_keyword":
    keyword = tool_input.get("keyword", "").lower()
    conn = get_database_connection()
    tables_df = get_tables_list(conn)
    
    # Filter tables containing keyword
    matching_tables = tables_df[
        tables_df['TABLE_NAME'].str.lower().str.contains(keyword)
    ]
    
    results = []
    for _, row in matching_tables.iterrows():
        results.append({
            "schema": row['TABLE_SCHEMA'],
            "name": row['TABLE_NAME']
        })
    
    return {
        "keyword": keyword,
        "matching_tables": results,
        "count": len(results)
    }
```

---

### 4. get_relationships

**Purpose:** Gets foreign key relationships for the database or a specific table.

**When Claude Uses It:**
- "How is DimCustomer related to other tables?"
- "What foreign keys does FactInternetSales have?"
- "Show me all relationships in the database"

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "table_name": {
      "type": "string",
      "description": "Optional: specific table to get relationships for"
    }
  },
  "required": []
}
```

**Example Input (specific table):**
```json
{
  "table_name": "FactInternetSales"
}
```

**Example Input (all relationships):**
```json
{}
```

**Output Format:**
```json
{
  "table": "FactInternetSales",
  "relationships": [
    {
      "parent_table": "FactInternetSales",
      "parent_column": "CustomerKey",
      "referenced_table": "DimCustomer",
      "referenced_column": "CustomerKey"
    },
    {
      "parent_table": "FactInternetSales",
      "parent_column": "ProductKey",
      "referenced_table": "DimProduct",
      "referenced_column": "ProductKey"
    }
  ],
  "count": 2
}
```

**Implementation:**
```python
elif tool_name == "get_relationships":
    table_name = tool_input.get("table_name", "").lower()
    fks = get_foreign_keys()
    
    if table_name:
        # Filter for specific table
        filtered_fks = [
            fk for fk in fks 
            if fk['parent_table'].lower() == table_name or 
               fk['referenced_table'].lower() == table_name
        ]
        return {
            "table": table_name,
            "relationships": filtered_fks,
            "count": len(filtered_fks)
        }
    else:
        # Return all relationships
        return {
            "relationships": fks,
            "count": len(fks)
        }
```

---

### 5. list_stored_procedures

**Purpose:** Returns a list of all stored procedures in the database.

**When Claude Uses It:**
- "What stored procedures exist?"
- "List all procedures"
- "Show me database logic"

**Input Schema:**
```json
{
  "type": "object",
  "properties": {},
  "required": []
}
```

**No parameters required.**

**Output Format:**
```json
{
  "procedures": [
    {
      "schema": "dbo",
      "name": "usp_GetCustomerOrders",
      "created": "2024-01-15 10:30:00",
      "modified": "2024-01-20 14:45:00"
    },
    {
      "schema": "dbo",
      "name": "usp_UpdateSales",
      "created": "2024-01-10 09:15:00",
      "modified": "2024-01-10 09:15:00"
    }
  ],
  "count": 2
}
```

**Implementation:**
```python
elif tool_name == "list_stored_procedures":
    procedures = get_stored_procedures()
    
    proc_list = []
    for proc in procedures:
        proc_list.append({
            "schema": proc['schema'],
            "name": proc['name'],
            "created": proc['created'],
            "modified": proc['modified']
        })
    
    return {
        "procedures": proc_list,
        "count": len(proc_list)
    }
```

---

### 6. get_procedure_details

**Purpose:** Gets the SQL code and metadata for a specific stored procedure.

**When Claude Uses It:**
- "What does usp_GetCustomerOrders do?"
- "Show me the code for usp_UpdateSales"
- "Explain the usp_ProcessData procedure"

**Input Schema:**
```json
{
  "type": "object",
  "properties": {
    "procedure_name": {
      "type": "string",
      "description": "The name of the stored procedure"
    }
  },
  "required": ["procedure_name"]
}
```

**Example Input:**
```json
{
  "procedure_name": "usp_GetCustomerOrders"
}
```

**Output Format:**
```json
{
  "name": "usp_GetCustomerOrders",
  "schema": "dbo",
  "definition": "CREATE PROCEDURE usp_GetCustomerOrders...",
  "created": "2024-01-15 10:30:00",
  "modified": "2024-01-20 14:45:00"
}
```

**Implementation:**
```python
elif tool_name == "get_procedure_details":
    proc_name = tool_input.get("procedure_name")
    procedures = get_stored_procedures()
    
    # Find the procedure
    proc = next(
        (p for p in procedures if p['name'].lower() == proc_name.lower()),
        None
    )
    
    if not proc:
        return {"error": f"Procedure '{proc_name}' not found"}
    
    return {
        "name": proc['name'],
        "schema": proc['schema'],
        "definition": proc['definition'][:1000],  # Truncated
        "created": proc['created'],
        "modified": proc['modified']
    }
```

---

## Agentic Chat Loop

### Main Processing Function
```python
def process_agentic_chat(user_message, claude_client):
    """
    Main agentic loop - Claude orchestrates tools autonomously.
    """
    
    messages = [{"role": "user", "content": user_message}]
    
    system_prompt = f"""You are a helpful database documentation assistant 
    for the {DB_CONFIG['database']} database. Use tools to answer questions."""
    
    max_iterations = 10
    iteration = 0
    
    while iteration < max_iterations:
        iteration += 1
        
        # Call Claude with tools
        response = claude_client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=4000,
            system=system_prompt,
            tools=TOOLS,  # All 6 tools available
            messages=messages
        )
        
        if response.stop_reason == "tool_use":
            # Claude wants to use tools
            tool_uses = [block for block in response.content 
                        if block.type == "tool_use"]
            
            # Add Claude's response to history
            messages.append({
                "role": "assistant",
                "content": response.content
            })
            
            # Execute all tools
            tool_results = []
            for tool_use in tool_uses:
                result = execute_tool(tool_use.name, tool_use.input)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": tool_use.id,
                    "content": json.dumps(result)
                })
            
            # Send results back to Claude
            messages.append({
                "role": "user",
                "content": tool_results
            })
            # Loop continues
            
        elif response.stop_reason == "end_turn":
            # Claude is done - extract answer
            final_text = ""
            for block in response.content:
                if hasattr(block, "text"):
                    final_text += block.text
            return final_text
    
    return "Max iterations reached"
```

---

## Multi-Step Example

### User Query: "Tell me about customer-related tables"

**Step 1:** Claude calls `search_tables_by_keyword`
```json
{"keyword": "customer"}
```

**Result:**
```json
{
  "matching_tables": ["DimCustomer"],
  "count": 1
}
```

**Step 2:** Claude calls `get_table_details`
```json
{"table_name": "DimCustomer"}
```

**Result:**
```json
{
  "columns": [
    {"name": "CustomerKey", "data_type": "int"},
    {"name": "FirstName", "data_type": "nvarchar"}
  ],
  "column_count": 15
}
```

**Step 3:** Claude calls `get_relationships`
```json
{"table_name": "DimCustomer"}
```

**Result:**
```json
{
  "relationships": [
    {
      "parent_table": "FactInternetSales",
      "parent_column": "CustomerKey",
      "referenced_table": "DimCustomer",
      "referenced_column": "CustomerKey"
    }
  ]
}
```

**Step 4:** Claude synthesizes response

**Final Output:**
> "I found one customer-related table: **DimCustomer**. It has 15 columns including CustomerKey (primary key), FirstName, and others. This table is referenced by FactInternetSales through the CustomerKey foreign key relationship."

---

## Tool Definition Format
```python
TOOLS = [
    {
        "name": "tool_name",
        "description": "When and why Claude should use this tool",
        "input_schema": {
            "type": "object",
            "properties": {
                "param_name": {
                    "type": "string",
                    "description": "What this parameter means"
                }
            },
            "required": ["param_name"]  # Optional params not listed
        }
    }
]
```

---

## Error Handling

### Tool Execution Errors
```python
def execute_tool(tool_name, tool_input):
    try:
        # Tool logic here
        return {"data": results}
    except Exception as e:
        return {"error": f"Tool execution failed: {str(e)}"}
```

### Claude receives error in response:
```json
{"error": "Table 'InvalidName' not found"}
```

Claude can:
- Try a different tool
- Ask for clarification
- Provide helpful error message to user

---

## Best Practices

### Tool Design
✅ **Clear descriptions** - Help Claude decide when to use
✅ **Flexible inputs** - Optional parameters for complex queries
✅ **Structured outputs** - Consistent JSON format
✅ **Error messages** - Informative for both Claude and users

### Performance
✅ **Cache results** - Use `@st.cache_data` on DB queries
✅ **Limit iterations** - Prevent infinite loops (max 10)
✅ **Truncate large data** - SP definitions limited to 1000 chars

### Security
✅ **Read-only queries** - Tools only SELECT, never INSERT/UPDATE/DELETE
✅ **Parameterized queries** - Prevent SQL injection
✅ **User permissions** - App respects database access controls

---

## Extending the Tools

### Adding a New Tool

**1. Define the tool:**
```python
{
    "name": "get_row_count",
    "description": "Gets the number of rows in a table",
    "input_schema": {
        "type": "object",
        "properties": {
            "table_name": {"type": "string"}
        },
        "required": ["table_name"]
    }
}
```

**2. Implement execution:**
```python
elif tool_name == "get_row_count":
    table_name = tool_input["table_name"]
    cursor = conn.cursor()
    cursor.execute(f"SELECT COUNT(*) FROM {table_name}")
    count = cursor.fetchone()[0]
    return {"table": table_name, "row_count": count}
```

**3. Test:**
- Ask Claude: "How many rows does DimCustomer have?"
- Claude should automatically use your new tool

---

## API Models Used

### Claude Model
- **Model:** `claude-sonnet-4-20250514`
- **Max Tokens:** 4000 (chat), 2000-8000 (other features)
- **Temperature:** Default (1.0)
- **Tools:** Enabled for agentic behavior

### Why Sonnet 4?
- ✅ Extended context window (200K tokens)
- ✅ Superior tool use capabilities
- ✅ Excellent code understanding
- ✅ Multi-step reasoning
- ✅ Cost-effective for production use

---

## Related Documentation

- [User Guide](User-Guide) - How to use the AI Chat feature
- [Phase Development](Phase-Development) - How agentic layer was built
- [Troubleshooting](Troubleshooting) - Common API issues

---

**Questions?** Open an issue on [GitHub](https://github.com/rahulsahay123/database-documentation-assistant/issues)