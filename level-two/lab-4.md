# Task 4 – Add a New Git Remote and Push Changes

## Objective

Configure a new remote for an existing Git repository and push the updated application code to the new remote repository.

## Task Requirements

- Access the storage server (`ststor01`).
- Navigate to `/usr/src/kodekloudrepos/media`.
- Add a new remote named `dev_media` pointing to `/opt/xfusioncorp_media.git`.
- Copy `/tmp/index.html` into the repository.
- Add and commit the file to the `master` branch.
- Push the `master` branch to the new remote.

*Lab source: KodeKloud Engineer – Git Level 2/ Lab 4.*

## Implementation

First, I connected to the storage server as `natasha` using SSH.

```bash
ssh natasha@ststor01
```

Then, I navigated to the required repository.

```bash
cd /usr/src/kodekloudrepos/media/
```

Next, I added a new remote named `dev_media`.

```bash
sudo git remote add dev_media /opt/xfusioncorp_media.git
```

The `git remote add` command allows me to connect the local repository to another remote repository.

Here, `dev_media` is the name of the new remote, and `/opt/xfusioncorp_media.git` is the location of that repository.

A Git repository can have multiple remotes. Adding a new remote does not remove or replace the existing `origin` remote.

Then, I copied the `index.html` file into the repository.

```bash
sudo cp /tmp/index.html .
```

I used `cp` because the file was already on the storage server. The `.` represents the current directory.

Next, I added the file to the staging area.

```bash
sudo git add index.html
```

After that, I committed the file to the `master` branch.

```bash
sudo git commit -m "add index.html file"
```

Finally, I pushed the changes to the newly added remote.

```bash
sudo git push dev_media master
```

Instead of using `origin`, I used `dev_media` because the task required me to push the changes to the new remote repository.

The following output confirmed that the push was successful.

```text
To /opt/xfusioncorp_media.git
 * [new branch]      master -> master
```

## Result

- The new remote `dev_media` was successfully added.
- The `index.html` file was copied, added and committed.
- The `master` branch was successfully pushed to the new remote repository.
- The KodeKloud lab check passed.
