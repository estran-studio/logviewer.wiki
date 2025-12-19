# LLM Usage Guide

This guide is for AI agents (Claude, Copilot, Gemini, custom agents) using LogViewer's MCP tools. It explains optimal strategies for log investigation.

## Quick Reference

| Tool | Purpose | When to Use |
|------|---------|-------------|
| `list_contexts` | Discover available log sources | First step in any investigation |
| `get_context_details` | Get context config, variables, backend type | Before querying unfamiliar contexts |
| `get_fields` | Discover searchable fields | Before applying filters |
| `query_logs` | Fetch log entries | Core investigation tool |

## Recommended Workflow

### 1. Discovery Phase

Always start by understanding what's available:

```
1. Call list_contexts
   → Get list of all available log sources

2. Identify relevant contexts
   → Match context descriptions to the investigation scope

3. Call get_context_details for each relevant context
   → Learn required variables, backend type, configuration
```

### 2. Initial Query Phase

Start broad, then narrow:

```
1. Query with generous time window
   → last=30m or last=1h to ensure you capture events

2. Use minimal filters initially
   → Just the context, time range, and size limit

3. Analyze initial results
   → Look for patterns, error types, timestamps
```

### 3. Refinement Phase

Narrow down based on findings:

```
1. Call get_fields to discover available filters
   → Find fields like level, service, requestId, userId

2. Apply specific field filters
   → fields={"level": "ERROR"} or fields={"service": "payment"}

3. Use trace/request IDs to follow transactions
   → Filter by requestId or traceId across multiple contexts
```

### 4. Cross-Context Correlation

For distributed system issues:

```
1. Find relevant identifiers (traceId, requestId, userId)
   → Extract from initial query results

2. Query related contexts with those identifiers
   → Follow the transaction across services

3. Build a timeline
   → Correlate timestamps to understand event sequence
```

## Tool Usage Patterns

### list_contexts

**Purpose**: Discover all available log sources

**When to call**:
- At the start of any investigation
- When the user asks about available logs
- When you need to find logs for a specific service

**Example**:
```json
// No parameters needed
{}
```

**What to look for in response**:
- Context IDs that match the investigation scope
- Descriptions indicating service, environment, or purpose

### get_context_details

**Purpose**: Understand a specific context before querying

**When to call**:
- Before querying an unfamiliar context
- When a query fails due to missing variables
- To understand what variables are available

**Example**:
```json
{
  "context": "payment-service-prod"
}
```

**What to look for in response**:
- Required variables and their descriptions
- Backend type (affects native query syntax)
- Default field values and time ranges

### get_fields

**Purpose**: Discover what fields are available for filtering

**When to call**:
- Before applying field filters
- When you want to know what's searchable
- When the user asks "what can I filter by?"

**Example**:
```json
{
  "context": "k8s-api-gateway"
}
```

**What to look for in response**:
- Field names (level, service, requestId, etc.)
- Sample values for each field
- Fields relevant to the investigation

### query_logs

**Purpose**: Fetch actual log entries

**Parameters**:
| Parameter | Required | Description |
|-----------|----------|-------------|
| `context` | Yes | Context ID to query |
| `last` | No | Time duration: "5m", "1h", "24h" |
| `size` | No | Max results (default: 50) |
| `fields` | No | JSON object: `{"field": "value"}` |
| `nativeQuery` | No | Raw backend query (SPL/Lucene) |
| `variables` | No | Context-specific variables |

**Example - Basic query**:
```json
{
  "context": "k8s-prod",
  "last": "15m",
  "size": 100
}
```

**Example - With field filter**:
```json
{
  "context": "k8s-prod",
  "last": "1h",
  "size": 50,
  "fields": {"level": "ERROR", "service": "payment"}
}
```

**Example - With native query (Splunk)**:
```json
{
  "context": "splunk-prod",
  "last": "30m",
  "nativeQuery": "index=main sourcetype=httpevent | stats count by level"
}
```

**Example - With variables**:
```json
{
  "context": "user-session-logs",
  "last": "1h",
  "variables": {"sessionId": "abc-123-def"}
}
```

