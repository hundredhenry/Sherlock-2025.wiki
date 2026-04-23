### What is a Workspace?
A workspace represents a single piece of coursework or assignment. It contains all the student submissions that you want to check for plagiarism against each other. For example, if you assign a Java programming exercise to a class of 50 students, you would create one workspace for that exercise and upload all 50 student submissions into it.

- Each workspace is tied to a single programming language (e.g. Java or Haskell).
- Submissions within a workspace are only compared against each other. Sherlock does not check against online sources or submissions from other workspaces.
- You can run multiple analyses on the same workspace using different templates (detection configurations).

### Creating a Workspace
1. From the navigation bar, click **Workspaces**.
2. Click the **Add New** button.
3. Fill in the form:
   - **Name**: A descriptive name for the workspace (1–64 characters). For example: `CS101 Assignment 3`.
   - **Language**: Select the programming language of the submissions. This must match the language of the code files you will upload.
4. Click **Create**.

You will be taken to the workspace management page, where you can begin uploading submissions.

### Managing a Workspace

The workspace management page is divided into sections:

- **Basic Details** (left column): Shows the workspace name and language. You can edit these by changing the fields and clicking **Update**.
- **Submissions** (left column): Lists all uploaded submissions. Each submission shows its name and a button to view the files for that submission.
- **Results** (right column): Shows all analysis results (past and current) for this workspace.
- **Run Analysis** (right column): Lets you select a template and start a new analysis.

### Uploading Submissions

Uploading submissions is one of the most important steps. Sherlock supports several upload formats to accommodate different ways students might submit their work.

To upload submissions:
1. Navigate to your workspace's management page.
2. Click **Upload Submissions**.
3. Choose one of the following upload formats:

#### Format 1: Individual Files

Use this when each student submitted a single source file.

- Click **Choose Files** and select one or more source files (e.g. `.java` files).
- Each file you select will be treated as a separate submission (one file = one student).
- Select a duplicate handling strategy.
- Click **Upload**.

#### Format 2: Single Zip Archive

Use this when you have a zip file where each top-level entry is a separate student's submission.

- Click **Choose File** and select a `.zip`, `.tar`, `.tar.gz`, or `.tgz` archive.
- Sherlock will automatically extract the archive and treat each top-level file as a separate submission.
- Select a duplicate handling strategy.
- Click **Upload**.

#### Format 3: Folder Upload

Use this when you have a folder on your computer where each top-level entry represents a student's submission.

- Click **Choose Folder** and select the parent folder containing all student submission folders.
- Sherlock reads the folder structure: each top-level file is treated as a separate submission.
- Select a **duplicate handling** strategy.
- Click **Upload**.

> **Note:** Folder upload uses your browser's folder picker. Not all browsers support this equally but Chrome and Edge have the best support.

#### Format 4: Multi-file Submissions

Use this when each student submitted multiple files (e.g. a project with several classes), and you have packaged each student's files into their own zip archive/folder.

- Upload a zip file where each entry is itself a zip archive (or folder) representing one student's submission.
- Each inner archive/folder is extracted as a single multi-file submission.

#### Tips

- Make sure your submissions contain only source files in the language matching the workspace (e.g. only `.java` files for a Java workspace).
- Name submissions clearly: Sherlock uses the file/folder names as student identifiers in results.

### Skeleton Code

If you would like to upload a skeleton code file, meaning that common code that would be shared amonst all submissions, you can check the **Skeleton Code** checkbox when uploading a submission (this would usually be one file).

### Viewing and Deleting Submissions

Once uploaded, submissions appear in the **Submissions** section of the workspace management page.

Viewing a submission:
Click on a submission name to see its contents, i.e. a list of all source files belonging to that submission. From here you can:
- Click on any file to view or download its source code (plain text with line numbers).

Deleting a submission:
1. Click on the submission you want to delete.
2. Click the **Delete** button.
3. Confirm the deletion.

> **Warning:** Deleting a submission will remove all analysis results that involve that submission. Make sure you have saved or printed any reports you need before deleting.

Deleting an individual file from a submission:
1. Click on the submission.
2. Next to the file you want to remove, click **Delete**.
3. Confirm the deletion.

### Running an Analysis

Once you have uploaded submissions and created at least one template:

1. On the workspace management page, find the **Run Analysis** section.
2. Select a template from the dropdown. Only templates that match the workspace's language will appear.
3. Click **Run**.

The analysis is added to the task queue. You can monitor its progress from the dashboard or from the workspace's **Results** section.

> **Error: "No active detectors":** This means the template you selected has no detectors enabled. Edit the template and add at least one detector.

### Deleting a Workspace

1. Navigate to the workspace management page.
2. Click the **Delete** button in the page header.
3. Confirm the deletion.

> **Warning:** Deleting a workspace permanently removes all its submissions and analysis results.
