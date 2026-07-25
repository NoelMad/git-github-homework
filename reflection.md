# Reflection Questions

## 1. What is the difference between Git and GitHub?

Git is a version control system that tracks changes to files and allows developers to manage different versions of a project. GitHub is an online platform that hosts Git repositories, making it easy to store projects in the cloud, collaborate with others, and manage code through features like pull requests and issues.

## 2. What is the difference between a local repository and a remote repository?

A local repository is the copy of the project stored on my computer where I make changes and commit my work. A remote repository is the online version of the project, such as one hosted on GitHub, that can be shared with others and used as a backup.

## 3. What does `git add .` do?

The `git add .` command stages all new, modified, and deleted files in the current directory and its subdirectories. These staged changes are then ready to be included in the next commit.

## 4. What information should a commit message communicate?

A commit message should clearly describe the changes that were made and why they were made. It should be short, specific, and easy for others to understand when reviewing the project's history.

## 5. Why did you create the `add-logo` branch?

I created the `add-logo` branch so I could add the logo feature without making changes directly to the main branch. Working on a separate branch helped keep the main branch stable while I developed and tested my changes.

## 6. What does `git push` do?

The `git push` command uploads my local commits to the remote repository on GitHub. This makes my latest changes available online and allows others to review or collaborate on my work.

## 7. What is the purpose of a pull request?

A pull request is used to propose changes from one branch to another, usually into the main branch. It allows the changes to be reviewed, discussed, and approved before they are merged into the project.

## 8. What did you check during your code review?

During my code review, I checked that the changes worked correctly, the code was organized and readable, there were no unintended modifications, and all required files were included before merging.

## 9. What happened to the main branch after the pull request was merged?

After the pull request was merged, the changes from the `add-logo` branch became part of the main branch. The main branch was updated with the new feature while preserving the project's commit history.

## 10. Why did you run `git pull` after returning to your local main branch?

I ran `git pull` to update my local main branch with the latest changes from the remote repository. This ensured that my local copy matched the version on GitHub after the pull request was merged.

## 11. What problem did you experience, and how did you solve it?

One problem I experienced was making sure my local repository stayed synchronized with the remote repository after merging my pull request. I solved this by switching back to the main branch and running `git pull` to download the latest updates.

## 12. Why is it useful to delete a branch after it has been merged?

Deleting a branch after it has been merged helps keep the repository organized by removing branches that are no longer needed. It also reduces clutter and makes it easier to identify active development branches.