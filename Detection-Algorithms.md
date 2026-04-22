Sherlock includes three built-in plagiarism detection algorithms. Each works differently and catches different kinds of code similarity.

### N-Gram Detector

The N-Gram Detector breaks each submission's source code into overlapping sequences of characters (called "n-grams") and compares them using a statistical similarity measure (Multiset Jaccard Similarity).

**Preprocessing:** Before comparison, all whitespace is removed from the source code so that formatting differences do not affect the results.

**Parameters:**

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| **N-Gram Size** | 8 | 1-10 | The number of characters in each sequence. **Lower values** (e.g. 3–5) catch shorter matches but produce more false positives. **Higher values** (e.g. 8–10) require longer identical sequences, reducing false positives but possibly missing shorter plagiarised fragments. |
| **Minimum Window** | 10 | 0-20 | The minimum number of matching n-grams required before flagging a pair of submissions. Increase this to ignore trivially small overlaps. |
| **Threshold** | 0.8 | 0.0-1.0 | The similarity score cutoff. A value of **1.0** means only exact matches are flagged. A value of **0.5** flags submissions that share at least half their content. Lower values catch more potential cases but increase false positives. |

### AST Detector

The AST (Abstract Syntax Tree) Detector parses each submission into a tree representation of its code structure and compares the shapes of these trees. This catches structural plagiarism, cases where students have rewritten code in a way that looks different textually but has an identical logical structure.

**Preprocessing:** The source code is parsed into an Abstract Syntax Tree using ANTLR grammar files specific to each language.

**Parameters:**

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| **Minimum Height** | 5 | 1–10 | The minimum depth of subtrees considered for matching. **Lower values** compare very small code fragments (individual expressions). **Higher values** only match larger structural units (methods, classes). Increase this to focus on significant structural similarity and ignore trivially common patterns. |
| **Minimum Dice Threshold** | 0.5 | 0.0–1.0 | The structural similarity threshold (Dice coefficient). Pairs of subtrees must exceed this similarity to be considered a match. **Higher values** require closer structural matches. **Lower values** allow more variation. |
| **Abstract Matching** | Enabled (1) | 0 or 1 | When **enabled** (1), variable names, method names, and literal values are ignored during comparison meaning only the code structure matters. When **disabled** (0), names and literals must also match. Enabling this catches plagiarism where students have renamed everything. |

### Variable Name Detector

The Variable Name Detector extracts all variable names from each submission and checks for exact matches. If two students use an unusually high number of identical, distinctive variable names, it may indicate plagiarism.

**Preprocessing:** Variable names are extracted from the source code using language-specific parsing.

**Parameters:** This detector has no adjustable parameters.

**When to use:** This is a lightweight supplementary detector. It is most useful when combined with the other detectors, as matching variable names alone are only weakly indicative of plagiarism.

**Available for:** Java only (Haskell variable extraction is not currently supported).

### File Name Matching Parameter

A parameter shared by all detectors, and by default, enabled.

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| **Match by Filename Only** | Disabled (0) | 0 or 1 | When **enabled** (1), pairs of files are only compared if their filenames are the same. When **disabled** (0), all possible combinations of files from all submissions are compared with eachother, regardless of filename. Useful when you know that each submission will only have a known set of files with the same name. |