# Contributing to Quick Duplicates Manager

Thank you for your interest in contributing to this project!

> **Warning:** As noted in [README.md](README.md), this project is currently marked as abandoned and using it on real files may cause data loss. Always test changes against disposable sample data (such as `resources/test_data/`), never on important files.

## Prerequisites

- **Operating System:** Windows is currently required. `requirements.txt` depends on `winshell`, `main.py` opens file locations using Windows Explorer (`explorer /select`), and `gui_test.py` uses Windows paths and `winshell.ShellRecycleBin()`.
- **Python:** Python 3 (the project's `.idea/misc.xml` is configured for Python 3.7).
- **Git:** For cloning the repository and submitting pull requests.
- **CloneSpy (optional):** The app parses CloneSpy duplicate reports and loads `./resources/CloneSpyResult.txt` by default.

## Project Structure

| Path | Description |
| --- | --- |
| `main.py` | Application entry point (`ExampleApp`, `FilesProcessor`, `main()`). |
| `data_model.py` | CloneSpy report parser, enums/types, and Qt table model (`File`, `CloneSpyResultsReader`, `TableModel`, `Column`, `Action`, `ValidationErrorType`, `ValidationError`). |
| `GUI/design.ui` | Qt Designer UI layout file. |
| `GUI/design.py` | Python UI code generated from `GUI/design.ui` (`PyQt5 UI code generator`). Do not edit directly—changes will be overwritten when regenerated. |
| `gui_test.py` | `pytest` GUI test suite (`TestClass`). |
| `resources/CloneSpyResult.txt` | Default sample report loaded at startup. |
| `resources/test_data/source/` | Sample duplicate files copied into `resources/test_data/temp_dir/` during tests. |
| `requirements.txt` | Pinned Python dependencies (`winshell`, `Send2Trash`, `pytest`, `PyQt5`). |
| `COPYING.txt` | GNU General Public License v3.0. |

## Getting Started

### 1. Fork and clone the repository

1. Click **Fork** on the [upstream repository](https://github.com/vitaliypo/quick-duplicates-manager) to create your own copy on GitHub.
2. Clone your fork and move into the project directory:

   ```bash
   git clone https://github.com/<your-username>/quick-duplicates-manager.git
   cd quick-duplicates-manager
   ```

3. (Optional) Add the upstream repository as a remote so you can stay in sync:

   ```bash
   git remote add upstream https://github.com/vitaliypo/quick-duplicates-manager.git
   ```

### 2. Set up a virtual environment

Using a virtual environment keeps project dependencies isolated from your system Python installation.

On Windows (Command Prompt):

```bat
python -m venv venv
venv\Scripts\activate
```

On Windows (PowerShell):

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

Install the packages listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

### 4. Run the application

Run `main.py` from the repository root so the default relative path `./resources/CloneSpyResult.txt` resolves correctly:

```bash
python main.py
```

#### Keyboard shortcuts (defined in `main.py`)

- `D` — Mark selected row as **Delete**
- `H` — Mark selected row as **Hardlink**
- `S` — Mark selected row as **Source for Hardlink**
- `N` — Clear action on selected row
- `O` — Open the selected file's location in Windows Explorer
- `Ctrl+O` — Open locations for all files in the current duplicate group in Windows Explorer

> **Note:** `resources/CloneSpyResult.txt` points to files inside `.\resources\test_data\temp_dir\`, which is created and removed by `gui_test.py`. You can open a different CloneSpy results file via **File → Open CloneSpy results**.

## Running Tests

The repository includes a `pytest` GUI test suite in `gui_test.py`:

```bash
pytest gui_test.py
```

Keep the following in mind when running tests:

- **Extra test dependency:** `gui_test.py` uses the `qtbot` fixture from `pytest-qt`, which is not currently listed in `requirements.txt`. You will need `pytest-qt` installed in your environment to run the suite (`pip install pytest-qt`).
- **Environment:** Tests launch the actual Qt window and use `winshell.ShellRecycleBin()`, so they require a Windows desktop session.
- **Test data:** Each test copies `resources\test_data\source` to `resources\test_data\temp_dir` and removes `temp_dir` in teardown. Some tests move files from `temp_dir` to the Windows Recycle Bin.
- **Existing TODOs:** Several older tests in `gui_test.py` contain `# todo` comments noting they need fixing or review (for example, referencing `Qt.Key_U` while `main.py` binds `N` to clear actions).
- **No linters or CI configured:** There is currently no automated CI workflow, linter, or code formatter configured in this repository.

## How to Contribute

### Reporting issues

If you find a bug or have a feature suggestion, open an issue in the [GitHub Issues](https://github.com/vitaliypo/quick-duplicates-manager/issues) tracker. Include:

- A clear title and description of the problem or idea.
- Steps to reproduce (for bugs), along with expected vs. actual behavior.
- Your environment details (Windows version, Python version, installed package versions).

### Submitting pull requests

1. **Sync with `main` and create a feature branch:**

   ```bash
   git checkout main
   git pull upstream main
   git checkout -b <short-descriptive-branch-name>
   ```

2. **Make focused changes:**
   - Keep each pull request scoped to a single bug fix, feature, or documentation update.
   - Follow standard Python style (PEP 8, 4-space indentation) and match the surrounding code.
   - If you change the UI layout, edit `GUI/design.ui` in Qt Designer and regenerate `GUI/design.py` using PyQt5's UI code generator rather than editing `GUI/design.py` manually.
   - Do not commit virtual environments, temporary files, or editor-specific user settings (see `.gitignore`).

3. **Verify your changes:**
   - Run `python main.py` to confirm the application starts cleanly if you changed runtime code.
   - Run `pytest gui_test.py` when applicable and note in your pull request which tests you ran (and any known pre-existing failures you observed).

4. **Commit and push to your fork:**

   ```bash
   git status
   git diff
   git add <changed-files>
   git commit -m "Describe your change clearly"
   git push -u origin <short-descriptive-branch-name>
   ```

5. **Open a pull request:**
   - Target the `main` branch of `vitaliypo/quick-duplicates-manager`.
   - Briefly explain what you changed, why, and how you tested it.
   - Reference the related issue if applicable (for example, `Closes #1`).

## License

This project is licensed under the **GNU General Public License v3.0** — see [COPYING.txt](COPYING.txt) for full terms. By submitting a contribution, you agree that your work will be distributed under the same license.
