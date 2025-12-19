# MCP Integration

LogViewer implements the **Model Context Protocol (MCP)**, allowing AI agents like Claude Desktop, GitHub Copilot, or custom LLM agents to directly query and analyze your logs.

## What is MCP?

MCP (Model Context Protocol) is a standard for connecting AI assistants to external tools and data sources. LogViewer acts as an MCP server, exposing log querying capabilities to AI agents.

## Why Use LogViewer with AI?

- **Autonomous Investigation**: The AI can explore logs, refine searches, and drill down into errors without constant human input
- **Context Aware**: It understands your environments through your configuration
- **Smart Filtering**: It discovers available fields and applies precise filters
- **Root Cause Analysis**: Ask "Why did the payment fail?" and watch it query multiple services, correlate timestamps, and present evidence

## Starting the MCP Server

```bash
logviewer mcp --config /path/to/config.yaml
```

The server runs on stdio, communicating with the AI agent through standard input/output.

## Client Configuration

### Claude Desktop

Add to your Claude Desktop configuration (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "logviewer": {
      "command": "logviewer",
      "args": ["mcp", "--config", "/path/to/config.yaml"]
    }
  }
}
```

### GitHub Copilot

Create `.github/copilot/mcp.json` in your project:

```json
{
  "servers": {
    "logviewer": {
      "type": "stdio",
      "command": "logviewer",
      "args": ["mcp", "--config", "./config.yaml"]
    }
  }
}
```

### Custom Agents

For custom MCP clients, connect via stdio to the `logviewer mcp` command.

## Available Tools

The MCP server exposes these tools to AI agents:

### list_contexts

Discovers all available log sources.

**Parameters**: None

**Returns**: List of context IDs with descriptions

**Example Response**:
```json
{
  "contexts": [
    {"id": "k8s-prod", "description": "Production Kubernetes logs"},
    {"id": "splunk-payments", "description": "Payment service logs in Splunk"}
  ]
}
```

### get_context_details

Get detailed information about a specific context including required variables, backend type, and available fields.

**Parameters**:
- `context` (required): Context ID

**Returns**: Context configuration details, required variables, backend type

### query_logs

The core tool for fetching logs.

**Parameters**:
- `context` (required): Context ID to query
- `last`: Time duration (e.g., "15m", "1h", "24h")
- `size`: Maximum number of results (default: 50)
- `fields`: JSON object of field filters (e.g., `{"level": "ERROR"}`)
- `nativeQuery`: Raw backend query (SPL for Splunk, Lucene for OpenSearch)
- `variables`: JSON object of context variables

**Example Usage**:
```json
{
  "context": "k8s-prod",
  "last": "15m",
  "size": 100,
  "fields": {"level": "ERROR", "service": "payment"}
}
```

### get_fields

Introspect logs to discover available fields and their values.

**Parameters**:
- `context` (required): Context ID

**Returns**: Map of field names to sample values

## Built-in Prompts

### log_investigation

A guided workflow prompt that instructs the AI on effective log investigation strategy.

**Workflow**:
1. **Discover**: List available contexts to understand the environment
2. **Query**: Fetch logs with appropriate filters
3. **Analyze**: Look for patterns, errors, and correlations
4. **Refine**: Narrow down using specific field filters
5. **Report**: Summarize findings

## Dynamic Context Prompts

LogViewer automatically generates prompts for each configured context, providing:
- Context description and backend type
- Available variables and their descriptions
- Field extraction patterns
- Backend-specific query syntax examples
- Quick start command examples

These prompts help AI agents understand how to effectively query each context.

## Example Conversations

### Finding Errors

**User**: "Are there any errors in production in the last hour?"

**AI Actions**:
1. Calls `list_contexts` to find production contexts
2. Calls `query_logs` with `{"context": "k8s-prod", "last": "1h", "fields": {"level": "ERROR"}}`
3. Analyzes results and summarizes findings

### Investigating an Incident

**User**: "Users are reporting slow checkouts. Can you investigate?"

**AI Actions**:
1. Calls `list_contexts` to find relevant services
2. Calls `query_logs` on `payment-service` with `{"last": "30m", "fields": {"level": "ERROR"}}`
3. Finds timeout errors, notes trace IDs
4. Calls `query_logs` on `order-service` filtering by those trace IDs
5. Correlates timestamps and identifies the root cause
6. Presents a timeline of events

### Discovering Fields

**User**: "What fields can I filter on for the Splunk logs?"

**AI Actions**:
1. Calls `get_fields` with `{"context": "splunk-payments"}`
2. Returns list of available fields: level, service, requestId, userId, etc.

## Best Practices for AI Agents

See [[LLM-Usage-Guide]] for detailed guidance on how AI agents should effectively use LogViewer tools.

Key principles:
1. **Discover first**: Always call `list_contexts` before querying
2. **Start broad, then narrow**: Begin with larger time windows, then refine
3. **Use field discovery**: Call `get_fields` to understand available filters
4. **Follow trace IDs**: When investigating, use request/trace IDs to follow transactions
5. **Check context details**: Call `get_context_details` for required variables

## Troubleshooting

### MCP Server Not Starting

```bash
# Test manually
logviewer mcp --config /path/to/config.yaml
# Should start and wait for input

# Check config is valid
logviewer context list -c /path/to/config.yaml
```

### Tools Not Appearing in Agent

- Verify the command path is correct in your MCP client config
- Ensure the config file path is absolute or relative to the working directory
- Check agent logs for connection errors

### Queries Returning Empty

- Verify time range is appropriate for your log volume
- Check that field names match exactly (case-sensitive for some backends)
- Ensure the context has data in the specified time range

## Next Steps

- [[LLM-Usage-Guide]] - Detailed guide for AI agents using LogViewer
- [[Configuration]] - Setting up contexts for MCP
- [[Backends]] - Backend-specific query syntax for native queries
