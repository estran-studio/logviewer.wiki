# CLI Usage

LogViewer provides a powerful CLI for querying logs. This guide covers basic usage patterns.

## Basic Commands

### Query Logs

```bash
# Query using a configured context
logviewer -i my-context query log

# Query with time range
logviewer -i my-context --last 10m query log

# Query with field filters
logviewer -i my-context -f level=ERROR query log
```

### Discover Fields

```bash
# List available fields in logs
logviewer -i my-context query field

# Get unique values for a specific field
logviewer -i my-context query values level
```

### List Contexts

```bash
# Show all configured contexts
logviewer context list

# Set default context
logviewer context use my-app-logs
```

## No Config Required

You can query logs without any configuration file:

```bash
# Read from local file
logviewer --cmd "tail -n 100 /var/log/app.log" query log

# Read from Docker container
logviewer --docker-container my-app query log

# Read from SSH server
logviewer --ssh-user admin --ssh-addr "server.com:22" --cmd "tail -n 100 /var/log/app.log" query log

# Read from Kubernetes pod
logviewer --k8s-namespace default --k8s-container my-pod query log
```

## Time Filtering

Control the time window for log queries:

```bash
# Relative time (recommended)
logviewer -i ctx --last 10m query log    # Last 10 minutes
logviewer -i ctx --last 1h query log     # Last hour
logviewer -i ctx --last 24h query log    # Last 24 hours
logviewer -i ctx --last 7d query log     # Last 7 days

# Absolute time range
logviewer -i ctx --from "2025-01-15T10:00:00Z" --to "2025-01-15T11:00:00Z" query log

# Combine with size limit
logviewer -i ctx --last 1h --size 50 query log
```

Supported duration units: `s` (seconds), `m` (minutes), `h` (hours), `d` (days)

## Field Filtering

Filter logs by extracted fields:

```bash
# Single field
logviewer -i ctx -f level=ERROR query log

# Multiple fields (AND logic)
logviewer -i ctx -f level=ERROR -f service=payment query log

# Discover available fields first
logviewer -i ctx query field
```

### Filter Operators

The `-f` flag supports comparison and pattern operators:

```bash
# Equality (default)
logviewer -i ctx -f level=ERROR query log

# Not equal
logviewer -i ctx -f "level!=DEBUG" query log

# Comparison operators
logviewer -i ctx -f "latency_ms>1000" query log      # Greater than
logviewer -i ctx -f "latency_ms>=500" query log      # Greater or equal
logviewer -i ctx -f "latency_ms<100" query log       # Less than
logviewer -i ctx -f "status_code<=299" query log     # Less or equal

# Regex matching
logviewer -i ctx -f "message~=.*timeout.*" query log     # Matches regex
logviewer -i ctx -f "message!~=.*success.*" query log    # Does not match regex
```

| Operator | Description | Example |
|----------|-------------|---------|
| `=` | Equals | `level=ERROR` |
| `!=` | Not equals | `level!=DEBUG` |
| `>` | Greater than | `latency_ms>1000` |
| `>=` | Greater or equal | `latency_ms>=500` |
| `<` | Less than | `latency_ms<100` |
| `<=` | Less or equal | `status_code<=299` |
| `~=` | Regex match | `message~=.*error.*` |
| `!~=` | Regex not match | `message!~=.*success.*` |

## Complex Queries

For complex filtering with boolean logic, use the `-q` / `--query` flag:

```bash
# OR logic
logviewer -i ctx -q "level=ERROR OR level=WARN" query log

# AND logic
logviewer -i ctx -q "level=ERROR AND service=payment" query log

# NOT logic
logviewer -i ctx -q "NOT level=DEBUG" query log

# Parentheses for grouping
logviewer -i ctx -q "(level=ERROR OR level=WARN) AND service=api" query log

# Combine with comparison operators
logviewer -i ctx -q "latency_ms>=500 AND latency_ms<2000" query log

# Check field existence
logviewer -i ctx -q "exists(trace_id)" query log
logviewer -i ctx -q "exists(trace_id) AND level=ERROR" query log
```

### Symbolic Operators

You can use symbolic operators instead of keywords:

```bash
# These are equivalent
logviewer -i ctx -q "level=ERROR OR level=WARN" query log
logviewer -i ctx -q "level=ERROR || level=WARN" query log

logviewer -i ctx -q "level=ERROR AND service=api" query log
logviewer -i ctx -q "level=ERROR && service=api" query log
```

