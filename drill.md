# ══════════════════════════════════════════

# FIRST TIME SETUP ONLY

# ══════════════════════════════════════════

# ── ONE-TIME MACHINE SETUP ──

# run these on any new machine before starting git work

# set default branch name to main globally

git config --global init.defaultBranch main

# set your identity (github uses this for commits)

git config --global user.name "Your Name"
git config --global user.email "you@email.com"

# verify everything is set correctly

git config --list

# if you already ran git init before setting the default branch,

# rename the current branch from master to main:

git branch -m master main

mkdir git-drill
cd git-drill

git init

# creates the hidden .git folder — this IS the repo

# all commits, branches, history live here

# real world: starting version control on a new project

echo 'console.log("hello")' > app.js
echo 'body { margin: 0 }' > style.css

# real world: you just wrote some code, now you want to track it

# go to github.com and create a new empty repo called "git-drill"

# then come back and run:

git remote add origin https://github.com/yourusername/git-drill.git

# links your local repo to github

# real world: connecting your project to github so the team can access it

git branch -M main

# renames current branch to main

# real world: github expects main as the default branch name

git push -u origin main

# pushes your local repo to github for the first time

# -u sets origin main as default upstream so future pushes just need git push

# real world: first time publishing your project to github

# ── set up second clone to simulate a teammate ──

# open a second terminal and run this ONCE:

cd ..
git clone https://github.com/yourusername/git-drill.git git-drill-dev2

# creates a second local copy simulating a second developer

# real world: every teammate clones the repo to their own machine

# terminal 1 = git-drill (you)

# terminal 2 = git-drill-dev2 (teammate)

cd git-drill

# come back to your main folder, daily drill starts here

# ══════════════════════════════════════════

# DAILY DRILL

# ══════════════════════════════════════════

cd git-drill

# reset files fresh each day

echo 'console.log("hello")' > app.js
echo 'body { margin: 0 }' > style.css

# ── STAGE & INSPECT ──

git status

# shows what's changed, staged, or untracked

# real world: before every commit you run this to see exactly

# what you're about to commit — avoids accidentally committing

# .env files or forgetting a file

git diff

# shows line by line what changed in working directory, not staged yet

# real world: you edited a file, forgot what you changed,

# want to review it before staging

git add app.js

# stages one specific file

# real world: you changed 3 files but only one is ready to commit —

# stage just that one, leave the others for later

git diff --staged

# shows what's staged and will go into the next commit

# real world: last check before committing — catches debug logs

# or accidental whitespace changes you forgot to remove

git add .

# stages everything in the current directory

# real world: you're done with a feature and all changes belong

# in the same commit

git status

# run again to confirm everything is staged correctly

# real world: habit — always verify before committing

# ── COMMIT ──

git commit -m "feat: initial setup"

# saves a snapshot of staged changes with a message

# real world: you finished a unit of work and want to record it

# permanently in history

git log --oneline

# compact commit history — short hash and message per line

# real world: reviewing what happened recently, finding a commit

# hash to cherry-pick or revert, checking timeline before a PR

git commit --amend -m "feat: add app and style files"

# rewrites the last commit — changes message or adds more staged changes

# real world: just committed and noticed a typo in the message or

# forgot to include one file — ONLY before pushing, amending after

# push rewrites history and breaks everyone else's repo

git log --oneline

# ── BRANCH & MERGE ──

git branch

# lists all local branches, shows which one you're on

# real world: checking what branches exist before creating a new one

# or deciding what to merge

git checkout -b feature/login

# creates a new branch and switches to it

# real world: starting work on a new feature — never work directly

# on main, branching keeps your work isolated so main stays

# clean and always deployable

# modern way to do the exact same thing:

git checkout main
git switch -c feature/login

# switch -c is the newer command, same result as checkout -b

# real world: newer teams and docs use switch — good to know both

echo 'function login() {}' >> app.js

# >> appends to file, > overwrites

git add .
git commit -m "feat: add login function"

git checkout main
git merge feature/login

# merges the feature branch into current branch

# real world: feature is reviewed and approved, now integrating it

git log --oneline

git branch -d feature/login

# deletes the branch after merging

# real world: keeps branch list clean — merged branches are clutter

# ── STASH ──

echo 'function logout() {}' >> app.js

# simulate work in progress not ready to commit

git stash

# shelves uncommitted changes, reverts working directory to last commit

# real world: you're mid-feature when someone says drop everything and

# fix this prod bug now — stash your WIP, switch to main, fix the bug,

# come back and pop your stash

git status

# working directory is clean — stash hid everything

git stash list

# shows all stashed entries

# real world: you stashed things across different branches and

# need to find the right one

git stash pop

# restores most recent stash and removes it from the list

# real world: back from fixing the bug, continuing your feature

git stash
git stash drop stash@{0}

# deletes a specific stash without applying it

# real world: stashed something but decided to throw

# that whole approach away

# ── UNDO & RECOVER ──

echo 'bad code' >> app.js
git add .
git commit -m "bad commit"

git log --oneline

