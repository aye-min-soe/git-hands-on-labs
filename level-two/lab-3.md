# Task 3 – Create, Merge and Push Git Branches

## Objective

Create a separate branch for new development changes, commit a file to that branch, and merge the changes back into the master branch.

## Task Requirements

- Access the storage server (`ststor01`) as `natasha`.
- Navigate to `/usr/src/kodekloudrepos/news`.
- Create a new branch named `datacenter` from `master`.
- Copy `/tmp/index.html` into the repository.
- Add and commit the file in the new branch.
- Merge the `datacenter` branch into `master`.
- Push both branches to the remote repository.
- Use `sudo` for Git commands because the repository is owned by `root`.

*Lab source: KodeKloud Engineer – Git Level 2/ Lab 3.*

## Implementation

First, I connected to the storage server as `natasha` using SSH.

```bash
ssh natasha@ststor01
```

Then, I navigated to the required repository.

```bash
cd /usr/src/kodekloudrepos/news/
```

Next, I checked the existing branches.

```bash
sudo git branch
```

The output showed that I was already on the `master` branch.

```text
* master
```

Since the new branch needed to be created from `master`, I created the `datacenter` branch directly.

```bash
sudo git checkout -b datacenter
```

The `-b` option creates a new branch and switches to it at the same time.

Then, I copied the `index.html` file into the repository.

```bash
sudo cp /tmp/index.html .
```

I used `cp` because the file was already on the storage server. The `.` represents the current directory, which is the repository directory.

Next, I added the file to the staging area.

```bash
sudo git add index.html
```

After that, I committed the file to the `datacenter` branch.

```bash
sudo git commit -m "add index.html file"
```

Once the file was committed, I switched back to the `master` branch.

```bash
sudo git checkout master
```

Then, I merged the changes from the `datacenter` branch into `master`.

```bash
sudo git merge datacenter
```

Git performed a fast-forward merge because no new commits had been made on `master` since the `datacenter` branch was created.

This allowed Git to move the `master` branch forward to the latest commit without creating a separate merge commit.

Finally, I pushed the `datacenter` branch to the remote repository.

```bash
sudo git push origin datacenter
```

Then, I pushed the updated `master` branch.

```bash
sudo git push origin master
```

I pushed both branches separately because merging branches locally does not automatically update the remote repository.

Here, `origin` refers to the remote repository located at `/opt/news.git`.

## Result

- The `datacenter` branch was created from `master`.
- The `index.html` file was successfully copied, added and committed.
- The `datacenter` branch was merged into `master` using a fast-forward merge.
- Both branches were successfully pushed to the remote repository.
- The KodeKloud lab check passed.
