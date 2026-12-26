
# Git-Demo
Learning more about Git And Github
# Learner
Anshu Kumar

# For clone
git clone HTTPS Link

# For status
git status

For Add :- Adds new or changes files in your working directory to the Git storage Area
# git add File Name

For Commit :- It is the record or change
# git commit -m"some message"

For Push :- Upload local repo content to remote repo
# git push origin main

init :- Used o create a new git repo
# git init
# git remote add origin <link>
# git remote -v (to verify remote)
# git branch (to check branch)
# git branch -M main (to rename branch)
# git push origin main

For shortcut :- Use "git push -u origin main" (After this we can use only "git push").
For shortcut :- Use "git push -u origin main" (After this we can use only "git push")

<img width="485" height="413" alt="Screenshot 2026-12-26 122127" src="https://github.com/user-attachments/assets/764e4ffc-43b3-4579-b281-0da5eafa1133" />
<img width="524" height="319" alt="Screenshot 2026-12-26 122558" src="https://github.com/user-attachments/assets/833168da-ecb7-46c9-9b29-3163c597dc00" />

git checkout <branch name>  (To navigate)
git checkout -b <new branch name> (to create new branch)
git branch -d <branch name> (to delete branch)
git diff <branch name>  (to compare commits, branches, files & more)
git merge <branch name> (to merge 2 branches)   OR CREATE A PR (pull request)
Pull request :- It lets you tell others about changes you have pushed to branch in a respiratory on GitHub.

# git pull origin main
Used to fetch and download content from a remote repo and immediately update the local repo to match that content

# Merge Conflict
An event that takes place when Git is unable to automatically resolve differences in code between two commits.

# Fixing mistakes
# CASE 1:- 
Staged Changes (remove last added term) :- (git reset <file name>):- (for single file) AND (git reset):- (for All file)

# CASE 2:-
Commited changes (for one commit) :- git reset HEAD~1

# CASE 3:-
Commited changes (for many commits) :- git reset <commit hash>  AND git reset --hard <commit hash>

# Forking
A fork is a new respiratory that shares code and visibility settings with the original "upstream" respiratory.  [Fork is a rough copy]


