# Configuration

LogViewer uses YAML or JSON configuration files to define log sources (clients), reusable search patterns (searches), and named query configurations (contexts).

## Quick Start: Interactive Wizard

The fastest way to create a configuration:

```bash
logviewer configure
```

This interactive wizard guides you through setting up your first log source and saves to `~/.logviewer/config.yaml`.

## Config File Location

LogViewer looks for configuration in this order:

1. **Explicit path**: `-c, --config /path/to/config.yaml`
2. **Environment variable**: `LOGVIEWER_CONFIG`
3. **Default location**: `~/.logviewer/config.yaml`

## Config File Structure

A configuration file has three main sections:

```yaml
# 1. Clients: Define how to connect to log sources
clients:
  my-splunk:
    type: splunk
    options:
      url: https://splunk.example.com:8089
      token: ${SPLUNK_TOKEN}

  my-k8s:
    type: k8s
    options:
      kubeConfig: ~/.kube/config

# 2. Searches: Reusable search patterns and formatting
searches:
  spring-boot-format:
    fieldExtraction:
      groupRegex: '.*(?P<level>INFO|WARN|ERROR|DEBUG).*'
    printerOptions:
      template: '[{{.Timestamp.Format "15:04:05"}}] {{.Field "level"}} {{.Message}}'

# 3. Contexts: Named configurations combining client + search
contexts:
  prod-api-logs:
    description: "Production API service logs"
    client: my-splunk
    searchInherit: ["spring-boot-format"]
    search:
      options:
        index: production
      fields:
        service: api-gateway
```

## Clients

Clients define connections to log sources. Each client has a `type` and `options`:

| Type | Description | Required Options |
|------|-------------|------------------|
| `local` | Local commands | (none) |
| `ssh` | Remote commands via SSH | `addr`, `user` |
| `k8s` | Kubernetes pods | `kubeConfig` (optional) |
| `docker` | Docker containers | `host` (optional) |
| `splunk` | Splunk Enterprise/Cloud | `url` |
| `opensearch` | OpenSearch/Elasticsearch | `endpoint` |
| `kibana` | Kibana | `endpoint` |
| `cloudwatch` | AWS CloudWatch | `region` |

See [[Backends]] for detailed configuration of each client type.

## Searches

Searches define reusable patterns for field extraction and output formatting:

```yaml
searches:
  json-logs:
    fieldExtraction:
      json: true
      jsonMessageKey: msg
      jsonLevelKey: level
      jsonTimestampKey: ts

  custom-format:
    printerOptions:
      template: '{{.Timestamp.Format "15:04:05"}} [{{.Level}}] {{.Message}}'
      messageRegex: '^.*:\s*(.*)$'
```

See [[Field-Extraction]] and [[Templates]] for details.

## Contexts

Contexts combine a client with search settings to create a named query configuration:

```yaml
contexts:
  my-app-logs:
    description: "My application logs"
    client: my-splunk           # Which client to use
    searchInherit:              # Inherit from named searches
      - json-logs
      - custom-format
    search:                     # Context-specific settings
      fields:
        app: my-application
      options:
        index: app-logs
      range:
        last: 1h
```

### Filters in Config

Define filters directly in context configuration:

```yaml
contexts:
  # Simple filter
  error-logs:
    client: my-splunk
    search:
      filter:
        field: level
        value: ERROR

  # Filter with operator
  slow-requests:
    client: my-splunk
    search:
      filter:
        field: latency_ms
        op: gt              # gt, gte, lt, lte, equals, match, regex, wildcard, exists
        value: "1000"

  # Negated filter (NOT)
  non-debug-logs:
    client: my-splunk
    search:
      filter:
        field: level
        op: match
        value: DEBUG
        negate: true        # Excludes matching logs

  # Boolean logic with nested filters
  critical-events:
    client: my-splunk
    search:
      filter:
        logic: or           # and, or, not
        filters:
          - field: level
            value: ERROR
          - field: latency_ms
            op: gt
            value: "1000"

  # Complex nested filter
  errors-not-payment:
    client: my-splunk
    search:
      filter:
        logic: and
        filters:
          - field: level
            value: ERROR
          - logic: not
            filters:
              - field: service
                value: payment-service
```

Available filter operators:

| Operator | Description |
|----------|-------------|
| `equals` | Exact match (default) |
| `match` | Text search (analyzed) |
| `gt` | Greater than |
| `gte` | Greater or equal |
| `lt` | Less than |
| `lte` | Less or equal |
| `regex` | Regular expression |
| `wildcard` | Wildcard pattern |
| `exists` | Field exists |

### Using Contexts

```bash
# Query using a context
logviewer -i my-app-logs query log

# Override settings from CLI
logviewer -i my-app-logs --last 30m -f level=ERROR query log

# Query multiple contexts
logviewer -i context1 -i context2 query log
```

## Dynamic Values

### Environment Variables

Use `${VAR_NAME}` syntax:

```yaml
clients:
  splunk:
    type: splunk
    options:
      url: ${SPLUNK_URL}
      token: ${SPLUNK_TOKEN}
```

### Go Templates in Options

Use Go templates for dynamic command construction:

```yaml
contexts:
  app-logs:
    client: local
    search:
      options:
        cmd: 'tail -n {{or .Size.Value 200}} /var/log/app.log'
```

Available template variables:
- `.Size.Value` - Number of results requested
- `.Range.Last.Value` - Duration like "10m", "1h"
- `.Range.Gte.Value`, `.Range.Lte.Value` - Time boundaries

See [[Variables]] for context-specific variables.

## Multiple Config Files

LogViewer can merge multiple configuration files.

### Using Environment Variable

```bash
# Colon-separated on macOS/Linux
export LOGVIEWER_CONFIG="base.yaml:overrides.yaml"

# Semicolon-separated on Windows
set LOGVIEWER_CONFIG=base.yaml;overrides.yaml
```

### Drop-in Directory

Place additional files in `~/.logviewer/configs/`:

```
~/.logviewer/
├── config.yaml           # Main config
└── configs/
    ├── work.yaml         # Work-specific contexts
    └── personal.yaml     # Personal contexts
```

All `.yaml` and `.yml` files are automatically loaded and merged.

### Merge Behavior

- Maps (`clients`, `searches`, `contexts`) are merged by key
- Later files override earlier ones for duplicate keys
- Useful for separating work/personal configurations

## Current Context

Set a default context to avoid specifying `-i` every time:

```bash
# Set default context
logviewer context use my-app-logs

# Now queries use this context by default
logviewer query log
```

The selection is saved in `~/.logviewer/state.yaml`.

## Validation

LogViewer validates your configuration on load:

- Required client options (e.g., `url` for Splunk)
- Context references to existing clients
- Search inheritance references

Common validation errors:
```
client 'my-splunk' (splunk) missing required option 'url'
context 'app-logs' references unknown client 'nonexistent'
```

## Next Steps

- [[Backends]] - Detailed setup for each log source type
- [[Field-Extraction]] - Extract structured fields from logs
- [[Templates]] - Customize output formatting
- [[Variables]] - Add dynamic parameters to contexts
