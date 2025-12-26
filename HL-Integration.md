# HL Integration

LogViewer integrates with [hl](https://github.com/pamburus/hl), a high-performance log viewer written in Rust, to provide fast filtering for local and SSH-based log sources.

## Overview

When processing large log files (millions of lines), hl can filter logs 10-100x faster than the native Go engine. LogViewer automatically uses hl when:

1. The `paths` option is configured (instead of `cmd`)
2. hl is installed and available in PATH
3. `preferNativeDriver` is not set to `true`

## Installation

### macOS (Homebrew)

```bash
brew install pamburus/tap/hl
```

### Linux

```bash
# Download latest release
curl -sL "https://github.com/pamburus/hl/releases/latest/download/hl-linux-x86_64-musl.tar.gz" | tar xz -C /usr/local/bin
```

### From Source

```bash
cargo install hl
```

See the [hl repository](https://github.com/pamburus/hl) for more installation options.

## Configuration

### Local Backend

```yaml
clients:
  local-hl:
    type: local
    options:
      # Specify paths to enable hl
      paths:
        - /var/log/app.log
        - /var/log/app.*.log    # Glob patterns supported
      # Optional: fallback command if hl is not available
      cmd: 'cat /var/log/app.log'

contexts:
  app-logs:
    client: local-hl
    searchInherit: ["json-extract"]
    search:
      filter:
        field: level
        value: ERROR
```

### SSH Backend

```yaml
clients:
  remote-hl:
    type: ssh
    options:
      addr: server.example.com:22
      user: admin
      privateKey: ~/.ssh/id_rsa
      disablePTY: true           # Recommended for hl
      paths:
        - /var/log/app.log
      cmd: 'cat /var/log/app.log'  # Fallback if hl not on remote

contexts:
  server-logs:
    client: remote-hl
    searchInherit: ["json-extract"]
    search:
      filter:
        field: level
        value: ERROR
```

## Options

| Option | Type | Backend | Description |
|--------|------|---------|-------------|
| `paths` | `[]string` | local, ssh | File paths to read (enables hl) |
| `preferNativeDriver` | `bool` | local, ssh | Force native Go engine, skip hl |
| `cmd` | `string` | local, ssh | Fallback command if hl unavailable |

## How It Works

### Local Mode

When `paths` is configured and hl is available locally:

1. LogViewer builds hl arguments from your search filters
2. Executes `hl` directly with the specified paths
3. Streams filtered output back to LogViewer
4. Skips client-side filtering (already done by hl)

### SSH Hybrid Mode

When `paths` is configured for SSH:

1. LogViewer generates a hybrid shell command that:
   - Checks if hl exists on the remote server
   - Uses hl if available (server-side filtering)
   - Falls back to `cmd` if hl is not found
2. Filtering happens on the remote server when hl is available
3. Client-side filtering is always applied as a safety net

Example hybrid command generated:
```bash
if command -v hl >/dev/null 2>&1; then
  echo "HL_ENGINE=hl" >&2
  hl -P --raw -q 'level=ERROR' /var/log/app.log
else
  echo "HL_ENGINE=cat" >&2
  cat /var/log/app.log
fi
```

## Supported Filters

hl supports the same filter syntax as LogViewer:

| Filter Type | LogViewer Config | hl Query |
|-------------|------------------|----------|
| Equals | `field: level, value: ERROR` | `level=ERROR` |
| Not equals | `field: level, value: DEBUG, negate: true` | `level!=DEBUG` |
| Greater than | `field: latency_ms, op: gt, value: "1000"` | `latency_ms>1000` |
| Less than | `field: latency_ms, op: lt, value: "100"` | `latency_ms<100` |
| Regex | `field: message, op: regex, value: ".*error.*"` | `message~=.*error.*` |
| OR logic | `logic: OR, filters: [...]` | `(level=ERROR OR level=WARN)` |
| AND logic | `logic: AND, filters: [...]` | `(level=ERROR AND app=api)` |

## Performance Comparison

Tested on a 1 million line JSON log file:

| Engine | Filter | Time | Speedup |
|--------|--------|------|---------|
| Native Go | `level=ERROR` | ~45s | 1x |
| hl | `level=ERROR` | ~0.8s | 56x |
| Native Go | Complex filter | ~52s | 1x |
| hl | Complex filter | ~1.2s | 43x |

Performance gains are most significant for:
- Large log files (>100K lines)
- Complex filter expressions
- SSH connections (reduces data transfer)

## Debugging

Enable debug logging to see which engine is being used:

```bash
logviewer -i app-logs --logging-path ./debug.log --logging-level DEBUG query log
```

Example debug output:
```
[DEBUG] using hl engine for local log query, paths=[/var/log/app.log]
[DEBUG] executing hl command: /usr/local/bin/hl [-P --raw -q level=ERROR /var/log/app.log]
```

For SSH, the remote engine is logged:
```
[DEBUG] using hybrid hl command for SSH: if command -v hl >/dev/null...
[DEBUG] remote engine detected: hl
```

## Forcing Native Mode

To disable hl and use the native Go engine:

```yaml
clients:
  local-native:
    type: local
    options:
      paths:
        - /var/log/app.log
      cmd: 'cat /var/log/app.log'
      preferNativeDriver: true   # Force native engine
```

Or compare both engines:

```yaml
contexts:
  # Uses hl (if available)
  app-logs-hl:
    client: local-hl
    search:
      filter:
        field: level
        value: ERROR

  # Always uses native Go engine
  app-logs-native:
    client: local-native
    search:
      filter:
        field: level
        value: ERROR
```

## Limitations

- hl must be installed separately (not bundled with LogViewer)
- For SSH, hl must be installed on the remote server
- Some advanced filter operators may not have hl equivalents
- hl works best with JSON/logfmt formatted logs

## Troubleshooting

### hl not detected

Check that hl is in your PATH:
```bash
which hl
hl --version
```

### SSH hl not working

Verify hl is installed on the remote server:
```bash
ssh user@server "which hl && hl --version"
```

### Filters not applied correctly

Enable debug logging and check the generated hl command. Some complex nested filters may need adjustment.

## Next Steps

- [[Backends]] - Backend configuration reference
- [[Field-Extraction]] - Parse structured data from logs
- [[Configuration]] - Full configuration reference
