This page is for the pack's owner. **A merged change reaches every player on their next launch**, so the order is: green check, then the game, then **Merge**.

## Steps

1. Open **Files changed** and look through everything. Be suspicious if more has changed than described, or if a link leads anywhere but CurseForge or Modrinth.
2. Download the change. `12` is the pull request's number:

   ```
   gh pr checkout 12
   ```

3. Check it in the test instance.
4. If the check is red, update the checksums and push them to the author's branch:

   ```
   python tools/refresh.py
   git commit -am "Update checksums"
   git push
   ```

5. If the change also concerns the server (recipes, mods, most settings), update the server first.
6. When the check is green, click **Squash and merge**.
7. Go back to the main version on your computer:

   ```
   git switch main
   git pull
   ```

Without the last step the publishing script stops and asks for `git pull`.

## If something broke after the merge

Click **Revert** on the merged pull request's page and merge the change it creates. Players get the previous state on their next launch.
