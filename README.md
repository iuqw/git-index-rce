# Crafted .git/index path write to local code execution

A `.git/index` is trusted input. Git validates paths when it builds an index
entry, but it does not validate paths when it reads entries back from disk.
`git checkout .`, `git restore .` and `git checkout-index -a` then act on those
unchecked names. The result is a local file write that reaches code execution.

## Attack surface

The index has to arrive inside `.git`. A clone, a fetch or `git archive` never
delivers it. The realistic carriers are:

- release assets and issue attachments
- CI artifacts, for example GitLab `artifacts: paths: ['.']`
- Docker build contexts (`COPY . .` without `.git` in `.dockerignore`)
- vendor zips, VM snapshots and filesystem backups made from a developer tree

The victim then runs a normal repository command in the extracted tree.

## What the index can write

| Index entry | Trigger | Result |
|---|---|---|
| `.git/hooks/post-checkout`, mode 100755 | `git checkout .`, `git restore .` | hook written and run in the same command |
| `.git/config` | `git checkout .`, `git restore .` | live repository config replaced |
| absolute path | `git checkout .`, `git restore .`, `git checkout-index -a` | write outside the repository |
| `../` path | same | write outside the repository |
| `.git/hooks/post-checkout` | `git reset --hard` | rejected as an invalid path |

`git reset --hard` rejects the path, which shows that tree paths are checked
but index paths are not.

## Chain A: post-checkout hook

1. The index carries `.git/hooks/post-checkout` with mode 100755.
2. `git checkout .` writes the blob into the live hooks directory.
3. Git runs `post-checkout` as part of the same command.
4. The hook runs with the privileges of the user who ran checkout.

The PoC hook is a small shell script with a base64 stage. It writes `id` to a
marker file in the lab.

## Chain B: core.fsmonitor

`core.fsmonitor` is a normal config key that names a command. Git runs that
command when it refreshes or queries the index. This is documented behaviour.

The bug is the index entry named `.git/config`. The index can carry it, Git
reads it without checking the path, and `git checkout .` writes it over the
real `.git/config`. The new config contains:

```ini
[core]
	fsmonitor = "sh -c \"id > /tmp/FS-PWNED\""
```

The next command that refreshes the index runs the fsmonitor command as the
user. An absolute path such as `~/.gitconfig` gives user wide persistence.

Commands that run `core.fsmonitor` on a test build:

| Command | Runs fsmonitor |
|---|---|
| `git status` | yes |
| `git diff` | yes |
| `git add` | yes |
| `git commit` | yes |
| `git checkout -- a.txt` | yes |
| `git log` | no |
| `git ls-files` | no |
| `git rev-parse` | no |
| `git branch` | no |

## Why it works

`read-cache.c` calls `verify_path_internal()` in `make_cache_entry()` and
`add_index_entry()`. The disk reader in `create_from_disk()` and
`read_index_from()` does not call it. Checkout later trusts `ce->name`.

A fix is to validate `ce->name` and `ce->ce_mode` when loading entries, or
before checkout, and reject `.git`, `..` and absolute components.

## Affected

Reproduced on Git 2.56.1, 2.47.3 and 2.47.2 on Linux. The index path write was
still present on 2.56.1 at the time of the audit.

This is local and user assisted. If the attacker already controls the whole
`.git` directory, a plain hook is enough and this bug adds nothing. It matters
when only `.git/index` gets through, or when the arbitrary write is the goal.

## PoC

```bash
./poc/index-rce.sh
./poc/index-rce-config.sh
```

Both scripts build a throwaway repository, replace `.git/index` with a crafted
one, run the trigger, and verify the marker. They accept an optional Git path
as the first argument and an optional work directory as the second. Python 3
is used for the index writer.
