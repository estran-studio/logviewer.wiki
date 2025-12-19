# Templates

LogViewer uses Go's `text/template` engine for output formatting. Templates let you customize how log entries are displayed.

## Basic Usage

### CLI

```bash
# Simple message only
logviewer -i app --format "{{.Message}}" query log

# With timestamp
logviewer -i app --format "{{.Timestamp.Format \"15:04:05\"}} {{.Message}}" query log
```

### Configuration

```yaml
searches:
  my-format:
    printerOptions:
      template: '[{{.Timestamp.Format "15:04:05"}}] [{{.Level}}] {{.Message}}'

contexts:
  app-logs:
    searchInherit: ["my-format"]
    # ...
```

## Available Fields

Every log entry provides these fields:

| Field | Type | Description |
|-------|------|-------------|
| `.Timestamp` | `time.Time` | Log entry timestamp |
| `.Message` | `string` | Log message text |
| `.Level` | `string` | Log level (if extracted) |
| `.ContextID` | `string` | Source context (multi-context queries) |
| `.Fields` | `map[string]string` | All extracted fields |

## Template Functions

### Timestamp Formatting

Use Go's time layout format. Reference time: `Mon Jan 2 15:04:05 MST 2006`

```yaml
# Time only
{{.Timestamp.Format "15:04:05"}}
# Output: 10:30:45

# Date and time
{{.Timestamp.Format "2006-01-02 15:04:05"}}
# Output: 2025-01-15 10:30:45

# Short date
{{.Timestamp.Format "Jan _2 15:04:05"}}
# Output: Jan 15 10:30:45

# RFC3339
{{.Timestamp.Format "2006-01-02T15:04:05Z07:00"}}
# Output: 2025-01-15T10:30:45-05:00

# Custom
{{.Timestamp.Format "Mon 15:04"}}
# Output: Wed 10:30
```

Common layouts:
| Layout | Example Output |
|--------|----------------|
| `15:04:05` | 10:30:45 |
| `15:04:05.000` | 10:30:45.123 |
| `2006-01-02` | 2025-01-15 |
| `2006-01-02 15:04:05` | 2025-01-15 10:30:45 |
| `Jan _2 15:04:05` | Jan 15 10:30:45 |
| `Mon Jan _2 15:04:05` | Wed Jan 15 10:30:45 |

### FormatTimestamp

Safe timestamp formatting with fallback for missing/unknown timestamps:

```yaml
{{FormatTimestamp .Timestamp "15:04:05"}}
# Output: 10:30:45 (or "N/A" if timestamp is zero/unknown)
```

Useful for aggregation results (stats, timechart) where timestamps may not exist.

### Field Access

Access extracted fields case-insensitively:

```yaml
# Access by name
{{.Field "level"}}
{{.Field "thread"}}
{{.Field "requestId"}}

# Works regardless of original case
{{.Field "LEVEL"}}    # Same as "level"
{{.Field "Level"}}    # Same as "level"
```

### MultiLine

Format all fields as a multi-line list:

```yaml
{{.Message}}{{MultiLine .Fields}}

# Output:
# Payment failed for order
#  * level=ERROR
#  * orderId=12345
#  * userId=789
```

### KV

Format fields as inline key=value pairs:

```yaml
[{{.Level}}] {{KV .Fields}} {{.Message}}

# Output:
# [ERROR] orderId=12345 userId=789 Payment failed
```

### ExpandJson

Pretty-print JSON found in the message:

```yaml
{{.Timestamp.Format "15:04:05"}} {{.Level}}
{{.Message}}
{{ExpandJson .Message}}

# If message contains JSON, it's formatted with indentation and colors
```

### Conditional Logic

Use Go template conditionals:

```yaml
# Show level if present
{{if .Level}}[{{.Level}}] {{end}}{{.Message}}

# Different format based on level
{{if eq .Level "ERROR"}}🔴 {{else if eq .Level "WARN"}}🟡 {{end}}{{.Message}}

# Show context ID only in multi-context queries
{{if .ContextID}}[{{.ContextID}}] {{end}}{{.Message}}
```

## Template Examples

### Compact One-Liner

```yaml
template: '[{{.Timestamp.Format "15:04:05"}}] {{.Field "level"}} {{.Message}}'
# Output: [10:30:45] ERROR Payment failed
```

### Detailed Multi-Line

```yaml
template: |
  ════════════════════════════════════════════════════════════════
  [{{.Timestamp.Format "2006-01-02 15:04:05"}}] [{{.Field "level"}}]
  Thread: {{.Field "thread"}} | Class: {{.Field "class"}}
  {{.Message}}
```

### JSON-Style Output

```yaml
template: '{"time":"{{.Timestamp.Format "2006-01-02T15:04:05Z07:00"}}","level":"{{.Level}}","msg":"{{.Message}}"}'
```

### With Field Details

```yaml
template: |
  {{.Timestamp.Format "15:04:05"}} {{.Field "level"}}
  {{.Message}}
  {{if .Fields}}Fields:{{MultiLine .Fields}}{{end}}
```

### Multi-Context Aware

```yaml
template: '[{{.Timestamp.Format "15:04:05"}}] [{{.ContextID}}] {{.Message}}'
# Output: [10:30:45] [prod-api] Payment failed
```

### Error Highlighting

```yaml
template: '{{if eq .Level "ERROR"}}❌ {{else if eq .Level "WARN"}}⚠️ {{else}}  {{end}}[{{.Timestamp.Format "15:04:05"}}] {{.Message}}'
```

## Message Regex

Extract a portion of the message before templating:

```yaml
printerOptions:
  # Remove log prefix, keep only the message content
  messageRegex: '^.*:\s*(.*)$'
  template: '{{.Message}}'
```

Before: `2025-01-15 10:30:45 INFO com.example.Service: User logged in`
After: `User logged in`

## Tips

### Escaping Quotes

In YAML, use single quotes for the template and escape internal quotes:

```yaml
template: '[{{.Timestamp.Format "15:04:05"}}] {{.Message}}'
```

Or use multi-line YAML:

```yaml
template: |
  [{{.Timestamp.Format "15:04:05"}}] {{.Message}}
```

### Testing Templates

Test your template with a small sample:

```bash
logviewer -i app --size 5 --format "{{.Timestamp.Format \"15:04:05\"}} {{.Message}}" query log
```

### Missing Fields

If a field doesn't exist, `.Field "name"` returns an empty string. Use conditionals if needed:

```yaml
template: '{{if .Field "requestId"}}[{{.Field "requestId"}}] {{end}}{{.Message}}'
```

### Performance

Complex templates with many conditionals can slow down output. Keep templates simple for large log volumes.

## Next Steps

- [[Field-Extraction]] - Extract fields to use in templates
- [[CLI-Usage]] - Using templates from CLI
- [[Configuration]] - Template configuration in searches
