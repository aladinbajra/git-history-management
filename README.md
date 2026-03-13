Git Project Documentation - Homework 
This project shows how I managed Git history, recovered deleted work, and set up custom aliases.

Steps I followed:
1. Setup
Started by creating the folder and initializing Git:

Bash
mkdir detyra_git
cd detyra_git
git init
2. Creating History
I added project.txt and made a few commits with messy messages like update and stuff to show how a "bad" history looks before cleaning it.

3. Cleaning History (Squash)
To make it look professional, I used git reset to group those old commits into one clean commit with a better message:

Command: git reset HEAD~2

New Message: "Name and Surname of Sales team"

4. Recovery (Reflog)
I simulated a mistake by making a commit called "Experiment", then deleted it with a hard reset. I got it back using:

git reflog – to find the ID of the deleted commit (46e2a85).

git branch recoverd-work 46e2a85 – to bring that work back into a new branch.

5. Custom Alias
I made a shortcut called v to see the project tree easily:

Command: git config --global alias.v "log --all --graph --oneline"
<img width="628" height="163" alt="image" src="https://github.com/user-attachments/assets/23cf0f0c-d08c-42c3-9635-c724e3f9010e" />

6. Tagging & GitHub
I tagged the final version as v1.0 and pushed everything to GitHub:

Bash
git tag v1.0
git push -u origin master
git push origin recoverd-work
git push --tags
