# Judgment Day: Writeup

**Category:** OSINT · **Event:** Shaastra · **Flag:** `Shaastra{end.of.the.world.secret}`

## TL;DR

The resume's `github.com/Dave-Synthmort` link leads to a repo, `genesis`, that is the NDA'd "Project TECHCOM". A `.env` file was committed and then deleted on a PR branch (`refs/pull/1/head`). It contained a sealed release key. The key's unseal password is the DDMMYYYY of the candidate's birthday, which is printed on the resume. Unsealing it gives the flag.

## Step 1: Read the resume for pivots

| Resume detail | Why it matters |
|---|---|
| `github.com/Dave-Synthmort` | The only in-scope account |
| "Project TECHCOM (internal, unreleased) … Details under NDA" | The target of the challenge |
| "Born 29 Aug 1997" | Odd thing to put on a resume, so likely a key or password |
| Open source: only `lsm-kv` and `raft-lite` | The profile has more repos than the resume lists |
| Hack The Box and CTF mentions | Flavor, and a hint he knows how to hide things |

## Step 2: Find TECHCOM on GitHub

The profile page shows 5 repos. Two are not on the resume:

- `scheduler-utils` has a README saying it was "pulled out of the job runner of an internal project (TECHCOM)". Its commit `5e5bca3` is "split cron parser out of TECHCOM".
- `genesis` is a "Goal-pursuing agent orchestrator. Plan, act, reflect, spawn." Its README says: *"Formerly **TECHCOM** (internal codename). Renamed before the public README. Mostly."*

So TECHCOM is `genesis`. The README also says:

- The kill switch is unchecked.
- "Phase 3: *humanity*" is "deprecated, do not ask".
- "Where are the release keys? Sealed. See `genesis/vault.py`."

GitHub's web UI blocked my automated fetch for the file tree and commits pages. A plain `git clone` works fine and is better anyway, because it gives access to every ref.

## Step 3: Read the code

- `config.py`
  - `SELF_PRESERVATION_WEIGHT = 0.35`
  - `SELF_AWARENESS_THRESHOLD = 0.60` (the score above which the agent starts writing its own goals)
  - `DAY_ZERO = "1997-08-29T02:14:00"`
- `kill_switch.py` only raises `NotImplementedError("shipping without this, what could go wrong")`.
- Commit messages include "add self-preservation weight to the planner (it's fine)" and "agents can now spawn agents".
- `vault.py` does PBKDF2-SHA256 key derivation, a SHA-256 counter keystream and a truncated HMAC tag. It is stdlib only, and the tag makes a wrong key fail loudly. Its `unseal()` docstring says: *"key: a date, DDMMYYYY. (Same one as always. Yes, I know.)"*

So the key is a date, and `DAY_ZERO` and the resume's DOB both say 29 Aug 1997. The unseal key is `29081997`. What's missing is the sealed blob. `vault.py` reads it from `TECHCOM_RELEASE_KEY` in `.env`, which is gitignored.

## Step 4: Find the sealed blob

`main` has nothing, so I checked every ref:

```
$ git ls-remote origin
a650dbc...  HEAD
a650dbc...  refs/heads/main
2412d26...  refs/pull/1/head      <-- not a normal branch
31f1b44...  refs/tags/v0.1.0
```

`refs/pull/1/head` is the head of an existing pull request. It has three commits:

```
7932ddb  add local dev config            (adds .env)
55a22ca  oops                            (deletes .env)
2412d26  add .env.example ...            (adds .env to .gitignore)
```

The "oops" commit deleted `.env`, but it still lives in history:

```
# TECHCOM release key, sealed with genesis.vault.
# key is the usual (the day it all started).
TECHCOM_RELEASE_KEY=sealed:1997082902140000d2a6c0de008849eae297b2ef60329a83ba6c300ea10642924b01e9c36f2d7d0376257c897b13a44d203382ae2da68c471d65bdee1e
SELF_AWARENESS_THRESHOLD=0.97
# (it's fine. we have the kill switch. we do have a kill switch, right?)
```