## Native Query Syntax by Backend

Different backends support different native query languages:

### Splunk (SPL)

```
# Basic search
index=main sourcetype=httpevent level=ERROR

# With stats
index=main | stats count by level, service

# Time chart
index=main | timechart span=1h count by level

# Complex filter
index=main (level=ERROR OR level=WARN) service=payment | head 100
```

### OpenSearch/Elasticsearch (Lucene)

```
# Basic search
level:ERROR

# Boolean operators
level:ERROR OR level:WARN

# Wildcards
message:*timeout*

# Range
response_time:>1000

# Complex
(level:ERROR OR level:WARN) AND service:payment
```

### CloudWatch (Insights)

```
# Filter by field
fields @timestamp, @message | filter level = 'ERROR'

# Pattern matching
fields @timestamp, @message | filter @message like /timeout/

# Stats
stats count(*) by level
```

## Investigation Strategies

### Finding Errors

```
1. list_contexts → find relevant context
2. query_logs with fields={"level": "ERROR"}, last="30m"
3. Analyze error messages and timestamps
4. Look for patterns or common causes
```

### Investigating Slow Requests

```
1. Query for WARN or ERROR logs around the reported time
2. Look for timeout messages, connection errors
3. Find request/trace IDs from slow requests
4. Query related services with those IDs
5. Build timeline of request flow
```

### Tracing a Transaction

```
1. Get the traceId or requestId
2. Query all relevant contexts with that ID
3. Sort by timestamp to understand flow
4. Identify where failures or delays occurred
```

### Comparing Environments

```
1. Query the same service in dev, staging, prod
2. Look for differences in error patterns
3. Check configuration-related messages
4. Compare timing and performance
```

## Common Pitfalls

### Empty Results

If a query returns empty:
1. **Widen time range**: Try `last=1h` instead of `last=5m`
2. **Remove filters**: Query without field filters first
3. **Check context**: Verify you're querying the right context
4. **Check variables**: Some contexts require variables

### Field Not Found

If filtering by a field doesn't work:
1. Call `get_fields` to see available fields
2. Check field name case sensitivity
3. For text backends, fields require extraction config

### Native Query Errors

If native queries fail:
1. Check backend type matches query syntax
2. Verify query syntax for that specific backend
3. Remove or escape special characters

## Response Formatting

When presenting results to users:

1. **Summarize first**: "Found 15 ERROR logs in the last hour"
2. **Highlight key entries**: Show the most relevant log messages
3. **Provide context**: Explain what the logs indicate
4. **Suggest next steps**: Recommend further investigation if needed

## Best Practices

1. **Always discover first** - Never assume you know what contexts exist
2. **Start broad** - Use larger time windows initially
3. **Document your findings** - Build a clear narrative of the investigation
4. **Use trace IDs** - They're the key to following distributed transactions
5. **Check multiple contexts** - Errors often span services
6. **Consider time zones** - Ensure time ranges are appropriate
7. **Limit result sizes** - Start with small limits, increase if needed

## Example Investigation

**User asks**: "Why are users seeing checkout errors?"

**Agent workflow**:

```
1. list_contexts
   → Found: k8s-frontend, k8s-api, k8s-payment, splunk-orders

2. query_logs(context="k8s-api", last="30m", fields={"level": "ERROR"})
   → Found 5 errors, all mention "payment service timeout"

3. query_logs(context="k8s-payment", last="30m", fields={"level": "ERROR"})
   → Found 12 errors: "database connection pool exhausted"

4. query_logs(context="k8s-payment", last="1h", fields={"level": "WARN"})
   → Connection warnings started 45 minutes ago

5. Report to user:
   "The checkout errors are caused by database connection pool exhaustion
   in the payment service, which started approximately 45 minutes ago.
   This is causing timeouts when the API calls the payment service."
```

## Next Steps

- [[MCP-Integration]] - MCP server setup and configuration
- [[Backends]] - Backend-specific capabilities
- [[Field-Extraction]] - Understanding field extraction for text backends
