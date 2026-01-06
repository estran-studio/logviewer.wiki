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

### JSON Formatting Functions

LogViewer automatically detects and formats JSON objects and arrays in log messages. These functions help you control how JSON is displayed.

#### ExpandJson

Automatically detects and pretty-prints JSON with full indentation and colors (when enabled):

```yaml
{{.Timestamp.Format "15:04:05"}} {{.Level}}
{{.Message}}
{{ExpandJson .Message}}
```

**Features:**
- Detects both JSON objects `{...}` and arrays `[...]`
- Handles nested JSON structures
- Ignores empty JSON (`{}` or `[]`)
- Colored output when colors are enabled
- Supports escaped characters and special characters

**Example:**

Input message:
```
Outbound: {"redirectUrl":"https://payments.example.com","sessionId":"ABC123"}
```

Output:
```
Outbound:
{
  "redirectUrl": "https://payments.example.com",
  "sessionId": "ABC123"
}
```

#### ExpandJsonLimit

Limits the number of lines displayed for large JSON structures:

```yaml
{{.Message}}{{ExpandJsonLimit .Message 10}}
```

**Use case:** Long arrays or objects with many fields

**Example:**

```
Data: [item1, item2, item3, ..., item100]

# With limit of 5 lines:
Data:
[
  "item1",
  "item2",
  "item3"
  ... (truncated, 97 more lines)
```

#### ExpandJsonLimitDepth

Limits the depth of nested JSON structures to prevent cluttered output:

```yaml
{{.Message}}{{ExpandJsonLimitDepth .Message 2}}
```

**Use case:** Deeply nested objects where you only care about top-level fields

**Example with depth=2:**

Input:
```json
{"user": {"profile": {"address": {"city": "NYC", "zip": "10001"}}}}
```

Output:
```json
{
  "user": {
    "profile": "..."
  }
}
```

**Depth counting:**
- Depth 0: Root level
- Depth 1: First level of properties
- Depth 2: Second level of properties, etc.

**Recommended values:**
- `1` - Only show top-level keys
- `2` - Show 2 levels (good for most APIs)
- `3` - Show 3 levels (detailed but not overwhelming)

#### ExpandJsonCompact

Formats JSON on a single line (no indentation):

```yaml
{{.Message}}{{ExpandJsonCompact .Message}}
```

**Use case:** Small JSON payloads where vertical space is limited

**Example:**

```
Response: {"status":"ok","code":200}

# Output:
Response:
{"status":"ok","code":200}
```

### Choosing the Right JSON Function

| Function | Best For | Example Use Case |
|----------|----------|------------------|
| `ExpandJson` | Normal JSON (< 20 lines) | API responses, config objects |
| `ExpandJsonLimit` | Long arrays or many fields | Lists of items, bulk responses |
| `ExpandJsonLimitDepth` | Deeply nested objects | Complex API payloads with nested data |
| `ExpandJsonCompact` | Small JSON, limited space | Status messages, simple objects |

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

## Color Output

LogViewer supports colored output to improve log readability in terminals. Colors are automatically enabled when outputting to a terminal (TTY) and disabled for pipes, files, and redirects.

### Enabling Colors

Colors are controlled via the `--color` flag or configuration file:

```bash
# Auto-detect TTY (default) - colors in terminal, none in pipes
logviewer -i app query log

# Force colors (useful for pagers like 'less -R')
logviewer -i app --color always query log | less -R

# Disable colors explicitly
logviewer -i app --color never query log
```

**Configuration file:**

```yaml
contexts:
  app-logs:
    search:
      printerOptions:
        color: true  # Enable colors for this context
        template: "{{ColorLevel .Level}} {{.Message}}"
```

### Color Behavior

| Scenario | Colors Enabled? | Why |
|----------|----------------|-----|
| `logviewer query log` | ✅ Yes (if TTY) | Auto-detect terminal |
| `logviewer query log \| cat` | ❌ No | Pipe detected |
| `logviewer query log > file.txt` | ❌ No | Redirect detected |
| `logviewer query log --color always \| less -R` | ✅ Yes | Explicit override |
| `NO_COLOR=1 logviewer query log` | ❌ No | NO_COLOR respected |
| `logviewer query log --json` | ❌ No | JSON mode unaffected |

### Color Functions

LogViewer provides template functions for applying colors:

#### ColorLevel

Colors log levels with standard conventions:

```yaml
{{ColorLevel .Level}}
# ERROR/FATAL/CRITICAL → red
# WARN/WARNING → yellow
# INFO → cyan
# DEBUG → blue
# TRACE → dim gray
```

#### ColorTimestamp

Colors timestamps in dim gray:

```yaml
{{ColorTimestamp (FormatTimestamp .Timestamp "15:04:05")}}
# Output: dim gray timestamp
```

#### ColorContext

Colors context IDs in magenta:

```yaml
{{ColorContext .ContextID}}
# Output: magenta context name
```

#### ColorString

Apply a specific color to text:

```yaml
{{ColorString "red" "ERROR"}}
{{ColorString "green" .Message}}
{{ColorString "yellow" (Field .Fields "handler")}}
```

**Available colors:**
- `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`
- `white`, `black`
- `dim`, `gray`, `grey`

#### Bold

Make text bold:

```yaml
{{Bold .Message}}
{{Bold (Field .Fields "handler")}}
```

### Color Examples

#### Basic Level Coloring

```yaml
template: '[{{FormatTimestamp .Timestamp "15:04:05"}}] {{ColorLevel .Level}} {{.Message}}'
# Output: [10:30:45] ERROR Payment failed (ERROR in red)
```

#### Full Colored Template

```yaml
template: |
  {{ColorTimestamp (FormatTimestamp .Timestamp "15:04:05")}} {{ColorContext .ContextID}} {{ColorLevel .Level}} {{Bold (Field .Fields "handler")}}
  {{.Message}}
```

