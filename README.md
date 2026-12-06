# Learn Python

A place to learn Python one small step at a time. Start with the exercises, then
try your own ideas in the projects folder.

## Get started

1. Install Python 3 if it is not already installed.
2. Open a terminal in this folder and check that Python is available:

   ```sh
   python3 --version
   ```

3. Create and activate a virtual environment (macOS/Linux):

   ```sh
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   In VS Code, select the `.venv` interpreter when prompted, or use
   **Python: Select Interpreter** from the Command Palette.
4. Run the first exercise:

   ```sh
   python exercises/01_hello_world.py
   ```

The virtual environment keeps this project's Python packages separate from
other projects. It starts with no extra packages; install packages into it only
when a project needs them. On Windows, create it with `py -m venv .venv` and
activate it with `.venv\Scripts\activate`.

## Folders

- `exercises/` — short lessons and practice tasks
- `projects/` — small programs built from what you have learned
- `notes/` — explanations, questions, and useful examples

## Learning tip

Try changing the code and running it again. When something goes wrong, read the
error message, make one change, and try again.
