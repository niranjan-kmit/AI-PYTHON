UV: A Modern Python Package Manager

# Project setup
uv init myproject           # Create new project
uv add requests             # Add dependency
uv remove requests             # Remove dependency
uv sync                     # Install from lockfile

# Running code
uv run script.py    # Run in project environment
uv run pytest              # Run tests

# Python management
uv python install 3.12     # Install Python version
uv python pin 3.12         # Set project Python

# Tool usage
uvx black .                # Run tool temporarily
uv tool install ruff       # Install tool globally

# Package management (pip-compatible)
uv pip install requests  # Direct pip replacement
uv pip install -r requirements.txt