# Backends

LogViewer supports multiple log backends. This page documents the configuration and usage for each.

## Backend Types

| Backend | Type | Native Query | Best For |
|---------|------|--------------|----------|
| Local/SSH | `local`, `ssh` | No | Local files, remote servers |
| Kubernetes | `k8s` | No | Pod logs |
| Docker | `docker` | No | Container logs |
| OpenSearch | `opensearch` | Lucene | Indexed logs |
| Splunk | `splunk` | SPL | Enterprise log management |
| CloudWatch | `cloudwatch` | Insights | AWS applications |

---

## Local Commands

Execute local commands to read log files.

### CLI Usage

```bash
logviewer --cmd "tail -n 100 /var/log/app.log" query log
```

### Configuration

```yaml
clients:
  local:
    type: local

contexts:
  app-logs:
    client: local
    search:
      options:
        cmd: 'tail -n {{or .Size.Value 200}} /var/log/app.log'
```

### High-Performance Mode with hl

When [hl](https://github.com/pamburus/hl) is installed, LogViewer can use it for significantly faster log filtering. Instead of using `cmd`, specify `paths` to enable hl:

```yaml
clients:
  local-hl:
    type: local
    options:
      paths:
        - /var/log/app.log
        - /var/log/app.*.log
      cmd: 'cat /var/log/app.log'  # Fallback if hl is not available
```

See [[HL-Integration]] for details.

### Shell Configuration

By default:
- **Windows**: Uses `powershell -Command`
- **Linux/macOS**: Uses `sh -c`

Override with `shell` option:

```yaml
contexts:
  # Windows CMD
  windows-legacy:
    client: local
    search:
      options:
        shell: ["cmd", "/C"]
        cmd: 'type C:\logs\app.log'

  # Git Bash on Windows
  git-bash:
    client: local
    search:
      options:
        shell: ["C:\\Program Files\\Git\\bin\\bash.exe", "-c"]
        cmd: 'tail -n 100 /c/logs/app.log'
```

---

## SSH

Execute commands on remote servers via SSH.

### CLI Usage

```bash
logviewer --ssh-user admin --ssh-addr "server.com:22" --cmd "tail -n 100 /var/log/app.log" query log
```

### Configuration

```yaml
clients:
  remote-server:
    type: ssh
    options:
      addr: server.example.com:22
      user: admin
      privateKey: ~/.ssh/id_rsa
      disablePTY: false  # Set true for some network devices

contexts:
  server-logs:
    client: remote-server
    search:
      options:
        cmd: 'tail -n {{or .Size.Value 200}} /var/log/app.log'
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `addr` | SSH address (host:port) | Required |
| `user` | SSH username | Required |
| `privateKey` | Path to private key | `~/.ssh/id_rsa` |
| `disablePTY` | Disable PTY allocation | `false` |
| `paths` | File paths for hl-based filtering | - |
| `preferNativeDriver` | Force native mode, skip hl | `false` |

### High-Performance Mode with hl

When [hl](https://github.com/pamburus/hl) is installed on the remote server, LogViewer can use it for server-side filtering. This significantly reduces network transfer for large log files:

```yaml
clients:
  remote-server-hl:
    type: ssh
    options:
      addr: server.example.com:22
      user: admin
      privateKey: ~/.ssh/id_rsa
      disablePTY: true
      paths:
        - /var/log/app.log
      cmd: 'cat /var/log/app.log'  # Fallback if hl is not on remote
```

LogViewer automatically detects if hl is available on the remote server and uses it when possible. If hl is not found, it falls back to the `cmd` option.

See [[HL-Integration]] for details.

---

## Kubernetes

Read logs from Kubernetes pods.

### CLI Usage

```bash
logviewer --k8s-namespace production --k8s-container my-app-pod query log
```

### Configuration

```yaml
clients:
  k8s-prod:
    type: k8s
    options:
      kubeConfig: ~/.kube/config  # Optional, uses default if omitted

contexts:
  api-logs:
    client: k8s-prod
    search:
      options:
        namespace: production
        pod: api-gateway-*        # Supports wildcards
        container: api            # Optional, for multi-container pods
        timestamp: true           # Include K8s timestamps
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `kubeConfig` | Path to kubeconfig | Default kubeconfig |
| `namespace` | Kubernetes namespace | Required in context |
| `pod` | Pod name or pattern | Required in context |
| `container` | Container name | First container |
| `timestamp` | Include K8s timestamps | `false` |

### Environment Variable Support

```yaml
contexts:
  dynamic-pod:
    client: k8s-prod
    search:
      options:
        namespace: production
        pod: "${POD_NAME}"
```

---

## Docker

Read logs from Docker containers.

### CLI Usage

```bash
# Local Docker
logviewer --docker-container my-app query log

# Remote Docker via SSH
logviewer --docker-host "ssh://user@host:22" --docker-container my-app query log

# Docker Compose service
logviewer --docker-service api --docker-project my-project query log
```

### Configuration

```yaml
clients:
  local-docker:
    type: docker
    options:
      host: unix:///var/run/docker.sock

  remote-docker:
    type: docker
    options:
      host: ssh://user@remote-host:22

contexts:
  app-container:
    client: local-docker
    search:
      options:
        container: my-app-container
        showStdout: true
        showStderr: true
        timestamps: true

  compose-service:
    client: local-docker
    search:
      options:
        service: api              # Docker Compose service name
        project: my-project       # Optional project filter
        showStdout: true
        showStderr: true
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `host` | Docker host URL | `$DOCKER_HOST` or default socket |
| `container` | Container ID or name | - |
| `service` | Compose service name | - |
| `project` | Compose project name | - |
| `showStdout` | Include stdout | `true` |
| `showStderr` | Include stderr | `true` |
| `timestamps` | Include timestamps | `false` |
| `details` | Include extra details | `false` |

---

## OpenSearch / Elasticsearch

Query indexed logs from OpenSearch or Elasticsearch.

### CLI Usage

```bash
logviewer --opensearch-endpoint "http://localhost:9200" --elk-index "app-logs-*" --last 10m query log
```

### Configuration

```yaml
clients:
  opensearch:
    type: opensearch
    options:
      endpoint: http://localhost:9200
      # For authentication:
      # endpoint: http://user:password@localhost:9200

contexts:
  app-logs:
    client: opensearch
    search:
      options:
        index: app-logs-*
      fields:
        app: my-application
```

### Native Query (Lucene)

Use native Lucene query syntax:

```yaml
contexts:
  opensearch-native:
    client: opensearch
    search:
      nativeQuery: 'level:ERROR OR level:WARN'
      options:
        index: app-logs

  # Combine native query with filters
  opensearch-filtered:
    client: opensearch
    search:
      nativeQuery: 'message:*timeout* OR message:*connection refused*'
      filter:
        field: app
        value: payment-service
      options:
        index: app-logs
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `endpoint` | OpenSearch URL | Required |
| `index` | Index pattern | Required in context |
| `timestampFormat` | Custom timestamp format (e.g. `2006-01-02 15:04:05`) | RFC3339 |

---

## Splunk

Query logs from Splunk Enterprise or Cloud.

### CLI Usage

```bash
logviewer --splunk-url "https://splunk.example.com:8089" --splunk-index "main" --last 10m query log
```

### Configuration

```yaml
clients:
  splunk:
    type: splunk
    options:
      url: https://splunk.example.com:8089
      token: ${SPLUNK_TOKEN}

contexts:
  app-logs:
    client: splunk
    search:
      options:
        index: main
        fields:               # Additional fields to retrieve
          - requestId
          - userId
```

### Native Query (SPL)

Use native SPL syntax:

```yaml
contexts:
  # Basic SPL
  splunk-native:
    client: splunk
    search:
      nativeQuery: 'index=main sourcetype=httpevent'
      range:
        last: 24h

  # With additional filters
  splunk-filtered:
    client: splunk
    search:
      nativeQuery: 'index=main sourcetype=httpevent'
      filter:
        logic: OR
        filters:
          - field: level
            value: ERROR
          - field: level
            value: WARN
```

### Transforming Commands

Splunk supports aggregation commands:

```yaml
contexts:
  # Stats aggregation
  error-counts:
    client: splunk
    search:
      nativeQuery: 'index=main | stats count by level, app'

  # Time chart
  error-timeline:
    client: splunk
    search:
      nativeQuery: 'index=main | timechart span=1h count by level'
```

Supported transforming commands: `stats`, `chart`, `timechart`, `top`, `rare`, `transaction`, `eventstats`, `streamstats`, `bucket`, `bin`, `predict`, `trendline`, `geostats`, `mstats`, `tstats`, `table`, `fields`

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `url` | Splunk API URL | Required |
| `token` | Authentication token | - |
| `index` | Index to search | Required unless using nativeQuery |
| `fields` | Additional fields to retrieve | - |

---

## AWS CloudWatch

Query logs from AWS CloudWatch Logs.

### CLI Usage

```bash
logviewer --cloudwatch-log-group "/aws/lambda/my-func" --cloudwatch-region "us-east-1" --last 30m query log
```

### Configuration

```yaml
clients:
  cloudwatch:
    type: cloudwatch
    options:
      region: us-east-1
      # For LocalStack:
      # endpoint: http://localhost:4566

contexts:
  lambda-logs:
    client: cloudwatch
    search:
      options:
        logGroupName: /aws/lambda/my-function
        useInsights: true   # Use CloudWatch Insights (default)
```

### Options

| Option | Description | Default |
|--------|-------------|---------|
| `region` | AWS region | Required |
| `endpoint` | Custom endpoint (LocalStack) | AWS default |
| `logGroupName` | Log group to query | Required in context |
| `useInsights` | Use CloudWatch Insights | `true` |

### Authentication

Uses standard AWS credential chain:
- Environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`)
- Shared credentials file (`~/.aws/credentials`)
- IAM role (when running on AWS)

---

## Field Extraction for Text-Based Backends

Local, SSH, Kubernetes, and Docker backends return raw text. Use field extraction to parse structured data:

```yaml
searches:
  spring-boot:
    fieldExtraction:
      timestampRegex: '^(\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2})'
      groupRegex: '.*(?P<level>INFO|WARN|ERROR|DEBUG).*---\s*\[(?P<thread>[^\]]+)\]'

contexts:
  app-logs:
    client: local
    searchInherit: ["spring-boot"]
    search:
      options:
        cmd: 'tail -n 500 /var/log/app.log'
```

See [[Field-Extraction]] for detailed patterns.

## Next Steps

- [[Field-Extraction]] - Extract structured fields
- [[Templates]] - Format output
- [[Configuration]] - Full configuration reference
