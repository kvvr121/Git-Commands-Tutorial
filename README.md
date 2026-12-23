# Git-Commands-Tutorial



Complete Git & Branching Strategy Guide
-----------------------------------------
1. Core Git Concepts: How It Works
At its core, Git doesn't track file changes—it tracks snapshots of your entire project over time.
* Commit (Snapshot): A saved checkpoint of your project at a specific moment. Every commit points to the commit that came before it, creating a timeline (history) you can rewind or branch off from.
* main Branch: The default primary timeline of your project. Think of a branch as a movable sticky note pointing to your latest commit. main usually represents the official, working version of your code.
* Local vs. Remote Repositories:
    * Local Repo: The full copy of the project and its history living on your own computer. You can commit, branch, and view history offline.
    * Remote Repo: The shared version hosted on a server (like GitHub, GitLab, or Bitbucket) that acts as the central hub where teammates push and pull updates.

2. Essential Git Cheat Sheet

Category									Command	What It Does
Setup & Init	git init					Turn the current folder into a new local Git repository.
git clone <url>								Download an existing remote repository to your computer.

	
Daily Snapshots	git status				||	Check which files are modified, staged, or untracked.
	git add <file> (or .)				||	Move changes to the Staging Area (prepares them for a snapshot).
	git commit -m "msg"					||	Save staged changes as a permanent snapshot with a message.

	
Branching	git switch -c <name>		||	Create a new branch and switch to it immediately.
	git switch <name>					||	Move to an existing branch.
	git merge <branch>					||	Combine another branch's history into your current branch.
	git rebase <branch>					||	Reapply your branch's commits on top of another branch for a clean, linear history.

	
Syncing Remotes	git pull				||	Fetch changes from the remote repo and merge them into your local branch (git pull --rebase avoids extra merge commits).
	git push -u origin <branch>			||	Upload your local branch and its commits to the remote repository.

	
Inspect & Shelve	                     
git log --oneline --graph				||	View a compact, visual history of commits and branches.
git stash / git stash pop				||	Temporarily shelve uncommitted changes to switch branches cleanly, then restore them later.

	
Undo & Fix	
git restore <file>						||	Discard uncommitted changes in a file back to the last commit.
git commit --amend						||	Update the previous commit message or add forgotten staged changes to it.
	
3. Team Branching Workflows
1. GitHub Flow (Best for Continuous Delivery & Web Apps)
* How it works: Everything revolves around a single main branch that is always deployable. Developers create short-lived feature branches off main, open a Pull Request (PR), run automated tests, and merge back into main to deploy immediately.
* Release focus: Enforcing strict PR checks, automated testing gates, and using Feature Flags so incomplete features can safely sit in main.
2. Trunk-Based Development (Best for High-Velocity Teams)
* How it works: Similar to GitHub Flow, developers merge small, frequent updates directly into a single shared branch ("trunk" or main) multiple times a day.
* Release focus: Maintaining fast build times, high automated test coverage, and cutting lightweight Release Tags (e.g., v1.4.2) or brief release branches just before deployment.
3. GitFlow (Best for Scheduled, Versioned Releases & Mobile Apps)
* How it works: Uses multiple long-lived branches:
    * main: Production-ready code.
    * develop: Integration branch for upcoming features.
    * release/*: Branched from develop to freeze features, run final QA, and fix bugs before merging into both main and develop.
    * hotfix/*: Branched directly from main to patch critical production bugs.
* Release focus: Managing branch freezes, cherry-picking bug fixes into release branches, and ensuring hotfix changes are merged back into develop so they aren't lost in the next release.
Workflow Quick Comparison
Strategy	Release Cadence	Complexity	Best Use Case
Trunk-Based	Multiple times a day	Low (High discipline)	Mature DevOps teams, SaaS
GitHub Flow	Daily / On-demand	Low	Cloud apps, continuous deployment
GitFlow	Weekly / Monthly / Scheduled	High	Mobile apps, enterprise software, strict QA

4. Common Troubleshooting Scenarios
* Committed to the wrong branch: Run git reset --soft HEAD~1 to undo the commit while keeping your code changes staged, switch to the right branch, and commit again.
* Resolve a merge conflict: Open the conflicting file, choose the correct code between the <<<<<<< and >>>>>>> markers, delete the markers, then run git add <file> and git commit.
* Undo a pushed commit safely: Avoid force-pushing on shared branches. Run git revert <commit-hash> to create a new commit that safely reverses the mistake.

5. Interactive Practice Tools & Simulators
* Interactive Visual Simulators:
    * Learn Git Branching: The gold standard for mastering branching, merging, rebasing, and cherry-picking via a live visual commit tree and sandbox mode.
    * Gitualize: Shows what happens "under the hood" across the working directory, staging area, commit history, and remotes simultaneously, including reflog recovery animations.
    * Git Visual Emulator: A clean, browser-based playground focused on visualizing commit histories, merges, and rebases step by step.
* Real-Git Sandboxes & Courses:
    * Coddy Git Playground: Runs a real Git binary in a sandboxed browser terminal without sign-up, generating a live commit graph as you run scripts.
    * GitByBit: A structured, interactive course (by the creator of Refactoring.Guru) running inside an in-browser code editor with instant error feedback.
* Desktop Alternative (Gamified):
    * Oh My Git!: A free, open-source downloadable game using a playing-card interface alongside a real terminal to visualize repository internals.
 
	  
Platform Quick Comparison
Platform	Best For	Git Engine	Format
Learn Git Branching	Mastering branching & rebasing	Simulated	Gamified puzzles + sandbox
Gitualize	Understanding Git internals	Verified simulator	Animated lessons + demos
Coddy Playground	Testing scripts safely	Real Git binary	Open terminal + live graph
GitByBit	Guided, hands-on tutorials	Real Git binary	Interactive editor lessons


Cheatsheet:
1. https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet
2. https://education.github.com/git-cheat-sheet-education.pdf

Playground URL:
1. https://learngitbranching.js.org/
2. https://gitualize.com/
3. https://git-web-engine.vercel.app/
4. https://coddy.tech/playground/git
5. https://gitbybit.com/
6. https://ohmygit.org/
