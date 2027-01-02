# Task 5 – Revert a Git Commit

## Objective

Revert the latest commit in an existing Git repository to restore the repository content to its previous state without removing the commit history.

## Task Requirements

- Access the storage server (`ststor01`) as `natasha`.
- Navigate to `/usr/src/kodekloudrepos/cluster`.
- Revert the latest commit with the message `add data.txt file`.
- Restore the repository content to the state of the `initial commit`.
- Use `revert cluster` as the new commit message.
- Use `sudo` for Git commands because the repository is owned by `root`.

*Lab source: KodeKloud Engineer – Git Level 2/ Lab 5.*

## Implementation

First, I connected to the storage server as `natasha` using SSH.

```bash
ssh natasha@ststor01
```

Then, I navigated to the required repository.

```bash
cd /usr/src/kodekloudrepos/cluster/
```

Next, I checked the commit history.

```bash
sudo git log --oneline
```

I used the `--oneline` option because it displays each commit in a shorter format, showing the commit ID and commit message.

The output showed two commits.

```text
905cf11 (HEAD -> master, origin/master) add data.txt file
35c5154 initial commit
```

The `HEAD` indicates my current position in the commit history.

Since the task required me to revert the latest commit, I used its commit ID with the `git revert` command.

```bash
sudo git revert 905cf11
```

I used `revert cluster` as the new commit message.

The `git revert` command creates a new commit that reverses the changes introduced by an existing commit without removing it from the commit history.

The output showed that the `data.txt` file was deleted and the `info.txt` file was restored.

Finally, I checked the commit history again to verify the result.

```bash
sudo git log --oneline
```

The output showed:

```text
6585ebe (HEAD -> master) revert cluster
905cf11 (origin/master) add data.txt file
35c5154 initial commit
```

This confirmed that a new revert commit was created while the previous commits remained in the commit history.

Unlike `git reset`, which can move the current branch back to a previous commit, `git revert` reverses changes by creating a new commit. This makes it a safer option when working with shared commit history.

## Result

- The latest commit was successfully reverted.
- The repository content was restored to its previous state.
- The new commit was created with the message `revert cluster`.
- The existing commit history was preserved.
- The KodeKloud lab check passed.
