Once an analysis finishes, you can explore the results in several ways.

### Results Overview

To view results:
1. Navigate to the workspace management page.
2. In the **Results** section (right column), click on the completed job.

The results overview page shows:
- **Status**: Whether the analysis is finished, in progress, or failed.
- **Job ID** and **timestamp** of when the analysis was run.
- **File count**: How many files were analysed.
- **Detectors used**: Click on a detector name to see the parameters that were used.
- **Submissions table**: A list of all submissions, sorted by their plagiarism scores. Each row shows:
  - The submission name
  - A **score** (higher scores indicate greater similarity to other submissions)
  - Buttons to view **matches** (specific pairs) and the individual submission **report**

### Score Distribution Graph

At the top of the results page, a **score distribution graph** visualises how plagiarism scores are distributed across all submissions. This gives you a quick overview of how much similarity was detected overall.

### Network Graph

The **Network Graph** provides an interactive visual map of plagiarism relationships between submissions.

To open it, click the **Network** button on the results overview page.

**How to read the network:**
- Each **node** (circle) represents a student submission.
- Each **edge** (line) connecting two nodes represents a detected similarity between those two submissions.

**Interactive controls:**
- **Add Matches**: Add more submission connections to the graph.
- **Remove Edge**: Click on a connection to remove it from the view.
- **Remove Node**: Click on a submission to hide it from the graph.
- **Download Graph**: Save the current graph view as a PNG image.
- **Reset Graph**: Restore the graph to its original state.

Below the graph, two tables show:
- **Visible Submissions**: Nodes currently shown on the graph, with options to add their matches or remove them.
- **Hidden Submissions**: Nodes you have removed, with an option to add them back.

### Individual Submission Report

To see detailed results for a specific student:
1. On the results overview page, find the submission in the table.
2. Click the **Report** button.

The report shows:
- All code blocks in this submission that were flagged as similar to other submissions.
- The matching submissions and the specific code segments that matched.
- Line numbers for each flagged section.

### Submission Pair Comparison + Report

To compare two specific submissions in detail:
1. On the results overview page, click a **Match** button for a specific pair.

The comparison view shows:
- Two code panels side by side, one for each submission.
- **Highlighted sections** mark the code segments that matched.
- A **match info panel** at the bottom shows details about the current match (reason, score).
- **Previous/Next** buttons let you step through each match.

**Controls:**
- **Expand Left / Expand Right**: Maximise one panel for easier reading.
- **Minimize**: Return to the two-column view.
- **Show/Hide Matches**: Toggle the match highlighting.
- **Print**: Print the report for this submission pair.
- **File Score Table** (collapsible): Shows per-file match percentages when submissions contain multiple files.

### Rerunning and Deleting Results

**Rerunning an analysis:**
On the results overview page, click **Rerun**. This submits a new analysis for the same workspace using the same template. Note that if you have modified the template since the original run, the re-run will use the **current** template settings.

**Deleting results:**
On the results overview page, click **Delete** and confirm. This permanently removes the analysis results.