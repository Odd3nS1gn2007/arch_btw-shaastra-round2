# Writeup: small_folder (Shaastra CTF, git history)

**Flag:** `Shaastra{m@ster_!n_g1t_commit}`

## Challenge

A zip containing a git repository. The prompt says `git log` shows more commits than the latest file content suggests, and that there is more than one branch.

## Step 1: Look at the checked-out files

```bash
unzip small_folder.zip
cd gitquestion
cat msg.txt
```

`msg.txt` on `master` only holds a welcome message ("Keep searching for the flag!"). Nothing useful.

## Step 2: List all branches and commits

```bash
git branch -a
git log --all --oneline --graph
```

Two branches exist: `master` (`7aa8173`) and `side` (`f1d52f5`, "last commit"). `side` is one commit ahead of `master`, so a plain `git log` on `master` never shows it. `--all` is required.

## Step 3: Read every diff

```bash
git log --all -p
```

The flag is split into three parts:

| Part | Where | Value |
|---|---|---|
| 1 | Commit 7 (`9033644`) adds `Here is the flag for you: Shaastra{m@` to `msg.txt`; commit 8 (`a97a1c8`) deletes it. Only history shows it. | `Shaastra{m@` |
| 2 | Commit 4 (`5f1fc36`) adds the line "This Commit helps you find 2nd part of flag"; commit 5 removes it. The hint is about the commit itself, not the file contents. | see Step 4 |
| 3 | `flag.txt` exists only on the `side` branch: "And here is the last part: `_g1t_commit}`" | `_g1t_commit}` |

## Step 4: Part 2 is in the commit metadata

Commit 4's diff has no flag text, so check its metadata:

```bash
git log --all --format='%h %an <%ae>'
```

Every commit is authored by `user1`, `user2`, ... except the fourth:

```
5f1fc36 ster_!n <ster--n@gitworld.example>
```

The author name `ster_!n` is part 2.

## Step 5: Assemble

```
Shaastra{m@  +  ster_!n  +  _g1t_commit}
= Shaastra{m@ster_!n_g1t_commit}
```

Read aloud it is "master in git commit", which also matches the odd-looking pieces.

## Script

`small_folder_solve.sh` automates the steps above. Run `./small_folder_solve.sh small_folder.zip`. It unzips the repo, lists branches, commits and authors, extracts the three parts and prints the flag.

## Takeaways

- Use `git log --all -p` rather than a plain `git log`. It covers every branch and shows deleted content.
- Check commit metadata (author, email, committer, date), not only the diffs.
