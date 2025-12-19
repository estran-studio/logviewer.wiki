# Troubleshooting

This page covers common issues and their solutions.

## Configuration Issues

### "Config file not found"

LogViewer can't locate your configuration file.

**Solutions**:

```bash
# Check if config exists
ls ~/.logviewer/config.yaml

# Specify explicit path
logviewer -c /path/to/config.yaml -i context query log

# Use environment variable
export LOGVIEWER_CONFIG=/path/to/config.yaml
logviewer -i context query log
```

### "Context not found"

The specified context doesn't exist in your configuration.

**Solutions**:

```bash
# List available contexts
logviewer context list

# Check context name (case-sensitive)
grep -A1 "contexts:" config.yaml
```

### "Client missing required option"

A client is missing required configuration (e.g., URL for Splunk).

**Example error**:
```
client 'my-splunk' (splunk) missing required option 'url'
```

**Solution**: Check your client configuration:

```yaml
clients:
  my-splunk:
    type: splunk
    options:
      url: https://splunk.example.com:8089  # Required!
      token: ${SPLUNK_TOKEN}
```

Required options by type:
| Type | Required Options |
|------|------------------|
| `splunk` | `url` |
| `opensearch`, `kibana` | `endpoint` |
| `ssh` | `addr` |
| Others | See [[Backends]] |

## Query Issues

### "No logs returned"

Your query returned empty results.

**Causes and solutions**:

1. **Time range too narrow**:
   ```bash
   # Try a larger window
   logviewer -i ctx --last 24h query log
   ```

2. **Incorrect field filter**:
   ```bash
   # Test without filters first
   logviewer -i ctx --last 1h query log

   # Then add filters one by one
   logviewer -i ctx --last 1h -f level=ERROR query log
   ```

3. **Field doesn't exist**:
   ```bash
   # Discover available fields
   logviewer -i ctx query field
   ```

4. **Context points to empty data**:
   - Verify the log source has data
   - Check index/namespace/pod names are correct

### "Timestamp shows 00:00:00"

Timestamps aren't being parsed correctly.

**Cause**: The `timestampRegex` doesn't match your log format.

**Solution**: Test your regex:

```bash
# See raw logs without extraction
logviewer -i ctx --size 5 query log

# Compare to your timestampRegex pattern
# Test at regex101.com with Go flavor
```

Common timestamp patterns:
```yaml
# ISO: 2025-01-15 10:30:45.123
timestampRegex: '^(\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2}(\.\d+)?)'

# Syslog: Jan 15 10:30:45
timestampRegex: '^(\w{3}\s+\d+\s+\d{2}:\d{2}:\d{2})'

# Unix timestamp
timestampRegex: '^(\d{10,13})'
```

### "Field extraction not working"

Fields aren't being extracted from logs.

**Common causes**:

1. **Wrong regex syntax**: Use `(?P<name>...)` not `(?<name>...)`
   ```yaml
   # Correct
   groupRegex: '(?P<level>INFO|ERROR)'

   # Wrong (JavaScript syntax)
   groupRegex: '(?<level>INFO|ERROR)'
   ```

2. **Regex doesn't match**: Test at [regex101.com](https://regex101.com) with Go flavor

3. **Missing field extraction config**: Ensure `fieldExtraction` is in the search config

**Debug steps**:
```bash
# Check what's being extracted
logviewer -i ctx query field

# Test with explicit regex
logviewer --cmd "head -n 10 /var/log/app.log" --fields-regex '(?P<level>INFO|ERROR)' query field
```

### "Template error"

Output template has syntax errors.

**Common causes**:

1. **Undefined field**: Access fields safely
   ```yaml
   # May error if field doesn't exist
   {{.Level}}

   # Safe access
   {{.Field "level"}}
   ```

2. **Quote escaping**: In YAML, escape internal quotes
   ```yaml
   template: '{{.Timestamp.Format "15:04:05"}}'
   ```

3. **Syntax error**: Check Go template syntax

## Connection Issues

### Kubernetes: "Unable to connect to cluster"

**Solutions**:

```bash
# Verify kubeconfig is valid
kubectl --kubeconfig=~/.kube/config get pods

# Check context uses correct kubeconfig
cat config.yaml | grep kubeConfig
```

### SSH: "Connection refused" / "Permission denied"

**Solutions**:

```bash
# Test SSH connection directly
ssh -i ~/.ssh/id_rsa user@host -p 22

# Check config
cat config.yaml | grep -A5 "type: ssh"
```

Common issues:
- Wrong port (default SSH is 22)
- Private key permissions (`chmod 600 ~/.ssh/id_rsa`)
- Key not in authorized_keys on server

### Docker: "Cannot connect to Docker daemon"

**Solutions**:

```bash
# Check Docker is running
docker ps

# Verify socket path
ls /var/run/docker.sock

# Check permissions
sudo chmod 666 /var/run/docker.sock
```

### Splunk: "401 Unauthorized"

**Solutions**:

```bash
# Check token is set
echo $SPLUNK_TOKEN

# Verify token format in config
cat config.yaml | grep token
```

### OpenSearch: "Connection refused"

**Solutions**:

```bash
# Test endpoint directly
curl -u user:pass http://localhost:9200

# Check endpoint in config includes protocol
# Wrong: localhost:9200
# Correct: http://localhost:9200
```

## Debug Tips

### Enable verbose output

Currently, LogViewer doesn't have a verbose flag, but you can redirect stderr:

```bash
logviewer -i ctx query log 2>debug.log
```

### Test incrementally

```bash
# 1. Start with minimal query
logviewer -i ctx --size 5 query log

# 2. Add time range
logviewer -i ctx --size 5 --last 1h query log

# 3. Add field filter
logviewer -i ctx --size 5 --last 1h -f level=ERROR query log

# 4. Add formatting
logviewer -i ctx --size 5 --last 1h -f level=ERROR --format "{{.Message}}" query log
```

### Verify regex patterns

```bash
# Test with small sample
logviewer --cmd "head -n 20 /var/log/app.log" query field

# Try different regex
logviewer --cmd "head -n 20 /var/log/app.log" --fields-regex 'YOUR_REGEX' query field
```

### Check configuration loading

```bash
# List contexts to verify config is loaded
logviewer context list

# Check specific context exists
logviewer context list | grep "my-context"
```

## Getting Help

If you can't resolve an issue:

1. **Search existing issues**: [GitHub Issues](https://github.com/bascanada/logviewer/issues)
2. **Open a new issue**: Include:
   - LogViewer version (`logviewer --version`)
   - Relevant config (redact sensitive data)
   - Full error message
   - Steps to reproduce
3. **Community discussions**: [GitHub Discussions](https://github.com/bascanada/logviewer/discussions)

## Next Steps

- [[FAQ]] - Frequently asked questions
- [[Configuration]] - Configuration reference
- [[Backends]] - Backend-specific troubleshooting
