# Containerized Dev Environments

Using containers allows all computational personel to run the exact same Python, R, and bioinformatics tools without managing dependencies on each computer. 

## Setup Container in the Project Repo
See .devcontainer/devcontainer.json in this repo for an example `.devcontainer` configuration. 

## Opening a Container

### Option A: GitHub Codespaces — Cloud
Free monthly quota is 120 core-hours per month and 15 GB of storage on GitHub Free. Students get 180 core-hours and 20 GB through GitHub Pro.
1. Click the green **`<> Code`** button at the top of a project repo.
2. Select the **Codespaces** tab and click **Create codespace on main**.
3. Wait ~2 minutes for the environment to build. The repo will already be cloned and ready to push/pull.
4. **Important:** Codespaces auto-stops after 30 minutes of inactivity, but delete old codespaces once your work is pushed so you don't exceed the 20 GB storage limit.

You can also use GitHub Codespaces in VSCode desktop by installing the `GitHub.codespaces` extension.

### Option B: Lab Staff & Local Workstations (Mac & Windows)
Run an environment locally for free using Docker.
1. Install **[Docker Desktop](https://docker.com)** (start the app so the Docker engine is running) and **[VS Code](https://code.visualstudio.com)**.
2. In VS Code, install the **Dev Containers** extension (`ms-vscode-remote.remote-containers`).
3. Open the VS Code Command Palette (`Cmd+Shift+P` on Mac / `Ctrl+Shift+P` on Windows) and select **`Dev Containers: Clone Repository in Container Volume...`**. Paste the repository's GitHub URL.

### Using AI Coding Agents (Codex / Claude Code)
* **Authentication:** Sign in to the Codex or Claude Code sidebar extension, or add your `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` via GitHub Codespaces Secrets (for cloud) or a local `.env` file (never commit API keys).
* **Reviewing Diffs:** Open the **Source Control** tab (`Cmd+Shift+G` / `Ctrl+Shift+G`) to inspect side-by-side diffs before committing changes.
* **Data Security:** Never upload Protected Health Information (PHI), HIPAA data, or restricted human genomic data into Codespaces or external AI tools. Test scripts on synthetic/toy datasets here, and run full clinical/large datasets on WashU RIS.
