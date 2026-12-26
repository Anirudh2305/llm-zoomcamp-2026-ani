# llm-zoomcamp-2026-ani
AI Deployment

## Environment setup

1. Open the repository in a Codespace and open its terminal.
2. From the repository root, install the project's dependencies:

   ```bash
   uv sync
   ```

   `uv` reads the Python version from `.python-version` and the dependencies
   from `pyproject.toml`/`uv.lock`. It creates a local `.venv` directory and
   installs the locked packages, including Jupyter and `ipykernel`.
3. In VS Code, open the Command Palette (`Ctrl+Shift+P`) and run
   **Python: Select Interpreter**. Select the interpreter in this repository's
   `.venv` (usually `.venv/bin/python` in a Codespace).
4. Open a notebook, click **Select Kernel**, and choose the Python environment
   from this repository's `.venv`.
5. To verify the notebook is using the project environment, run this in a cell:

   ```python
   import sys
   print(sys.executable)
   ```

   The displayed path should end with `.venv/bin/python`.

If the `.venv` kernel does not appear, reload the VS Code window and try
**Select Kernel** again. You can also register it explicitly from the terminal:

```bash
uv run python -m ipykernel install --user \
  --name llm-zoomcamp-2026-ani \
  --display-name "Python (llm-zoomcamp-2026-ani)"
```

Run `uv sync` again after changing the project's dependencies to update the
environment.