### What is a Template?

A **template** is a saved configuration for plagiarism detection. It defines:

- Which **detectors** (algorithms) to run
- What **parameters** each detector uses (e.g. sensitivity thresholds, n-gram sizes)
- Which **programming language** it applies to

You can think of a template as a "recipe" for how Sherlock should look for plagiarism. You create templates once and then apply them to any workspace that shares the same language.

Templates are **independent** of results; modifying or deleting a template does not affect past analysis results. However, if you re-run an analysis, it will use the current template settings.

### Creating a Template

1. From the navigation bar, click **Templates**.
2. Click the **Add New** button.
3. Fill in the form:
   - **Name**: A descriptive name (1–64 characters). For example: `Strict Java Check` or `Quick Haskell Scan`.
   - **Language**: Select the programming language this template is for (Java or Haskell).
   - **Public**: Check this box if you want other users on the server to be able to use this template (server mode only). Leave unchecked for a private template.
   - **Active Detectors**: Select one or more detection algorithms. The available detectors depend on the language you choose.
4. Click **Create**.

### Managing a Template

From the **Templates** page, click on any template to open its management page. Here you can:

- **Edit details**: Change the template name and language.
- **Manage detectors**: Add or remove detectors, and adjust their parameters.

### Configuring Detectors and Parameters

After creating a template, you can fine-tune each detector's parameters:

1. On the template management page, go to the **Active Detectors** section.
2. You will see a list of active detectors. Click on a detector to expand its parameters.
3. Adjust parameters using the provided sliders or text fields.
4. Changes are saved when you confirm.

### 5.5 Public vs. Private Templates (server only)

| Feature | Private Template | Public Template |
|---------|-----------------|-----------------|
| Visible to | Only you | All users on the server |
| Editable by | Only you | Only you (the creator) |
| Usable by | Only you | Any user can select it when running an analysis |

Public templates are useful in a server environment where an administrator wants to provide standard detection configurations for all users.

### Copying and Deleting Templates

**Copying a template:**
On the template management page, click **Copy**. This creates a duplicate of the template with all the same detectors and parameters, which you can then modify independently.

This is especially useful for creating variations of a base configuration (e.g. "Strict" vs. "Lenient" versions).

**Deleting a template:**
1. On the template management page, click **Delete**.
2. Confirm the deletion.

Deleting a template does **not** affect any existing analysis results.