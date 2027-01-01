# Task 2 – Clone a Git Repository

## Objective

Clone an existing Git repository on the storage server for the application development team.

## Task Requirements

- Clone the existing repository located at `/opt/cluster.git`.
- The cloned repository must be located at `/usr/src/kodekloudrepos/cluster`.
- Perform the task as the `natasha` user without using `sudo`.
- Do not modify the source repository or existing directory permissions.

*Lab source: KodeKloud Engineer – Git Level 1/ Lab 2.*

## Implementation

First, I connected to the storage server as `natasha` using SSH.

```bash
ssh natasha@ststor01
```

Then, I used `git clone` to create a local copy of the existing repository at the required location.

```bash
git clone /opt/cluster.git /usr/src/kodekloudrepos/cluster
```

I did not use `sudo` because the cloned repository needed to be owned by `natasha`, not root.

After running the command, I received the following warning.

```text
warning: You appear to have cloned an empty repository.
```

This is not an error. The source repository does not contain any commits yet, but the cloning process was successful.

Unlike a bare repository, the cloned repository has a working directory where developers can work on files and commit their changes.

## Result

- The repository was cloned successfully.
- The cloned repository was created at `/usr/src/kodekloudrepos/cluster` under the `natasha` user.
- The source repository and existing directory permissions were not modified.
- The KodeKloud lab check passed.