| Keyword | Symbol | Description |
|---------|--------|-------------|
| `AND` | `&&` | Both conditions must match |
| `OR` | `\|\|` | Either condition must match |
| `NOT` | — | Negate the condition |

### Combining -f and -q

The `-f` and `-q` flags can be combined. All conditions are ANDed together:

```bash
# -f filters combined with -q expression
logviewer -i ctx -f service=payment -q "level=ERROR OR latency_ms>1000" query log
```

## Output Formatting

### Custom Templates

Use Go templates for custom output:

```bash
# Simple message only
logviewer -i ctx --format "{{.Message}}" query log

# With timestamp
logviewer -i ctx --format "{{.Timestamp.Format \"15:04:05\"}} {{.Message}}" query log

# Multi-line with fields
logviewer -i ctx --format "[{{.Timestamp.Format \"15:04:05\"}}] {{.Level}}\n{{.Message}}" query log
```

See [[Templates]] for all available template functions.

### Output Modes

```bash
# Default: formatted output to terminal
logviewer -i ctx query log

# Save to file
logviewer -i ctx query log > logs.txt

# Pipe to other tools
logviewer -i ctx query log | grep "error" | wc -l
```

## Result Limiting

```bash
# Limit number of results
logviewer -i ctx --size 100 query log

# Default is 200 for most backends
```

## Real-Time Tailing

Continuously poll for new logs:

```bash
# Refresh every 2 seconds
logviewer -i ctx --refresh 2s query log

# Refresh every 5 seconds with field filter
logviewer -i ctx --refresh 5s -f level=ERROR query log
```

## Multi-Context Search

Query multiple contexts and merge results:

```bash
# Query dev, staging, and prod
logviewer -i app-dev -i app-staging -i app-prod query log --last 10m

# Results are merged and sorted by timestamp
# Each entry includes ContextID to identify source
```

See [[Multi-Context-Search]] for details.

## Context Variables

Pass dynamic values to contexts with variables:

```bash
# Pass a variable
logviewer -i user-logs --var "userId=12345" query log

# Multiple variables
logviewer -i user-logs --var "userId=12345" --var "env=prod" query log
```

See [[Variables]] for configuration details.

## Search Inheritance

Inherit search configurations on-the-fly:

```bash
# Apply a named search pattern
logviewer -i ctx --inherits pretty-print query log

# Multiple inherits
logviewer -i ctx --inherits json-format --inherits error-highlight query log
```

## Common Patterns

### Debugging Errors

```bash
# Find recent errors
logviewer -i app --last 30m -f level=ERROR query log

# Get error count
logviewer -i app --last 1h -f level=ERROR query log | wc -l

# Save errors to file
logviewer -i app --last 1h -f level=ERROR query log > errors.txt
```

### Following a Request

```bash
# Filter by request/trace ID
logviewer -i app -f requestId=abc-123 query log
logviewer -i app -f traceId=xyz-789 query log
```

### Cross-Environment Comparison

```bash
# Query same app across environments
logviewer -i app-dev -i app-prod --last 10m -f level=ERROR query log
```

### Log Analysis Pipeline

```bash
# Count errors by type
logviewer -i app --last 1h query log | grep "ERROR" | sort | uniq -c | sort -rn

# Extract specific patterns
logviewer -i app query log | grep -oP 'userId=\K\d+' | sort -u
```

## Global Flags

| Flag | Description |
|------|-------------|
| `-c, --config` | Path to config file |
| `-i, --context-id` | Context to query (repeatable) |
| `--last` | Time duration (e.g., "10m", "1h") |
| `--from`, `--to` | Absolute time range |
| `--size` | Max results to return |
| `-f, --field` | Field filter with operators (repeatable) |
| `-q, --query` | Complex query with boolean logic |
| `--format` | Output template |
| `--refresh` | Poll interval for tailing |
| `--var` | Context variable (repeatable) |
| `--inherits` | Search to inherit (repeatable) |

Run `logviewer --help` for complete flag list.

## Next Steps

- [[Configuration]] - Set up configuration file
- [[Field-Extraction]] - Extract fields from logs
- [[Templates]] - Advanced output formatting
- [[Backends]] - Backend-specific options
