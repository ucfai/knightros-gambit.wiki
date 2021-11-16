`❯ git pull`

Already up to date.

`❯ git checkout Working-cnn-example`

Branch 'Working-cnn-example' set up to track remote branch 'Working-cnn-example' from 'origin'.

Switched to a new branch 'Working-cnn-example'

`❯ git status`

On branch Working-cnn-example

Your branch is up to date with 'origin/Working-cnn-example'.
 
Untracked files:
  (use "`git add <file>...`" to include in what will be committed)
 
	notes/
 
nothing added to commit but untracked files present (use "`git add`" to track)

`❯ git merge master`

Removing firmware/.vscode/settings.json

CONFLICT (modify/delete): chess-AI/pytorch_experimenting.py deleted in HEAD and modified in master. Version master of chess-AI/pytorch_experimenting.py left in tree.

Auto-merging .gitignore

Automatic merge failed; fix conflicts and then commit the result.

`❯ git status`

On branch Working-cnn-example

Your branch is up to date with 'origin/Working-cnn-example'.
 
You have unmerged paths.

  (fix conflicts and run "`git commit`")

  (use "`git merge --abort`" to abort the merge)
 
Changes to be committed:
 
	modified:   .gitignore
	new file:   chess-AI/MNIST_MLP.py
	modified:   chess-AI/references.md
	modified:   chess-engine/chess-engine-demo.ipynb
	modified:   chess-engine/requirements.txt
	new file:   contributors.md
	new file:   firmware/.gitignore
	deleted:    firmware/.vscode/settings.json
	modified:   firmware/arduino/chessboard/chessboard.ino
	new file:   firmware/arduino/chessboard/uart.ino
	new file:   firmware/raspi/game.py
	new file:   firmware/raspi/references.md
	new file:   firmware/raspi/requirements.txt
 
Unmerged paths:

  (use "`git add/rm <file>...`" as appropriate to mark resolution)
 
	deleted by us:   chess-AI/pytorch_experimenting.py
 
`❯ git add chess-AI/`

`❯ git status`

On branch Working-cnn-example

Your branch is up to date with 'origin/Working-cnn-example'.
 
All conflicts fixed but you are still merging.

  (use "`git commit`" to conclude merge)
 
Changes to be committed:
 
	modified:   .gitignore
	new file:   chess-AI/MNIST_MLP.py
	new file:   chess-AI/pytorch_experimenting.py
	modified:   chess-AI/references.md
	modified:   chess-engine/chess-engine-demo.ipynb
	modified:   chess-engine/requirements.txt
	new file:   contributors.md
	new file:   firmware/.gitignore
	deleted:    firmware/.vscode/settings.json
	modified:   firmware/arduino/chessboard/chessboard.ino
	new file:   firmware/arduino/chessboard/uart.ino
	new file:   firmware/raspi/game.py
	new file:   firmware/raspi/references.md
	new file:   firmware/raspi/requirements.txt
 
`❯ git commit -m "Merge master into branch to fix merge conflicts"`

[Working-cnn-example 970670e] Merge master into branch to fix merge conflicts

`❯ git status`

On branch Working-cnn-example

Your branch is ahead of 'origin/Working-cnn-example' by 57 commits.

  (use "`git push`" to publish your local commits)
 
nothing to commit, working tree clean

`❯ git push`

Counting objects: 4, done.

Delta compression using up to 8 threads.

Compressing objects: 100% (4/4), done.

Writing objects: 100% (4/4), 1.11 KiB | 1.11 MiB/s, done.

Total 4 (delta 3), reused 0 (delta 0)

remote: Resolving deltas: 100% (3/3), completed with 3 local objects.

To github.com:ucfai/knightros-gambit.git

   aa8d88e..970670e  Working-cnn-example -> Working-cnn-example