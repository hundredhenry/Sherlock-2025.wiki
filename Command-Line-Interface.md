# Sherlock CLI Reference Guide

This guide provides a quick reference and usage examples for all commands available in the Sherlock Command-Line Interface.

### Notes

If you intend to add a file containing skeleton code, it should be named "SKELETON CODE" (followed by the file extension).

## Dashboard
| Command | Arguments / Flags | Description | Example |
| :--- | :--- | :--- | :--- |
| `dashboard` | None | Displays user statistics, owned workspaces, and submissions. | `dashboard` |

## Workspaces
| Command | Arguments / Flags | Description | Example |
| :--- | :--- | :--- | :--- |
| `workspace list` | None | Lists all available workspaces. | `workspace list` |
| `workspace create` | `-n=<name>`<br>`-l=<language>` | Creates a new empty workspace. | `workspace create -n=Assignment1 -l=java` |
| `workspace update` | `-c=<current>`<br>`-l=<new_lang>`<br>`-n=<new_name>` | Updates name or language of a workspace. | `workspace update -c=Assignment1 -n=FinalProject` |
| `workspace view` | `-n=<name>`<br>`-f` (files)<br>`-s` (submissions) <br>`-r` (results) | Displays workspace details, files, submissions, or job results. | `workspace view -n=Assignment1 -r` |
| `workspace delete` | `-n=<name>` | Deletes a workspace and its data. | `workspace delete -n=Assignment1` |
| `workspace files` | `-n=<name>`<br>`-a=<path>` (add)<br>`-c` (clear)<br>`-d=<file>` (delete) | Manages files (add path, delete specific, or clear all). | `workspace files -n=Assignment1 -a=./src/data` |
| `workspace run` | `-n=<name>`<br>`-t=<template>` | Executes a job using a template. | `workspace run -n=Assignment1 -t=JavaStrict` |
| `workspace jobs` | `-n=<name>` (required)<br>`-j=<job_id>` (required)<br>`-d` (delete)<br>`-s` (scores)<br>`m=<sub_id>` (all matches for sub_id)<br>`-x=<first_sub_id>`<br>`-y=<second_sub_id>` (report)<br>`-t=<threshold>` | Manages workspace jobs. Allows for deleting a job, viewing all submission match scores, or generating a detailed PDF plagiarism report for a specific submission using a similarity threshold. | `workspace jobs -n=Assignment1 -j=101 -r=505 -t=85` |
## Templates
| Command | Arguments / Flags | Description | Example |
| :--- | :--- | :--- | :--- |
| `template list` | None | Lists all detector templates. | `template list` |
| `template create` | `-n=<name>`<br>`-l=<language>` | Creates a new detector template. | `template create -n=JavaStrict -l=java` |
| `template update` | `-t=<name>`<br>`-l=<new_lang>`<br>`-n=<new_name>` | Updates template name or language. | `template update -t=JavaStrict -n=JavaNGram` |
| `template view` | `-t=<name>` | Displays template detectors and parameters. | `template view -t=JavaStrict` |
| `template delete` | `-n=<name>` | Deletes the specified template. | `template delete -n=JavaStrict` |
| `template viewDetectors` | `-t=<name>`<br>`-l=<language>` | Lists detectors by template or language. | `template viewDetectors -l=java` |
| `template updateDetectors` | `-t=<name>`<br>`<detector>=True/False` | Enables/disables a detector in a template. | `template updateDetectors -t=JavaStrict N-Gram=TRUE` |
| `template setPreProcessingParameters` | `-d=<det>`<br>`-t=<tem>`<br>`<p>=<v>` | Sets pre-processing parameters for a detector. | `template setPreProcessingParameters -d=NGram -t=JavaStrict window=5` |
| `template setPostProcessingParameters` | `-d=<det>`<br>`-t=<tem>`<br>`<p>=<v>` | Sets post-processing parameters for a detector. | `template setPostProcessingParameters -d=NGram -t=JavaStrict threshold=0.8` |