# Task 3 – Fork a Git Repository

## Objective

Create a fork of an existing Git repository for a new developer to work on the project.

## Task Requirements

- Access the Gitea server through the Gitea UI.
- Log in as the `jon` user.
- Locate the existing repository `sarah/story-blog`.
- Fork the repository under the `jon` user.

*Lab source: KodeKloud Engineer – Git Level 1/ Lab 3.*

## Implementation

First, I accessed the Gitea UI and logged in as `jon`.

Then, I located the existing repository.

```text
sarah/story-blog
```

I opened the repository and used the Fork option to create a copy under the `jon` user.

The forked repository was created at:

```text
jon/story-blog
```

A fork creates a separate copy of an existing repository on the Git server. This allows developers to work on their own changes without directly affecting the original repository.

The main difference between fork and clone is that a fork creates a copy on the Git server, while a clone creates a copy on a local machine.

## Result

- The repository was successfully forked.
- The forked repository was created under `jon/story-blog`.
- The KodeKloud lab check passed.
