# Task 1 – Create a Bare Git Repository

## Objective

Set up a Git repository on a storage server for a new application development project.

## Task Requirements

- Install Git using the `yum` package manager on the storage server (`ststor01`).
- Initialize a bare Git repository at `/opt/ecommerce.git`.
- Ensure the repository is created with the exact required name.
- The repository can be owned by either `root` or `natasha`.

*Lab source: KodeKloud Engineer – Git Level 1/ Lab 1.*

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

After Git was installed successfully, I created a bare repository at the required location.

```bash
sudo git init --bare /opt/ecommerce.git
```

I used `sudo` because creating a directory under `/opt` requires elevated permissions in this environment.

The `--bare` option creates a repository without a working tree. A bare repository is commonly used as a central repository where developers can push and pull their changes.

## Result

- Git was installed successfully.
- The bare repository was created at `/opt/ecommerce.git`.
- The KodeKloud lab check passed.
