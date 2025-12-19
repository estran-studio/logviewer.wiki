# Multi-Context Search

LogViewer supports querying multiple log contexts simultaneously, allowing you to search across different log sources and merge the results into a unified, chronologically sorted view.

## Basic Usage

```bash
# Query multiple contexts at once
logviewer -i context1 -i context2 -i context3 query log --last 10m

# Example: Search across environments
logviewer -i app-dev -i app-staging -i app-prod query log --last 10m --size 50

# With field filtering
logviewer -i app-dev -i app-prod -f level=ERROR query log
```

## How It Works

### Single Context
- Executes directly with full feature support
- Field queries, pagination, and all filtering options work normally

### Multiple Contexts
- Queries execute **concurrently** (fan-out pattern) for better performance
- Results are **merged and sorted by timestamp**
- Each log entry is **tagged with ContextID** to identify source
- Errors from individual contexts **don't block** successful ones

## Example Configuration

```yaml
clients:
  k8s-prod:
    type: k8s
    options:
      kubeConfig: ~/.kube/prod-config

  k8s-staging:
    type: k8s
    options:
      kubeConfig: ~/.kube/staging-config

contexts:
  app-prod:
    client: k8s-prod
    search:
      options:
        namespace: production
        pod: api-gateway-*

  app-staging:
    client: k8s-staging
    search:
      options:
        namespace: staging
        pod: api-gateway-*

  app-dev:
    client: k8s-prod
    search:
      options:
        namespace: development
        pod: api-gateway-*
```

## Identifying Sources

In multi-context results, use the `ContextID` field to identify which context each log came from:

```bash
# Include context ID in output
logviewer -i app-prod -i app-staging --format "[{{.ContextID}}] {{.Message}}" query log
```

Output:
```
[app-prod] Payment processed successfully
[app-staging] Payment processed successfully
[app-prod] Order created for user 123
[app-staging] Connection timeout to database
```

## Use Cases

### Compare Environments

Debug issues by comparing logs across dev, staging, and production:

```bash
logviewer -i app-dev -i app-staging -i app-prod --last 30m -f level=ERROR query log
```

### Search Related Services

Query multiple microservices that might be involved in an issue:

```bash
logviewer -i api-gateway -i payment-service -i order-service --last 10m query log
```

### Correlate by Timestamp

When investigating an incident, query all relevant sources and use timestamps to correlate events:

```bash
logviewer -i frontend -i backend -i database --from "2025-01-15T10:00:00Z" --to "2025-01-15T10:15:00Z" query log
```

### Monitor Multiple Regions

Query the same application across different regions:

```bash
logviewer -i app-us-east -i app-us-west -i app-eu-west --last 5m -f level=WARN query log
```

## Limitations

| Feature | Single Context | Multiple Contexts |
|---------|---------------|-------------------|
| Log querying | ✅ Full support | ✅ Full support |
| Time ranges | ✅ Full support | ✅ Full support |
| Field filtering | ✅ Full support | ✅ Per-context validation |
| Field discovery (`query field`) | ✅ Supported | ❌ Not supported |
| Pagination | ✅ Supported | ❌ Not available |
| Native queries | ✅ Supported | ✅ Per-context |

### Why No Field Discovery?

Field discovery requires scanning logs and aggregating unique values. With multiple contexts having potentially different schemas, merging field metadata would be ambiguous. Run `query field` on individual contexts instead.

### Why No Pagination?

Multi-context results are merged and sorted by timestamp. Traditional offset-based pagination doesn't work well because:
- Log insertion order differs between sources
- Timestamps may overlap unpredictably
- The merge requires all results to sort correctly

Use `--size` to limit total results and time ranges to narrow the scope.

## Error Handling

When one context fails:

```bash
# If app-staging fails, app-prod results still return
logviewer -i app-prod -i app-staging query log

# Output includes warning:
# Warning: context 'app-staging' failed: connection timeout
# [app-prod] Log entry 1...
# [app-prod] Log entry 2...
```

Partial failures don't block successful contexts.

## Performance Tips

1. **Use time ranges**: Always specify `--last` or `--from/--to` to limit data scanned
2. **Limit results**: Use `--size` to cap the total number of returned entries
3. **Filter early**: Apply field filters to reduce data transfer
4. **Narrow scope**: Query only the contexts you need

```bash
# Efficient multi-context query
logviewer -i ctx1 -i ctx2 --last 5m --size 100 -f level=ERROR query log
```

## Next Steps

- [[CLI-Usage]] - General CLI usage patterns
- [[Configuration]] - Setting up multiple contexts
- [[Templates]] - Formatting multi-context output
