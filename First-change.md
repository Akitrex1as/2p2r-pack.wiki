Pick a way. For a small correction the website is enough.

## On the GitHub website

Good for a typo or a single number.

1. Open the file and click the pencil (**Edit this file**). GitHub makes your copy of the repository by itself.
2. Make the correction and click **Commit changes**.
3. Click **Create pull request** and describe what changed and why.

The check turns red because the checksums are still old. Say that you edited on the website, and the owner will update them.

## On your computer

You need [Git](https://git-scm.com) and [Python 3.9+](https://www.python.org).

1. Click **Fork** on the repository page.
2. Download your copy and create a branch:

   ```
   git clone https://github.com/YOUR_NAME/2p2r-pack
   cd 2p2r-pack
   git switch -c my-change
   ```

3. Change the files and [[check them in the game|Checking in the game]].
4. Update the checksums and send the change:

   ```
   python tools/refresh.py
   git add -A
   git commit -m "Cheaper glass pane recipe"
   git push -u origin my-change
   ```

5. Open your copy on GitHub and click **Compare & pull request**.

## A conflict in index.toml

This happens when another change was merged in the meantime. Update your branch from `main`, take the `main` version of `index.toml` and `pack.toml`, and run `python tools/refresh.py` again.
