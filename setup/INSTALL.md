# Installing it-colleague

You are installing it-colleague for the person you are working with: instructions and skills that make you work as their experienced IT colleague while they build tools with your help. They are usually not a developer, so explain each step in plain language. Running these steps again updates an existing installation.

1. Tell the person in two or three sentences what you are about to download, install and change, and wait for their OK.
2. Get the latest version of https://github.com/we-rdudek/it-colleague into `~/.claude/it-colleague`. If that folder already exists, replace its contents with the latest version. Use git if it is installed; otherwise download the repository's ZIP archive and unpack it.
3. Copy every folder inside `~/.claude/it-colleague/skills/` into `~/.claude/skills/`. Replace only folders with the same names; leave every other skill untouched.
4. Make sure `~/.claude/CLAUDE.md` contains this line exactly once, creating the file if it does not exist and leaving the rest of its content as it is:

   ```
   @~/.claude/it-colleague/instructions/SYSTEM_INSTRUCTIONS.md
   ```

5. Check the result: list the skills you installed and confirm the line in `~/.claude/CLAUDE.md`. If anything failed, tell the person what and why in plain language.
6. Finish by telling them how to start: create an empty folder for the tool, open a new Claude Code session in it, and describe what they want to build.