#### Custom Field Colors

```yaml
template: |
  {{ColorTimestamp (FormatTimestamp .Timestamp "15:04:05")}} {{ColorString "green" (Field .Fields "pod")}} {{ColorLevel .Level}} {{ColorString "yellow" (Field .Fields "handler")}}
  Market: {{ColorString "cyan" (Field .Fields "market")}} Event: {{ColorString "magenta" (Field .Fields "eventId")}}
  {{.Message}}
```

#### Conditional Colors

```yaml
template: |
  {{ColorTimestamp (FormatTimestamp .Timestamp "15:04:05")}} {{if eq .Level "ERROR"}}{{ColorString "red" "🔥"}}{{else if eq .Level "WARN"}}{{ColorString "yellow" "⚠️"}}{{else}}{{ColorString "green" "✓"}}{{end}} {{Bold (Field .Fields "handler")}}
  {{.Message}}
```

#### Compact Colored Format

```yaml
template: '{{ColorTimestamp (FormatTimestamp .Timestamp "15:04:05")}} {{ColorString "green" (Field .Fields "pod")}} {{ColorLevel .Level}} {{Bold (Field .Fields "handler")}} [{{ColorString "magenta" (Field .Fields "system")}}] {{.Message}}'
```

### Real-World Examples

#### Example 1: Dense Logs with Metadata

For logs with lots of metadata fields:

```yaml
contexts:
  checkout-nonprod:
    system: splunk
    index: checkout-nonprod
    search:
      printerOptions:
        color: true
        template: |
          {{ColorTimestamp (FormatTimestamp .Timestamp "15:04:05")}} {{ColorString "green" (Field .Fields "pod")}} {{ColorLevel (Field .Fields "level")}} {{Bold (Field .Fields "handler")}} [{{ColorString "magenta" (Field .Fields "ticketingSystem")}}{{if Field .Fields "market"}}/{{ColorString "cyan" (Field .Fields "market")}}{{end}}]
          {{if Field .Fields "cat"}}  {{ColorString "dim" (Field .Fields "cat")}}{{end}}
          {{Trim .Message}}
```

**Output with colors:**
```
13:18:00 tmc-services-checkout-7667f85dc6-d8prb INFO getDeliveryMethodsForSession [MFX/CH]
  AsyncCachableAspect
GET_PUT : get prd3400:nonprod:events:Z698xZu3Za1RM...
```

#### Example 2: API Logs with JSON Payloads

For logs containing JSON request/response payloads:

```yaml
contexts:
  api-logs:
    system: opensearch
    index: api-logs
    search:
      printerOptions:
        color: true
        template: |
          {{ColorTimestamp (FormatTimestamp .Timestamp "15:04:05")}} {{ColorLevel .Level}} {{Bold (Field .Fields "endpoint")}} {{Field .Fields "method"}}
          {{Trim .Message}}{{ExpandJsonLimitDepth .Message 2}}
```

**Input log:**
```
2026-01-06 14:30:15 INFO POST /api/payment Request: {"userId":"123","amount":{"value":100,"currency":"USD"},"details":{"items":[{"id":1,"price":100}]}}
```

**Output:**
```
14:30:15 INFO POST /api/payment
Request:
{
  "userId": "123",
  "amount": {
    "value": 100,
    "currency": "USD"
  },
  "details": "..."
}
```

#### Example 3: Mixed Structured and Unstructured Logs

For logs that sometimes contain JSON:

```yaml
contexts:
  mixed-logs:
    system: local
    search:
      printerOptions:
        color: true
        template: |
          {{ColorTimestamp (FormatTimestamp .Timestamp "15:04:05")}} [{{ColorContext .ContextID}}] {{ColorLevel .Level}}
          {{.Message}}{{ExpandJsonLimit .Message 15}}
```

**Benefits:**
- Normal text logs display as-is
- JSON payloads are automatically detected and formatted
- Limited to 15 lines to prevent overwhelming output
- Empty JSON `{}` is ignored

Where:
- **13:18:00** - dim gray
- **pod name** - green
- **INFO** - cyan
- **handler** - bold white
- **MFX** - magenta
- **CH** - cyan
- **AsyncCachableAspect** - dim gray

### NO_COLOR Support

LogViewer respects the `NO_COLOR` environment variable standard:

```bash
# Disable all colors regardless of TTY
NO_COLOR=1 logviewer query log
```

This is useful for:
- Accessibility requirements
- Terminal compatibility issues
- Automated scripts that need consistent output

### Performance

Color functions have zero overhead when colors are disabled (pipes, files, `--color never`). When enabled, the performance impact is negligible (~5-10%) and well within acceptable range for human-readable terminal output.

### Tips for Color Usage

1. **Use ColorLevel for consistency**: Let LogViewer color levels automatically
2. **Dim metadata**: Use `ColorTimestamp` and `ColorString "dim"` for secondary info
3. **Highlight important fields**: Use `Bold` or bright colors for key data
4. **Test with pipes**: Ensure your config works when colors are auto-disabled
5. **Fallback for missing fields**: Use `Field` function to safely access fields that might not exist

### Troubleshooting

**Colors not appearing:**
1. Check your terminal supports ANSI colors
2. Verify you're not piping to another command (colors auto-disable)
3. Try `--color always` to force colors
4. Check `NO_COLOR` environment variable

**Color codes in logs files:**
```bash
# This will include color codes (probably not what you want)
logviewer query log --color always > output.log

# Better: let auto-detection work
logviewer query log > output.log  # Colors automatically disabled
```

**JSON mode:**
Colors don't affect `--json` output, which always produces clean JSON without ANSI codes.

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
