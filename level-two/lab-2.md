# Task 2 – Create a Git Branch

## Objective

Create a separate Git branch for the development team to work on new application features without directly affecting the master branch.

## Task Requirements

- Access the storage server (`ststor01`) in Stratos DC.
- Navigate to `/usr/src/kodekloudrepos/cluster`.
- Create a new branch named `xfusioncorp_cluster` from the `master` branch.
- Do not make any changes to the existing code.

*Lab source: KodeKloud Engineer – Git Level 2/ Lab 2.*

## Implementation

First, I connected to the storage server as `natasha` using SSH.

```bash
ssh natasha@ststor01
```

Then, I navigated to the required repository.

```bash
cd /usr/src/kodekloudrepos/cluster/
```

Next, I checked the existing branches in the repository.

```bash
sudo git branch
```

The output showed two branches.

```text
* kodekloud_cluster
  master
```

The `*` indicates the branch I am currently on.

Since the new branch needed to be created from `master`, I switched to the `master` branch first.

```bash
sudo git checkout master
```

Then, I created the required branch.

```bash
sudo git checkout -b xfusioncorp_cluster
```

The `-b` option allows me to create a new branch and switch to it at the same time.

Since I was already on the `master` branch, the new branch was created from the current commit of `master`.

Finally, I checked the branches again to verify that the new branch was created successfully.

```bash
sudo git branch
```

The output showed:

```text
  kodekloud_cluster
  master
* xfusioncorp_cluster
```

This confirmed that the new branch was created and I was currently on it.

## Result

- Successfully switched to the `master` branch.
- Created the `xfusioncorp_cluster` branch from `master`.
- Verified that the new branch existed.
- No changes were made to the existing code.
- The KodeKloud lab check passed.