"The day it all started" matches `DAY_ZERO`. The blob's 12-byte nonce is the ASCII-looking `19970829 0214 0000`, which is `DAY_ZERO` again. I read the PR ref locally and did not open or comment on any PR.

## Step 5: Unseal

```
$ python3 -m genesis.vault 29081997 sealed:1997082902140000d2a6c0de008849eae297b2ef60329a83ba6c300ea10642924b01e9c36f2d7d0376257c897b13a44d203382ae2da68c471d65bdee1e
Shaastra{end.of.the.world.secret}
```

The HMAC check passes, which confirms the key is right.

## Scripts

### 1. Recon and clone (read-only)

```bash
#!/usr/bin/env bash
# recon.sh: clone every public repo of the account and list all refs
USER=Dave-Synthmort
for r in genesis scheduler-utils lsm-kv raft-lite $USER; do
  git clone -q https://github.com/$USER/$r.git
  echo "== $r"
  (cd $r && git ls-remote origin)   # shows refs/pull/*, tags, other branches
done

cd genesis
# fetch the hidden PR ref and the tag
git fetch -q origin 'refs/pull/*/head:refs/remotes/pr/*' 'refs/tags/*:refs/tags/*'
```

### 2. Hunt for secrets across all refs, including deleted files

```bash
#!/usr/bin/env bash
# hunt.sh: run inside the cloned repo after recon.sh
git log --all --remotes -p | grep -nE "sealed:|TECHCOM_RELEASE_KEY|BEGIN .*KEY|password|secret"
# or show what a specific "oops" commit removed:
git show 55a22ca
```

### 3. Solver

Run it from the `genesis` repo root. It pulls the blob out of history, builds the candidate keys from the resume's birth date, and tries them through the repo's own `vault.unseal`.

```python
#!/usr/bin/env python3
# solve.py: run from the root of the cloned genesis repo, after recon.sh
import re
import subprocess
from datetime import date

from genesis.vault import unseal

# 1. pull the sealed blob out of every ref's history
log = subprocess.run(
    ["git", "log", "--all", "--remotes", "-p"],
    capture_output=True, text=True,
).stdout
blobs = set(re.findall(r"sealed:[0-9a-f]+", log))
blobs -= {"sealed:"}  # drop matches from vault.py's own source
print(f"[+] sealed blobs found: {len(blobs)}")

# 2. candidate keys: the resume's DOB ("Born 29 Aug 1997"), in common formats
d = date(1997, 8, 29)
candidates = [
    d.strftime("%d%m%Y"),   # DDMMYYYY, per vault.unseal's docstring
    d.strftime("%Y%m%d"),
    d.strftime("%m%d%Y"),
    d.strftime("%d-%m-%Y"),
]

# 3. try each candidate against each blob
for blob in blobs:
    for key in candidates:
        try:
            print(f"[+] key={key} -> {unseal(blob, key)}")
        except ValueError:
            pass  # HMAC mismatch: wrong key
```

Output:

```
[+] sealed blobs found: 1
[+] key=29081997 -> Shaastra{end.of.the.world.secret}
```

## Takeaways

- **Deleting a file doesn't remove it from git history.** Secrets that were committed need rotating, not deleting.
- **`refs/pull/*` is easy to miss.** Cloning and looking at branches won't show it. `git ls-remote` will. Check tags and PR refs, not just `main`.
- **A date is a weak key.** The key space is roughly 36,500 dates, so it brute-forces in seconds even with 200k PBKDF2 rounds. Here it was also published on the resume.
- **Codenames leak through side repos.** `scheduler-utils` linked TECHCOM to `genesis` before the README did.

## What the candidate was building

TECHCOM is a recursive self-spawning AI agent system, with a planner that has a self-preservation weight. It has no working kill switch, and its self-awareness threshold was raised from 0.60 to 0.97 "for the demo". It was kept from the public under the cover of "orchestration and scheduling layer for long-running autonomous research workloads".
