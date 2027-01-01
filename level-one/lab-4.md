# Lab 4 – Add, Commit and Push a File

## Objective

Copy a sample HTML file from the jump host to an existing Git repository on the storage server and push the changes to the remote repository.

## Task Requirements

- Copy `/tmp/index.html` from the jump host to the storage server.
- Place the file inside `/usr/src/kodekloudrepos/apps`.
- Add and commit the file to the Git repository.
- Push the changes to the `master` branch.

*Lab source: KodeKloud Engineer – Git Level 1/ Lab 4.*

## Implementation

First, I copied the `index.html` file from the jump host to the `/tmp` directory on the storage server.

```bash
scp /tmp/index.html natasha@ststor01:/tmp/
```

I used `scp` because it allows files to be securely transferred between machines using SSH.

I copied the file to `/tmp` first because `natasha` had write permission there but did not have write permission in the destination repository. This allowed me to transfer the file first and move it to the required directory later using `sudo`.

Then, I connected to the storage server as `natasha`.

```bash
ssh natasha@ststor01
```

I used `sudo` to move the file with elevated permissions.

```bash
sudo mv /tmp/index.html /usr/src/kodekloudrepos/apps/
```

Next, I navigated to the repository directory.

```bash
cd /usr/src/kodekloudrepos/apps/
```

I checked the current status of the repository.

```bash
sudo git status
```

The `index.html` file appeared as an untracked file.

Then, I added the file to the staging area.

```bash
sudo git add index.html
```

The `git add` command prepares the file to be included in the next commit.

After that, I committed the file with a short commit message.

```bash
sudo git commit -m "add index.html file"
```

The `git commit` command records the staged changes in the local repository. The `-m` option allows me to provide a commit message directly.

Finally, I pushed the committed changes to the remote repository.

```bash
sudo git push origin master
```

Here, `origin` is the remote repository name, and `master` is the branch I wanted to push the changes to.

## Result

- The `index.html` file was successfully transferred.
- The permission and repository ownership issues were handled.
- The file was successfully added and committed.
- The changes were pushed to the `master` branch.
- The KodeKloud lab check passed.
