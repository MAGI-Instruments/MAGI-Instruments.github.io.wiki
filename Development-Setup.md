# Virtual environment

Run in project root: `python -m venv .venv`

Creates the virtual environment in the `.venv` directory. Needs to be activated to matter:

# Windows

Install MS C++ build tools:
https://visualstudio.microsoft.com/visual-cpp-build-tools/

Activating virtual environment:

Execute: `.\.venv\Scripts\Activate.ps1`

If a permissions error occurs () open an additional PowerShell terminal as Administrator and run: `set-executionpolicy remotesigned`

# Installing Dependencies

With virtual env activated (prompt will be prefixed with `(.venv)` ):

`pip install -r requirements.txt`
