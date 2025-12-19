# Field Extraction

LogViewer can extract structured fields from unstructured log lines using regex patterns. This is essential for text-based backends (local, SSH, Docker, Kubernetes) that don't have native field support.

## Why Field Extraction?

Turn this raw log line:
```
2025-08-22 10:01:19.200  ERROR 18748 --- [nio-8080-exec-7] com.example.service.PaymentService : Payment failed for order ID: 12345
```

Into searchable fields:
- `level=ERROR`
- `thread=nio-8080-exec-7`
- `class=com.example.service.PaymentService`
- `ID=12345`

Now you can filter: `logviewer -i app -f level=ERROR -f ID=12345 query log`

## Configuration

Field extraction is configured in the `fieldExtraction` section of a search:

```yaml
searches:
  spring-boot-logs:
    fieldExtraction:
      timestampRegex: '^(\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2}(\.\d+)?)'
      groupRegex: '.*(?P<level>INFO|WARN|ERROR|DEBUG).*---\s*\[(?P<thread>[^\]]+)\]\s+(?P<class>[\w.$-]+)\s+:'
      kvRegex: '([A-Z]{2,}):\s([^\s,]+)'

contexts:
  app-logs:
    client: local
    searchInherit: ["spring-boot-logs"]
    search:
      options:
        cmd: 'tail -n 500 /var/log/app.log'
```

## Regex Types

### 1. timestampRegex

Extracts timestamps from log lines. The first capture group is parsed as the timestamp.

```yaml
fieldExtraction:
  # ISO-style: 2025-01-15 10:30:45.123
  timestampRegex: '^(\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2}(\.\d+)?)'

  # Apache-style: [15/Jan/2025:10:30:45 +0000]
  timestampRegex: '\[(\d{2}/\w{3}/\d{4}:\d{2}:\d{2}:\d{2}[^\]]*)\]'

  # Unix timestamp: 1705318245
  timestampRegex: '^(\d{10,13})'
```

Supported timestamp formats:
- RFC3339: `2025-01-15T10:30:45Z`
- Date-space-time: `2025-01-15 10:30:45.123`
- Unix epoch (seconds or milliseconds)

The timestamp is removed from the message after extraction.

### 2. groupRegex

Extracts named fields using Go's named capture group syntax: `(?P<fieldname>pattern)`

```yaml
fieldExtraction:
  # Extract level, thread, and class
  groupRegex: '.*(?P<level>INFO|WARN|ERROR|DEBUG).*---\s*\[(?P<thread>[^\]]+)\]\s+(?P<class>[\w.$-]+)\s+:'

  # Extract HTTP method and path
  groupRegex: '(?P<method>GET|POST|PUT|DELETE)\s+(?P<path>/[^\s]+)'

  # Extract IP address
  groupRegex: '(?P<ip>\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})'
```

Field names become searchable and accessible in templates:
```bash
logviewer -i app -f level=ERROR query log
logviewer -i app --format "{{.Field \"thread\"}}: {{.Message}}" query log
```

### 3. kvRegex

Extracts key-value pairs scattered throughout the log message.

```yaml
fieldExtraction:
  # Standard key=value
  kvRegex: '(\w+)=(".*?"|[^\s,{}]+)'

  # Key: value (colon-separated)
  kvRegex: '([A-Z][a-zA-Z]+):\s*([^\s,]+)'

  # Both patterns
  kvRegex: '([A-Za-z_]+)[=:]\s*(".*?"|[^\s,{}]+)'
```

Example log line:
```
Processing request userId=12345 orderId=ABC-789 status=pending
```

Extracted fields: `userId=12345`, `orderId=ABC-789`, `status=pending`

### 4. JSON Extraction

For JSON-formatted logs, enable native parsing:

```yaml
fieldExtraction:
  json: true
  jsonMessageKey: message     # Default: "message"
  jsonLevelKey: level         # Default: "level"
  jsonTimestampKey: timestamp # Default: "timestamp"
```

Example JSON log:
```json
{"timestamp":"2025-01-15T10:30:45Z","level":"ERROR","message":"Payment failed","userId":12345,"orderId":"ABC-789"}
```

All JSON fields become searchable: `userId`, `orderId`, etc.

