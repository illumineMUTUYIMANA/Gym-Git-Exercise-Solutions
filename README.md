# Gym-Git-Exercise-Solutions
## Bundle 1
### Exercise1
PS D:\Git-project-folder> git init
Initialized empty Git repository in D:/Git-project-folder/.git/
PS D:\Git-project-folder> git branch
PS D:\Git-project-folder> git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        app.js
        index.html

nothing added to commit but untracked files present (use "git add" to track)
PS D:\Git-project-folder> git branch -m master
PS D:\Git-project-folder> git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        app.js
        index.html

nothing added to commit but untracked files present (use "git add" to track)
PS D:\Git-project-folder> git branch -m main
PS D:\Git-project-folder> git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        app.js
        index.html

nothing added to commit but untracked files present (use "git add" to track)
PS D:\Git-project-folder> git add .
PS D:\Git-project-folder> git commit -m "Add files and content to the project folder"
[main (root-commit) ffeda74] Add files and content to the project folder
 2 files changed, 11 insertions(+)
 create mode 100644 app.js
 create mode 100644 index.html
PS D:\Git-project-folder> git remote add origin https://github.com/illumineMUTUYIMANA/GitProjectRepo.git
PS D:\Git-project-folder> git branch -M main
PS D:\Git-project-folder> git push -u origin main
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (4/4), 475 bytes | 475.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/illumineMUTUYIMANA/GitProjectRepo.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
PS D:\Git-project-folder> git checkout -b dev
Switched to a new branch 'dev'
PS D:\Git-project-folder> git status
On branch dev
nothing to commit, working tree clean
PS D:\Git-project-folder> git checkout -b test
Switched to a new branch 'test'
PS D:\Git-project-folder> git status
On branch test
nothing to commit, working tree clean
PS D:\Git-project-folder> git checkout dev
Switched to branch 'dev'
PS D:\Git-project-folder> git status
On branch dev
nothing to commit, working tree clean
PS D:\Git-project-folder> git branch -d test
Deleted branch test (was ffeda74).
PS D:\Git-project-folder> git branch
* dev
  main
PS D:\Git-project-folder> 

### Excercise 2

PS D:\Git-project-folder> git status
On branch dev
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        home.html

nothing added to commit but untracked files present (use "git add" to track)
PS D:\Git-project-folder> git stash -u
Saved working directory and index state WIP on dev: ffeda74 Add files and content to the project folder
PS D:\Git-project-folder> git status
On branch dev
nothing to commit, working tree clean
PS D:\Git-project-folder> git status
On branch dev
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        about.html

nothing added to commit but untracked files present (use "git add" to track)
PS D:\Git-project-folder> git stash -u
Saved working directory and index state WIP on dev: ffeda74 Add files and content to the project folder
PS D:\Git-project-folder> git status
On branch dev
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        team.html

nothing added to commit but untracked files present (use "git add" to track)
PS D:\Git-project-folder> git stash -u 
Saved working directory and index state WIP on dev: ffeda74 Add files and content to the project folder
PS D:\Git-project-folder> git stash list
stash@{0}: WIP on dev: ffeda74 Add files and content to the project folder
stash@{1}: WIP on dev: ffeda74 Add files and content to the project folder
stash@{2}: WIP on dev: ffeda74 Add files and content to the project folder
PS D:\Git-project-folder> git stash pop stash{1}
error: unknown switch `e'
usage: git stash pop [--index] [-q | --quiet] [<stash>]

    -q, --quiet           be quiet, only report errors
    --index               attempt to recreate the index

PS D:\Git-project-folder> git stash pop stash@{1}
error: unknown switch `e'
usage: git stash pop [--index] [-q | --quiet] [<stash>]

    -q, --quiet           be quiet, only report errors
    --index               attempt to recreate the index

PS D:\Git-project-folder> git stash pop "stash@{1}"
Already up to date.
On branch dev
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        about.html

nothing added to commit but untracked files present (use "git add" to track)
Dropped stash@{1} (e8228fcf648b5e15895b6c6e9ddb8a67db8c075c)
PS D:\Git-project-folder> git status
On branch dev
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        about.html

nothing added to commit but untracked files present (use "git add" to track)
PS D:\Git-project-folder> git git stash list       
git: 'git' is not a git command. See 'git --help'.

The most similar command is
        init
PS D:\Git-project-folder> git stash list    
stash@{0}: WIP on dev: ffeda74 Add files and content to the project folder
stash@{1}: WIP on dev: ffeda74 Add files and content to the project folder
PS D:\Git-project-folder> git stash pop "stash@{1}"
Already up to date.
On branch dev
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        about.html
        home.html

nothing added to commit but untracked files present (use "git add" to track)
Dropped stash@{1} (b82fe82c1a17f89f581487809090564b130534bc)
PS D:\Git-project-folder> git status
On branch dev
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        about.html
        home.html

nothing added to commit but untracked files present (use "git add" to track)
PS D:\Git-project-folder> git stash list
stash@{0}: WIP on dev: ffeda74 Add files and content to the project folder
PS D:\Git-project-folder> git add .
PS D:\Git-project-folder> git commit -m "Add home and about files"
[dev f849d3b] Add home and about files
 2 files changed, 22 insertions(+)
 create mode 100644 about.html
 create mode 100644 home.html
PS D:\Git-project-folder> git push -u origin
fatal: The current branch dev has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin dev

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.

PS D:\Git-project-folder> git push --set-upstream origin dev
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 643 bytes | 643.00 KiB/s, done.
Total 4 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), done.                                                 
remote: 
remote: Create a pull request for 'dev' on GitHub by visiting:                              
remote:      https://github.com/illumineMUTUYIMANA/GitProjectRepo/pull/new/dev              
remote: 
To https://github.com/illumineMUTUYIMANA/GitProjectRepo.git
 * [new branch]      dev -> dev
branch 'dev' set up to track 'origin/dev'.
PS D:\Git-project-folder> git status
On branch dev
Your branch is up to date with 'origin/dev'.

nothing to commit, working tree clean
PS D:\Git-project-folder> git stash list
stash@{0}: WIP on dev: ffeda74 Add files and content to the project folder
PS D:\Git-project-folder> git stash pop 'stash@{0}'
Already up to date.
On branch dev
Your branch is up to date with 'origin/dev'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        team.html

nothing added to commit but untracked files present (use "git add" to track)
Dropped stash@{0} (2910d036e0f8ff6407a14a93470ad03580a16afb)
PS D:\Git-project-folder> git stash list       
PS D:\Git-project-folder> git reset --hard HEAD 
HEAD is now at f849d3b Add home and about files
PS D:\Git-project-folder> git status
On branch dev
Your branch is up to date with 'origin/dev'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        team.html

nothing added to commit but untracked files present (use "git add" to track)
PS D:\Git-project-folder> git add team.html
PS D:\Git-project-folder> git reset --hard HEAD
HEAD is now at f849d3b Add home and about files
PS D:\Git-project-folder> git status
On branch dev
Your branch is up to date with 'origin/dev'.

nothing to commit, working tree clean
PS D:\Git-project-folder> ls


    Directory: D:\Git-project-folder


Mode                 LastWriteTime         Length Name                                     
----                 -------------         ------ ----                                     
-a----          6/9/2026   2:53 PM            293 about.html                               
-a----          6/9/2026   2:15 PM              0 app.js                                   
-a----          6/9/2026   2:55 PM            271 home.html                                
-a----          6/9/2026   2:17 PM            278 index.html                               


PS D:\Git-project-folder> 


## Bundle 2
### Excercise 1
