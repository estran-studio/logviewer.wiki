# Shell Completion

LogViewer provides intelligent shell completion to help you quickly construct commands. Completion suggestions are based on your current configuration.

## Setup

### Bash

Add to `~/.bashrc`:

```bash
source <(logviewer completion bash)
```

Or save to a file:

```bash
logviewer completion bash > /etc/bash_completion.d/logviewer
```

### Zsh

Add to `~/.zshrc`:

```bash
source <(logviewer completion zsh)
```

Or save to a file and add to fpath:

```bash
logviewer completion zsh > "${fpath[1]}/_logviewer"
```

If completions don't work immediately, you may need to rebuild the completion cache:

```bash
rm -f ~/.zcompdump
compinit
```

### Fish

Add to Fish config:

```fish
logviewer completion fish | source
```

Or save to completions directory:

```fish
logviewer completion fish > ~/.config/fish/completions/logviewer.fish
```

### PowerShell

Add to your PowerShell profile:

```powershell
logviewer completion powershell | Out-String | Invoke-Expression
```

## What Gets Completed

### Context IDs

Tab-complete context names from your configuration:

```bash
logviewer -i <TAB>
# Shows: app-prod  app-staging  k8s-frontend  splunk-payments
```

### Variables

Tab-complete variable names for contexts that have them:

```bash
logviewer -i user-logs --var <TAB>
# Shows: userId  sessionId  env
```

### Time Durations

Common time ranges are suggested:

```bash
logviewer -i app --last <TAB>
# Shows: 5m  10m  30m  1h  6h  12h  24h  7d
```

### Field Names

Field names from your context's field extraction:

```bash
logviewer -i app -f <TAB>
# Shows: level  service  requestId  userId
```

### Commands and Subcommands

```bash
logviewer <TAB>
# Shows: query  context  configure  mcp  completion

logviewer query <TAB>
# Shows: log  field  values
```

## Tips

### Refresh After Config Changes

If you add new contexts to your config, completions may need to be refreshed:

```bash
# Bash/Zsh: Start a new shell or source your rc file
source ~/.bashrc
source ~/.zshrc

# Fish: Reload completions
source ~/.config/fish/completions/logviewer.fish
```

### Multiple Config Files

Completions use the same config resolution as the main command:
1. `-c /path/to/config` if specified
2. `$LOGVIEWER_CONFIG` environment variable
3. Default `~/.logviewer/config.yaml`

### Debugging Completions

If completions aren't working:

```bash
# Test completion script generation
logviewer completion bash

# Check if config is loading correctly
logviewer context list
```

## Next Steps

- [[CLI-Usage]] - Full CLI reference
- [[Configuration]] - Setting up your config file
