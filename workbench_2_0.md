# Running a Legacy Notebook in Workbench 2.0

*Guide by Zoe Wang.*

## Part 1: Open the workspace and start JupyterLab

1. Go to [workbench.verily.com](https://workbench.verily.com) and log in with your `@researchallofus.org` account.
2. Click **Workspaces** in the left menu and open your workspace.

   ![Workbench workspace list with Workspaces highlighted](assets/workbench-2.0/workspaces.png)

3. Check **Workspace details** → **POD** on the right. A pod named `user-pod-<your-username>-XXXX` means you are using your own initial credits. Costs are always charged to the workspace creator, so work in your own workspace.
4. Click the **Apps** tab → **New app instance** → select **AoU Jupyter** (not the default Spark cluster, which costs more) → keep defaults → create.

   ![Workbench Apps tab with New app instance highlighted](assets/workbench-2.0/new-app-instance.png)

5. Wait until the status shows a green **Running**, then click the **app name**. JupyterLab opens in a new tab (allow pop-ups if nothing happens).

## Part 2: Find your old notebooks

Notebooks migrated from the legacy Workbench are in the left file panel at:

```
workspace / rw-migration-aou-rw-XXXX / notebooks /
```

Double-click an `.ipynb` file to open it. The **Run** menu is greyed out until a notebook is open; the Launcher tab has nothing to run.

## Part 3: Fix the two errors

### Error 1: `PydanticImportError` (`pandas_profiling`)

The old `pandas_profiling` package does not work in the new environment. In the Setup cell, add `#` in front of the import line:

```python
# import pandas_profiling
```

### Error 2: `AttributeError: ... no attribute 'check_python_version'`

This appears on any cell that reads data with `read_gbq`. It is a version mismatch between Google packages, not a problem with your query. Insert a new cell directly above the first data-reading cell (select that cell, press <kbd>A</kbd>) and run this:

```python
# Compatibility patch for BigQuery in Workbench 2.0.
# Run this cell right before any cell that reads data with read_gbq.
import google.api_core as api_core

if not hasattr(api_core, "check_python_version"):
    api_core.check_python_version = lambda *args, **kwargs: None
if not hasattr(api_core, "check_dependency_versions"):
    api_core.check_dependency_versions = lambda *args, **kwargs: None

# Confirm the patch is active (should print True)
print("Patch active:", hasattr(api_core, "check_python_version"))
```

It should print `Patch active: True`. Then run the data cells and the plot. No other code changes were needed.

## Part 4: Things to watch out for

- **Run order matters.** After every kernel restart, run Setup and the patch cell first, before any data cell. Otherwise Error 2 comes back.
- **Old errors stay on screen until a cell is re-run.** Check the number in brackets to the left of a cell (for example, `[1]`). If it has not changed, the error you are looking at is from an earlier run.
- **“File has changed on disk” pop-up:** choose **Overwrite** to keep your edits. This happens often because notebooks live in a synced bucket.
- **FutureWarning messages** (pink/yellow) are warnings, not errors. Ignore them.
- **Data cells take a minute or two each.** A progress bar is normal.
- **`WORKSPACE_BUCKET` may not be set in 2.0.** Cells that copy files with `gsutil` to the bucket may silently fail. Files saved next to the notebook are already stored in the bucket.
- **Results may differ slightly** from the legacy Workbench if the workspace now uses a newer data version (CDR). Check with `print(os.environ["WORKSPACE_CDR"])`.

## Part 5: When you are done

1. Save the notebook with <kbd>Cmd</kbd> + <kbd>S</kbd> (choose **Overwrite** if asked).
2. Save figures by right-clicking the image → **Save Image As**.
3. Go back to the **Apps** tab in Workbench and click **Stop**. A running app is billed every hour, even when idle.

> [!NOTE]
> **Checking your credits**
>
> Balance and expiration date are not shown in Workbench 2.0. Go to [workbench.researchallofus.org](https://workbench.researchallofus.org) → menu (☰) → arrow next to your name → **Profile**. The balance is in the top right.
