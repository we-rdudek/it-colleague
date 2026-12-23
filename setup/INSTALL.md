# Installing it-colleague

You are installing it-colleague for the person you are working with: instructions and skills that make you work as their experienced IT colleague while they build a tool with your help. They are usually not a developer, so explain each step in plain language.

it-colleague is installed into the current folder only, which is the folder for one tool. Nothing outside this folder changes. Running these steps again in the same folder updates the installation.

1. Check the current folder. If it is the home folder, or it already holds an unrelated project, ask the person to create an empty folder for the tool, open Claude Code in it and paste the setup line again; stop here.
2. Tell the person in two or three sentences what you are about to download, install and change in this folder, and wait for their OK.
3. Download the latest version of https://github.com/we-rdudek/it-colleague into a temporary folder. Use git if it is installed; otherwise download the repository's ZIP archive and unpack it.
4. Copy every folder inside its `skills/` folder into `./.claude/skills/`. Replace only folders with the same names; leave everything else untouched.
5. Copy its `instructions/SYSTEM_INSTRUCTIONS.md` to `./.claude/it-colleague/SYSTEM_INSTRUCTIONS.md`, replacing an older copy.
6. Make sure `./CLAUDE.md` contains this line exactly once, creating the file if it does not exist and leaving the rest of its content as it is:

   ```
   @.claude/it-colleague/SYSTEM_INSTRUCTIONS.md
   ```

7. Delete the temporary folder.
8. Check the result: list the skills you installed and confirm the line in `./CLAUDE.md`. If anything failed, tell the person what and why in plain language.
9. Finish by telling them to restart Claude Code in this folder (type `/exit`, then start Claude Code again here) and describe what they want to build.
