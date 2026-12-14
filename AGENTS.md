# Agent instructions for trinium-pilot

This repository is the Trinium pilot. Route 0 on construct-linux.

<!-- BEGIN Trinium agent instructions -->
## Git and GitHub access on this machine (Trinium)

Git here gets short-lived GitHub credentials from a helper called Trinium. You never see, ask for or handle a token. Use the full paths below; put `~/.local/lib/trinium/1.0.0` on PATH if `triniumctl` is not found.

**What you may do without asking:** fetch, pull, and push to your own branches. Never push to `main`: GitHub refuses it, and trying is a mistake to report, not to work around.

**Getting work into `main`:** always through a pull request that Heath approves on GitHub.

1. Push your branch: `git push -u origin <branch>`.
2. Open the pull request (it also asks Heath to review it):
   `triniumctl exec 0 pr -- python3 -I ~/.local/lib/trinium/tools/trinium-pr.py open <branch> "<short title>"`
   For a longer description, write it to a file first and add `--body-file <file>`.
3. Give Heath the approval message the command prints, **exactly as printed**, at the end of your reply. It looks like:

   > Ready for your approval: \<title\>
   > https://github.com/StarlightDaemon/\<repo\>/pull/\<n\>/files
   > Click Review changes -> Approve -> Submit review. I'll merge once you've approved.

   Above it, say in plain words what changed and why, especially when many files changed, so Heath does not have to read every file.
4. Stop and wait. Do not merge until Heath says he has approved.
5. When he says so, check and merge:
   `triniumctl exec 0 ci -- python3 -I ~/.local/lib/trinium/tools/trinium-pr.py status <n>`
   `triniumctl exec 0 merge -- python3 -I ~/.local/lib/trinium/tools/trinium-pr.py merge <n>`
   The merge only happens if Heath approved the latest commit. If you push anything after his approval, his approval no longer counts: give him the approval message again (run `status <n>` to print it) and wait.

**If something is refused:** run `triniumctl access` and `triniumctl doctor`, and report their output and the exact error unchanged. Do not retry in a loop.

**Never:**
- ask for, print, copy or store a token or password, or run `env`, `printenv` or a shell under `triniumctl exec`;
- run `git credential fill` (it prints a token);
- edit the Trinium profile (`~/.config/trinium/`), the Trinium block in `.git/config`, or any credential helper setting;
- work around a refusal with another credential, remote, SSH key or token;
- merge without Heath's approval of the latest commit, or approve anything yourself.
<!-- END Trinium agent instructions -->