git reset --soft HEAD~1

# undoes last commit, keeps changes STAGED

# real world: committed too early, forgot to include one more file —

# work is safe, just uncommitted, adjust and recommit

git log --oneline

git commit -m "bad commit again"

git reset --mixed HEAD~1

# undoes last commit, UNSTAGES the changes back to working directory

# real world: committed the wrong files together — re-stage them

# properly and make cleaner separate commits

git log --oneline

git commit -m "bad commit again"

git reset --hard HEAD~1

# undoes last commit AND nukes the changes completely

# real world: committed garbage and want to pretend it never happened

# WARNING — destructive, changes are gone unless you use reflog

git log --oneline

# safe undo via revert

echo 'another change' >> app.js
git add .
git commit -m "chore: another change"

git revert HEAD --no-edit

# creates a NEW commit that undoes the last commit

# real world: bad commit is already pushed and teammates pulled it —

# you cannot reset because that rewrites shared history —

# revert is safe because it adds a new commit instead of erasing one

git log --oneline

# restore a file

echo 'dirty change' >> app.js

git restore app.js

# discards unstaged changes in a file, reverts to last commit state

# real world: experimenting in a file, made a mess, want to throw

# it away without affecting anything else

git status

# ── REMOTE ──

git remote -v

# shows remote URLs for fetch and push

# real world: checking which remote your repo is connected to,

# verifying origin, or checking if upstream is added

git fetch origin

# downloads latest changes from github but does NOT merge them

# real world: you want to see what teammates pushed before deciding

# whether to merge or rebase — fetch first, inspect, then decide

git pull origin main

# fetch + merge in one command

# real world: starting your day — pull latest main before creating

# a new feature branch so you start from the latest code

# push a feature branch specifically and set its upstream:

git checkout -b feature/payments
echo 'function payment() {}' >> app.js
git add .
git commit -m "feat: add payment function"

git push -u origin feature/payments

# pushes the feature branch to github and sets upstream tracking

# real world: you want to share your feature branch so a teammate

# can review it or so you can open a PR — -u means future git push

# on this branch works without specifying origin feature/payments

git push

# after upstream is set, this is all you need

# real world: pushing new commits on a branch you've already pushed before

git checkout main

# ── CHERRY-PICK ──

git checkout -b feature/dashboard
echo 'function dashboard() {}' >> app.js
git add .
git commit -m "feat: add dashboard"
echo 'function charts() {}' >> app.js
git add .
git commit -m "feat: add charts"

git log --oneline

# copy the hash of "feat: add charts"

git checkout main

git cherry-pick <paste-hash-here>

# applies one specific commit from another branch onto current branch

# real world: a critical bug fix is on a feature branch that's not

# ready to ship — cherry-pick just that fix onto main so production

# gets it without waiting for the whole feature

git log --oneline
git push

git branch -d feature/dashboard

# ── REFLOG ──

git reflog

# shows every single HEAD movement — every checkout, reset, commit, merge

# git keeps this for 30 days

# real world: you did git reset --hard and lost commits that weren't pushed —

# reflog lets you find the hash from before the reset and recover everything

# this has literally saved people's jobs

# to recover lost work:

# find the entry in reflog, then:

# git reset --hard HEAD@{n}

# ── BISECT ──

git bisect start

# starts binary search through commit history

git bisect bad

# marks current commit as broken

git bisect good <paste-an-older-hash-from-log>

# marks a known good commit — git checks out the midpoint between them

# real world: something broke in the last 60 commits and you have no

# idea where — bisect binary searches so you only need ~6 checks

# instead of checking all 60 one by one

git bisect good

# or git bisect bad depending on whether midpoint has the bug

# keep going until git identifies the exact breaking commit

git bisect reset

# exits bisect mode, returns to your original branch

# ── MERGE CONFLICT ──

git checkout -b feature/conflict
echo 'console.log("feature version")' >> app.js
git add .
git commit -m "feat: feature version"

git checkout main
echo 'console.log("main version")' >> app.js
git add .
git commit -m "feat: main version"

git merge feature/conflict

# FAILS with a conflict — both branches edited the same area

# git marks the conflict in app.js like:

# <<<<<<< HEAD

# console.log("main version")

# =======

# console.log("feature version")

# >>>>>>> feature/conflict

# real world: two devs edited the same file simultaneously —

# happens constantly — open the file, decide the correct code,

# delete the markers, save

git add app.js

# marks conflict as resolved

git commit

# completes the merge

git push
git branch -d feature/conflict

# ── SQUASH MERGE ──

git checkout -b feature/squash
echo 'wip 1' >> app.js && git add . && git commit -m "wip: step 1"
echo 'wip 2' >> app.js && git add . && git commit -m "wip: step 2"
echo 'wip 3' >> app.js && git add . && git commit -m "wip: step 3"

# simulate a messy feature branch with WIP commits — very normal in real work

git checkout main

git merge --squash feature/squash

# collapses ALL commits from the branch into one staged changeset

# does not create a commit yet — you do that next