**Nested JSON**: Fields are flattened with dot notation:
```json
{"user":{"id":123,"name":"alice"}}
```
Becomes: `user.id=123`, `user.name=alice`

## Combining Regex Types

You can use multiple extraction methods together:

```yaml
fieldExtraction:
  # Extract timestamp first
  timestampRegex: '^(\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2})'
  # Extract structured fields from fixed positions
  groupRegex: '\[(?P<level>\w+)\]\s*\[(?P<component>\w+)\]'
  # Extract any key=value pairs
  kvRegex: '(\w+)=([^\s,]+)'
```

Processing order:
1. Timestamp extraction and removal
2. Group regex extraction
3. Key-value extraction

## Testing Patterns

### Discover Extracted Fields

```bash
# See what fields are extracted
logviewer -i app query field

# Output:
# level
#   ERROR
#   INFO
#   WARN
# thread
#   nio-8080-exec-1
#   nio-8080-exec-7
```

### Test with Sample Data

```bash
# Use a small sample first
logviewer --cmd "head -n 10 /var/log/app.log" query field

# Test specific regex
logviewer --cmd "head -n 10 /var/log/app.log" --fields-regex '(?P<level>INFO|ERROR)' query field
```

### Debug Extraction

If fields aren't being extracted:

1. Check the regex syntax uses `(?P<name>...)` not `(?<name>...)`
2. Test the regex at [regex101.com](https://regex101.com) with Go flavor
3. Ensure the pattern matches your actual log format
4. Use `query field` to see what's being extracted

## Common Patterns

### Spring Boot / Java

```yaml
fieldExtraction:
  timestampRegex: '^(\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2}(\.\d+)?)'
  groupRegex: '.*(?P<level>TRACE|DEBUG|INFO|WARN|ERROR).*---\s*\[(?P<thread>[^\]]+)\]\s+(?P<class>[\w.$-]+)\s*:'
  kvRegex: '([A-Z][a-z]+[A-Z][a-zA-Z]*):\s*([^\s,]+)'
```

### Nginx Access Logs

```yaml
fieldExtraction:
  groupRegex: '(?P<ip>\d+\.\d+\.\d+\.\d+).*"(?P<method>GET|POST|PUT|DELETE)\s+(?P<path>[^\s]+)[^"]*"\s+(?P<status>\d+)\s+(?P<bytes>\d+)'
```

### Apache Access Logs

```yaml
fieldExtraction:
  timestampRegex: '\[(\d{2}/\w{3}/\d{4}:\d{2}:\d{2}:\d{2}[^\]]*)\]'
  groupRegex: '(?P<ip>\d+\.\d+\.\d+\.\d+).*"(?P<method>\w+)\s+(?P<path>[^\s]+)'
```

### Syslog

```yaml
fieldExtraction:
  timestampRegex: '^(\w{3}\s+\d+\s+\d{2}:\d{2}:\d{2})'
  groupRegex: '(?P<host>[\w.-]+)\s+(?P<process>\w+)(\[(?P<pid>\d+)\])?:'
```

### JSON Logs (Structured)

```yaml
fieldExtraction:
  json: true
  jsonMessageKey: msg        # Customize if your JSON uses different keys
  jsonLevelKey: lvl
  jsonTimestampKey: ts
```

## Using Extracted Fields

### In Filters

```bash
logviewer -i app -f level=ERROR query log
logviewer -i app -f level=ERROR -f thread=nio-8080-exec-1 query log
```

### In Templates

```yaml
printerOptions:
  template: '[{{.Timestamp.Format "15:04:05"}}] [{{.Field "level"}}] {{.Field "thread"}}: {{.Message}}'
```

Access fields case-insensitively with `.Field "name"`.

### For Analysis

```bash
# Count by level
logviewer -i app query field | grep level

# Get unique values
logviewer -i app query values level
```

## Tips

- **Start simple**: Extract one field at a time and verify with `query field`
- **Use named groups**: Always use `(?P<name>...)` syntax for searchable fields
- **Test incrementally**: Use `head -n 50` to test patterns before querying large logs
- **Field names**: Use alphanumeric names; avoid special characters
- **Performance**: Complex regex patterns can slow down extraction on large log volumes

## Next Steps

- [[Templates]] - Format output using extracted fields
- [[CLI-Usage]] - Filter logs by fields
- [[Backends]] - Backend-specific considerations
