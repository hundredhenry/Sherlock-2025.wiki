The CLI provides all major Sherlock features without a browser. Start it with:

```bash
java -jar build/out/Sherlock-release.jar --cli
```

### Workspace Commands

All workspace commands begin with `workspace`.

| Command | Description | Example |
|---------|-------------|---------|
| `workspace list` | List all your workspaces | `workspace list` |
| `workspace create -n=<name> -l=<language>` | Create a new workspace | `workspace create -n="CS101 HW3" -l=Java` |
| `workspace view <name>` | View workspace details | `workspace view "CS101 HW3"` |
| `workspace files <name>` | List all submissions in a workspace | `workspace files "CS101 HW3"` |
| `workspace update <name> -l=<language>` | Change workspace language | `workspace update "CS101 HW3" -l=Haskell` |
| `workspace run -w=<workspace> -t=<template>` | Run analysis on a workspace with a template | `workspace run -w="CS101 HW3" -t="Strict Check"` |
| `workspace jobs <name>` | View running/finished analysis jobs | `workspace jobs "CS101 HW3"` |
| `workspace delete <name>` | Delete a workspace and all its data | `workspace delete "CS101 HW3"` |

### Template Commands

All template commands begin with `template`.

| Command | Description | Example |
|---------|-------------|---------|
| `template create -n=<name> -l=<language>` | Create a new empty template | `template create -n="Strict Check" -l=Java` |
| `template listTemplates` | List all your templates | `template listTemplates` |
| `template viewDetails -t=<template>` | View template details | `template viewDetails -t="Strict Check"` |
| `template viewDetectors -l=<language>` | List available detectors for a language | `template viewDetectors -l=Java` |
| `template viewDetectors -t=<template>` | List detectors in a template | `template viewDetectors -t="Strict Check"` |
| `template setDetectors -t=<template> -d=<detectors>` | Enable detectors (comma-separated) | `template setDetectors -t="Strict Check" -d=NGramDetector,ASTDetector` |
| `template viewParameters -t=<template>` | View detector parameters | `template viewParameters -t="Strict Check"` |
| `template setPreProcessingParameters -t=<template> -d=<detector> -p=<param>=<value>` | Set preprocessing parameter | `template setPreProcessingParameters -t="Strict Check" -d=NGramDetector -p="N-Gram Size"=10` |
| `template setPostProcessingParameters -t=<template> -d=<detector> -p=<param>=<value>` | Set postprocessing parameter | `template setPostProcessingParameters -t="Strict Check" -d=NGramDetector -p=Threshold=0.9` |
| `template update -t=<template> -n=<newName>` | Rename a template | `template update -t="Strict Check" -n="Very Strict Check"` |
| `template delete -t=<template>` | Delete a template | `template delete -t="Old Template"` |

### Dashboard Command

| Command | Description |
|---------|-------------|
| `dashboard` | Show summary statistics (total workspaces and submissions) |