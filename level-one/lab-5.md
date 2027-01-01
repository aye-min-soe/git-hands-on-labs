# Lab 5 – Delete a Git Branch

## Objective
Delete an unused test branch from an existing Git repository on the storage server.

## Task Requirements
- Access the storage server in Stratos DC.
- Navigate to `/usr/src/kodekloudrepos/media`.
- Delete the branch named `xfusioncorp_media`.

*Lab source: KodeKloud Engineer – Git Level 1/ Lab 5.*

## Implementation

First, I connected to the storage server as `natasha` using SSH.

```bash
ssh natasha@ststor01
```

Then, I navigated to the required repository.

```bash
cd /usr/src/kodekloudrepos/media/
```

Next, I checked the existing branches in the repository.

```bash
sudo git branch
```

I used `sudo` because the repository ownership did not match the current user in this lab environment.

The output showed two branches.

```text
  master
* xfusioncorp_media
```

The `*` indicates the branch I am currently on.

Since Git does not allow me to delete the branch I am currently using, I switched to the `master` branch first.

```bash
sudo git checkout master
```

Then, I deleted the required branch.

```bash
sudo git branch -d xfusioncorp_media
```

The `-d` option is used to safely delete a local branch that has already been merged. Unlike `-D`, it does not force the deletion of an unmerged branch.

Finally, I checked the existing branches again to verify that the test branch was deleted.

```bash
sudo git branch
```

The output showed only the `master` branch.

```text
* master
```

## Result
- Successfully switched to the `master` branch.
- The `xfusioncorp_media` branch was deleted.
- Verified that only the `master` branch remained locally.
- The KodeKloud lab check passed.
