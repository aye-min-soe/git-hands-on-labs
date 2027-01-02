# Task 1 – Create a Non-Bare Git Repository

## Objective

Set up a non-bare Git repository on a storage server for a new application development project.

## Task Requirements

- Install Git using the `yum` package manager on the storage server (`ststor01`).
- Initialize a Git repository at `/opt/media.git`.
- Ensure the repository is non-bare and created with the exact required name.

*Lab source: KodeKloud Engineer – Git Level 2/ Lab 1.*

## Implementation

First, I connected to the storage server as `natasha` using SSH.

```bash
ssh natasha@ststor01
```

Then, I tried to install Git using the yum package manager. I used `yum` because it is a package manager for RHEL-based Linux systems that handles software installation and its dependencies.

```bash
yum install git -y
```

I got an error because the command required superuser privileges. To fix this, I used `sudo` because installing system packages requires elevated permissions.

```bash
sudo yum install git -y
```

After Git was installed successfully, I created a non-bare repository at the required location.

```bash
sudo git init /opt/media.git
```

I used `sudo` because creating a directory under `/opt` requires elevated permissions in this environment.

Unlike the previous lab where I used `git init --bare`, this time I used `git init` because the task required a non-bare repository.

A non-bare repository contains a working directory and a hidden `.git` directory where Git stores its metadata.

The following output confirmed that the repository was initialized successfully.

```text
Initialized empty Git repository in /opt/media.git/.git/
```

## Result

- Git was installed successfully.
- The non-bare repository was created at `/opt/media.git`.
- Both task requirements were completed successfully.
