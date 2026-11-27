# Frequently Asked Questions

## General

### What is LogViewer?

LogViewer is a unified CLI tool for querying logs from multiple sources (Kubernetes, Docker, Splunk, OpenSearch, CloudWatch, SSH) with a single, consistent interface.

### Why should I use LogViewer instead of native tools?

- **One tool for all sources**: No need to switch between `kubectl logs`, `docker logs`, Splunk CLI, etc.
- **Unified syntax**: Learn one query language, use everywhere
- **Config-driven**: Save complex queries as reusable contexts
- **Cross-source search**: Query multiple sources simultaneously
- **AI integration**: Use with Claude, Copilot, or Gemini via MCP

### Does LogViewer store or send my logs anywhere?

No. LogViewer is a CLI tool that queries your log sources directly and displays results locally. Nothing is stored or transmitted except to your configured log sources.

### Is LogViewer open source?

Yes! LogViewer is licensed under the GNU General Public License v3.0. Contributions are welcome.

## Features

### Can LogViewer tail logs in real-time?

Yes! Use the `--refresh` flag:

```bash
logviewer -i ctx --refresh 2s query log
```

This polls the log source every 2 seconds and displays new entries.

### Can I query multiple log sources at once?

Yes! Use multiple `-i` flags:

```bash
logviewer -i app-prod -i app-staging query log --last 10m
```

Results are merged and sorted by timestamp. See [[Multi-Context-Search]].

### Does LogViewer support native query languages?

Yes! Use the `nativeQuery` field for raw queries:

- **Splunk**: SPL queries (`index=main | stats count by level`)
- **OpenSearch**: Lucene queries (`level:ERROR OR level:WARN`)
- **CloudWatch**: Insights queries

See [[Backends]] for syntax examples.

### Can I pipe LogViewer output to other tools?

Absolutely! LogViewer outputs to stdout:

```bash
# Pipe to grep
logviewer -i ctx query log | grep "error"

# Pipe to jq (with JSON format)
logviewer -i ctx --format "{{json .}}" query log | jq '.message'

# Save to file
logviewer -i ctx query log > logs.txt

# Count errors
logviewer -i ctx -f level=ERROR query log | wc -l
```

## Configuration

### Where does LogViewer look for configuration?

In order of precedence:
1. `-c, --config` flag
2. `LOGVIEWER_CONFIG` environment variable
3. `~/.logviewer/config.yaml`

### Can I use multiple config files?

Yes! Either:
- Use colon-separated paths in `LOGVIEWER_CONFIG`: `export LOGVIEWER_CONFIG="base.yaml:overrides.yaml"`
- Use the drop-in directory: `~/.logviewer/configs/*.yaml`

See [[Configuration]] for details.

### What's the difference between `searchInherit` and inline config?

`searchInherit` lets you reuse common settings across contexts:

```yaml
searches:
  common-format:
    printerOptions:
      template: "{{.Timestamp.Format \"15:04:05\"}} {{.Message}}"

contexts:
  app-logs:
    searchInherit: ["common-format"]  # Reuse template
    search:
      options:
        cmd: "tail app.log"
```

Inline config is specific to one context. Use `searchInherit` for shared settings.

### How do I set a default context?

```bash
logviewer context use my-app-logs
```

Now commands without `-i` use this context. The selection is saved in `~/.logviewer/state.yaml`.

## Authentication

### How do I authenticate to Splunk?

Pass the auth token in your client config:

```yaml
clients:
  splunk:
    type: splunk
    options:
      url: https://splunk.example.com:8089
      token: ${SPLUNK_TOKEN}  # Or hard-code it (less secure)
```

### How do I authenticate to CloudWatch?

LogViewer uses the standard AWS credential chain:
- Environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`)
- Shared credentials file (`~/.aws/credentials`)
- IAM role (when running on AWS)

### How do I authenticate to Kubernetes?

LogViewer uses your kubeconfig file (same as kubectl):

```yaml
clients:
  k8s:
    type: k8s
    options:
      kubeConfig: ~/.kube/config  # Optional, uses default
```

### How do I authenticate to OpenSearch?

Include credentials in the endpoint URL:

```yaml
clients:
  opensearch:
    type: opensearch
    options:
      endpoint: http://user:password@localhost:9200
```

### How do I use SSH with key-based auth?

```yaml
clients:
  ssh:
    type: ssh
    options:
      addr: server.com:22
      user: admin
      privateKey: ~/.ssh/id_rsa  # Default location
```

## Kubernetes

### How do I query multiple namespaces?

Create multiple contexts:

```yaml
contexts:
  k8s-ns1:
    client: k8s
    search:
      options:
        namespace: namespace1
        pod: my-app-*

  k8s-ns2:
    client: k8s
    search:
      options:
        namespace: namespace2
        pod: my-app-*
```

Then query both:

```bash
logviewer -i k8s-ns1 -i k8s-ns2 query log
```

### Can I query by pod name pattern?

Yes, use wildcards:

```yaml
search:
  options:
    pod: my-app-*  # Matches my-app-abc123, my-app-xyz789, etc.
```

## Docker

### Can I query Docker Compose services?

Yes! Use the `service` option:

```yaml
contexts:
  api-service:
    client: docker
    search:
      options:
        service: api
        project: my-project  # Optional
```

### Can I query remote Docker hosts?

Yes, using SSH:

```yaml
clients:
  remote-docker:
    type: docker
    options:
      host: ssh://user@remote-host:22
```

## Field Extraction

### Why aren't my fields being extracted?

Common causes:
1. Wrong regex syntax: Use `(?P<name>...)` not `(?<name>...)`
2. Regex doesn't match your log format
3. Field extraction config is missing

Debug with:
```bash
logviewer -i ctx query field  # See what's extracted
```

See [[Troubleshooting]] for more details.

### What's the difference between groupRegex and kvRegex?

- **groupRegex**: Extracts named fields from fixed positions using `(?P<name>...)`
- **kvRegex**: Extracts key=value pairs scattered throughout the message

Use both together for comprehensive extraction. See [[Field-Extraction]].

## MCP / AI Integration

### What is MCP?

Model Context Protocol (MCP) is a standard for connecting AI assistants to external tools. LogViewer implements MCP, allowing AI agents like Claude to query your logs directly.

### How do I use LogViewer with Claude?

1. Start the MCP server: `logviewer mcp --config /path/to/config.yaml`
2. Configure Claude Desktop to connect to it
3. Ask Claude to investigate logs naturally

See [[MCP-Integration]] for setup details.

### What tools does the MCP server expose?

- `list_contexts`: Discover available log sources
- `get_context_details`: Get context configuration
- `get_fields`: Discover searchable fields
- `query_logs`: Fetch log entries

### How should AI agents use LogViewer?

See the [[LLM-Usage-Guide]] for best practices:
1. Discover contexts first
2. Start with broad queries
3. Refine using field filters
4. Follow trace IDs for distributed systems

## Contributing

### How can I contribute?

LogViewer is open source! You can:
- Report bugs or request features via [GitHub Issues](https://github.com/estran-studio/logviewer/issues)
- Submit pull requests
- Improve documentation
- Share your use cases in [GitHub Issues](https://github.com/estran-studio/logviewer/issues)

### How do I request a new backend?

Open a [GitHub Issue](https://github.com/estran-studio/logviewer/issues) with:
- The log source type you need
- How you currently access those logs
- Any API documentation links

## Next Steps

- [[Home]] - Documentation home
- [[Troubleshooting]] - Common issues
- [[Configuration]] - Full configuration reference