# real world: feature branch has 15 wip and fix typo commits —

# squash merge makes main show one clean commit instead of all that noise

git commit -m "feat: squash all steps into one"
git log --oneline
git push
git branch -d feature/squash

# ── REBASE BEFORE PR ──

git checkout -b feature/rebase
echo 'function rebase1() {}' >> app.js && git add . && git commit -m "feat: rebase step 1"
echo 'function rebase2() {}' >> app.js && git add . && git commit -m "feat: rebase step 2"

git fetch origin

git rebase origin/main

# replays your branch commits on top of latest main

# your commits get rewritten as if you branched off latest main all along

# clean linear history, no merge commits

# real world: standard workflow before opening a PR — rebase so the

# reviewer sees clean history with no conflicts

# if conflicts appear during rebase:

# fix the file → git add . → git rebase --continue

git push --force-with-lease

# force push your rebased branch

# --force-with-lease is safer than --force — it refuses to push if

# someone else pushed to this branch since your last fetch

# real world: after rebase git requires force push because commit

# hashes changed — always use --force-with-lease never --force

git checkout main
git merge feature/rebase
git push
git branch -d feature/rebase

# ── FORK WORKFLOW ──

# this simulates contributing to someone else's open source project

# step 1 — fork on github.com (click fork button on any repo)

# step 2 — clone YOUR fork:

# git clone https://github.com/yourusername/someone-elses-repo.git

# step 3 — add the original repo as upstream:

git remote add upstream https://github.com/originalowner/originalrepo.git

# real world: you forked a repo, now you need to track the original

# so you can pull in their updates

git remote -v

# you should now see both origin (your fork) and upstream (original)

git fetch upstream

# download latest changes from the original repo

# real world: the original project moved forward since you forked it

git merge upstream/main

# bring those changes into your local main

# real world: keeping your fork in sync with the original project

# before you start new work or raise a PR to them

# ── TEAM COLLABORATION WITH TWO CLONES ──

# switch to terminal 2 (git-drill-dev2) and simulate a teammate:

cd ../git-drill-dev2
git pull origin main
echo 'function dev2Feature() {}' >> app.js
git add .
git commit -m "feat: dev2 adds a feature"
git push origin main

# real world: your teammate finished something and pushed it

# switch back to terminal 1 (git-drill):

cd ../git-drill
git fetch origin

# see what teammate pushed before merging

git pull origin main

# real world: you start your day pulling latest so you're not

# working on stale code

# simulate a real conflict between two devs:

# in terminal 2 (dev2):

cd ../git-drill-dev2
echo 'console.log("dev2 was here")' >> app.js
git add . && git commit -m "feat: dev2 edit" && git push

# in terminal 1 (dev1) — WITHOUT pulling first:

cd ../git-drill
echo 'console.log("dev1 was here")' >> app.js
git add . && git commit -m "feat: dev1 edit"
git pull origin main

# conflict — open app.js, fix it, then:

git add app.js
git commit -m "fix: resolve conflict with dev2"
git push

# real world: most common team scenario you will face every week

# ── CONVENTIONAL COMMITS — practice saying these out loud ──

# format: type(scope): description

# feat: add Google OAuth login

# fix: correct JWT expiry calculation

# chore: update dependencies

# refactor: extract auth middleware

# docs: add API setup instructions

# test: add unit tests for login route

# style: fix indentation in app.js

# perf: cache user sessions in redis

# real world: most companies follow this standard —

# it keeps history readable and powers auto-generated changelogs

# types you must know: feat fix chore refactor docs test style perf

# ── GIT FLOW — branch naming ──

# full git flow:

# main → production only

# develop → integration branch

# feature/\* → new features, branch off develop

# fix/\* → bug fixes

# hotfix/\* → urgent prod fixes, branch off main

# release/\* → release prep

# startup version (what most companies actually use):

# main → production

# feature/\* → everything branches off main

# practice creating them:

git checkout -b fix/jwt-refresh
git checkout main
git checkout -b hotfix/payment-crash
git checkout main
git branch

# real world: branch names tell the whole team what you're working on

# at a glance — feature/socket-chat is instantly clearer than rahul-branch-2

# ── Q&A — answer every one out loud, no looking ──

# 1. When would you cherry-pick instead of merge?

# 2. You did git reset --hard and lost your work. What do you do?

# 3. How would you find which commit introduced a bug?

# 4. How do you handle merge conflicts?

# 5. What's squash merge and why do teams use it?

# 6. What's your workflow before raising a PR?

# 7. Difference between merge commit, squash merge, and rebase merge?

# 8. Walk me through your git workflow on a real project.

# 9. Have you ever had to recover lost work in git?

# 10. How do you handle a situation where your branch has conflicts with main?

# 11. What's a PR under the hood?

# 12. How do you write commit messages?

# 13. How do you structure branches on a project?

# 14. What's the difference between git fetch and git pull?

# 15. What's --force-with-lease and why is it safer than --force?

# 16. What's the difference between fork and clone?

# 17. What's the difference between checkout -b and switch -c?
