# Context Variables

Variables allow you to create dynamic, reusable contexts that accept parameters at query time.

## Defining Variables

Variables are defined in the `variables` section of a context's search configuration:

```yaml
contexts:
  user-session-logs:
    client: opensearch
    search:
      fields:
        sessionId: "${sessionId}"
        userId: "${userId}"
      variables:
        sessionId:
          description: "The user session ID to filter logs for"
          type: string
          required: true
        userId:
          description: "Optional user ID for additional filtering"
          type: string
          required: false
          default: "*"
```

## Variable Properties

| Property | Description | Required |
|----------|-------------|----------|
| `description` | Human-readable explanation | No |
| `type` | Data type (string, number, boolean) | No |
| `required` | Whether the variable must be provided | No |
| `default` | Default value if not provided | No |

## Using Variables

### CLI

Pass variables using the `--var` flag:

```bash
# Single variable
logviewer -i user-session-logs --var "sessionId=abc-123-def" query log

# Multiple variables
logviewer -i user-session-logs --var "sessionId=abc-123" --var "userId=12345" query log
```

### Variable Substitution

Variables are substituted in these locations:

1. **Field values**: `fields: { sessionId: "${sessionId}" }`
2. **Options**: `options: { index: "logs-${env}" }`
3. **Commands**: `cmd: 'grep "${pattern}" /var/log/app.log'`
4. **Templates**: `template: 'Session: ${sessionId}'`

## Use Cases

### Environment-Specific Contexts

```yaml
contexts:
  app-logs:
    client: opensearch
    search:
      options:
        index: "app-logs-${env}"
      variables:
        env:
          description: "Environment: dev, staging, or prod"
          type: string
          required: true
```

```bash
logviewer -i app-logs --var "env=prod" query log
```

### User Investigation

```yaml
contexts:
  user-activity:
    client: splunk
    search:
      fields:
        userId: "${userId}"
      options:
        index: user-activity
      variables:
        userId:
          description: "User ID to investigate"
          type: string
          required: true
```

```bash
logviewer -i user-activity --var "userId=12345" --last 24h query log
```

### Flexible Pattern Matching

```yaml
contexts:
  grep-logs:
    client: local
    search:
      options:
        cmd: 'grep -E "${pattern}" /var/log/app.log | tail -n ${limit}'
      variables:
        pattern:
          description: "Regex pattern to search for"
          type: string
          required: true
        limit:
          description: "Max lines to return"
          type: number
          default: 100
```

```bash
logviewer -i grep-logs --var "pattern=ERROR|WARN" query log
logviewer -i grep-logs --var "pattern=timeout" --var "limit=50" query log
```

### Trace ID Investigation

```yaml
contexts:
  trace-logs:
    client: opensearch
    search:
      fields:
        traceId: "${traceId}"
      options:
        index: distributed-traces
      variables:
        traceId:
          description: "Distributed trace ID"
          type: string
          required: true
```

```bash
# Follow a transaction across services
logviewer -i trace-logs --var "traceId=abc-xyz-123" --last 1h query log
```

## Variables with MCP

When using LogViewer as an MCP server, AI agents can:

1. Call `get_context_details` to see required variables
2. Pass variables in `query_logs` using the `variables` parameter

```json
{
  "context": "user-session-logs",
  "last": "1h",
  "variables": {
    "sessionId": "abc-123-def"
  }
}
```

## Combining with Environment Variables

You can use both context variables and environment variables:

```yaml
contexts:
  dynamic-logs:
    client: local
    search:
      options:
        # ${HOME} is resolved from environment
        # ${logfile} is a context variable
        cmd: 'cat ${HOME}/logs/${logfile}'
      variables:
        logfile:
          description: "Log file name to read"
          required: true
```

Syntax:
- `${VAR}` without dots → context variable (resolved at query time)
- `${ENV_VAR}` → environment variable (resolved at config load time)

## Default Values

Provide defaults for optional variables:

```yaml
variables:
  severity:
    description: "Minimum severity level"
    default: "INFO"
  limit:
    description: "Max results"
    default: 100
```

The default is used when the variable isn't provided via `--var`.

## Validation

- **Required variables**: LogViewer errors if required variables aren't provided
- **Type hints**: The `type` field is informational; no strict validation is performed
- **Undefined variables**: If a `${var}` isn't defined and has no default, it remains as-is in the string

## Next Steps

- [[Configuration]] - Full configuration reference
- [[CLI-Usage]] - Using variables from CLI
- [[MCP-Integration]] - Variables with AI agents
