[🌐 Traducir al español](https://translate.google.com/translate?sl=en&tl=es&u=https://github.com/WilmerPrada/cursos-programacion/blob/main/git-y-github/02-branches.md)

# Lesson 02 · Branches: Work Without Breaking `main`

## Goal

By the end of this lesson you will be able to create a branch, work on it safely, switch back to `main`, and merge your finished work into `main`. Branches are how real teams build new features without putting the working version of a project at risk.

## What is a branch?

Think of your project history as a road. The `main` branch is the main road: it should always contain a version that works. A branch is a side road that starts from a point on the main road. You can experiment there freely. If the experiment works, you merge it back into `main`. If it does not, you delete the branch and `main` was never touched.

A branch in Git is simply a movable label pointing at a commit. Creating one is instant and costs almost no disk space, so professionals create branches all the time — usually one branch per feature or fix.

## Step by step

Start inside a repository that already has at least one commit (see Lesson 01).

### 1. See your current branches

```bash
# List local branches; the asterisk marks the one you are on
git branch

# Show the branch name plus the latest commit of each branch
git branch -v
```

### 2. Create a branch and switch to it

```bash
# Create a new branch called feature/greeting and switch to it
git switch -c feature/greeting
```

Branch names are usually short and descriptive, in lowercase, with hyphens instead of spaces. Common prefixes are `feature/` for new functionality and `fix/` for bug fixes.

> On older Git versions, `git checkout -b feature/greeting` does the same thing. `git switch` is the modern, clearer command.

### 3. Work and commit on the branch

```bash
# Create a new file while on the feature branch
echo "Hello from my first branch!" > greeting.txt

# Stage and commit it, just like on main
git add greeting.txt
git commit -m "Add greeting file on feature branch"

# Confirm where you are and what the history looks like
git log --oneline --graph --all
```

Notice that `main` still points at the older commit. Your new commit exists only on `feature/greeting`.

### 4. Switch back to `main`

```bash
# Return to the main branch
git switch main

# The greeting file is not here: it lives only on the feature branch
ls
```

This is the magic of branches: each one shows you its own version of the project files.

### 5. Merge the branch into `main`

When the feature is ready and tested, bring it into `main`:

```bash
# Make sure you are on main first
git switch main

# Merge the feature branch into main
git merge feature/greeting
```

Because `main` had not changed since the branch was created, Git performs a *fast-forward* merge: it simply moves the `main` label forward to your new commit. Now `greeting.txt` appears on `main` too.

### 6. Delete the merged branch

```bash
# Delete the branch; its commits are already safe in main
git branch -d feature/greeting
```

The lowercase `-d` is safe: Git refuses to delete a branch whose work has not been merged yet.

### 7. Push everything to GitHub

```bash
# Upload the updated main branch
git push origin main
```

If you want to share a branch before merging it (for example, to ask for a review), push the branch itself:

```bash
# Push the branch and set up tracking with GitHub
git push -u origin feature/greeting
```

## Good habits

- **One branch per task.** Small, focused branches are easy to review and merge.
- **Keep `main` working.** Never commit half-finished experiments directly to `main`.
- **Merge often.** The longer a branch lives apart from `main`, the harder the merge can become.
- **Delete merged branches.** A clean branch list is easier to understand.

## Exercises

### Exercise 1

In your practice repository, create a branch called `feature/about`, add a file `about.md` with two lines about the project, commit it, switch back to `main`, and check that `about.md` is not visible there.

<details>
<summary>Show solution</summary>

```bash
git switch -c feature/about
echo "# About this project" > about.md
echo "A small project to practice Git branches." >> about.md
git add about.md
git commit -m "Add about page"
git switch main
ls          # about.md should NOT be listed here
```

</details>

### Exercise 2

Merge `feature/about` into `main`, delete the branch, and push `main` to GitHub. Verify with `git log --oneline` that the "Add about page" commit is now in the history of `main`.

<details>
<summary>Show solution</summary>

```bash
git switch main
git merge feature/about
git branch -d feature/about
git push origin main
git log --oneline   # The newest commit should be "Add about page"
```

</details>

### Exercise 3

Create a branch `fix/typo`, change one word in any existing file, commit the change, and push the branch to GitHub **without** merging it. Then check on GitHub that the branch appears in the branch selector.

<details>
<summary>Show solution</summary>

```bash
git switch -c fix/typo
# Edit a file, for example fix a word in README.md
git add README.md
git commit -m "Fix typo in README"
git push -u origin fix/typo
git switch main
```

On GitHub, open your repository and click the branch selector (it normally says `main`): `fix/typo` should now be listed.

</details>

## Summary

- A branch is a lightweight label on a commit; creating one is instant.
- `git switch -c name` creates a branch and moves you onto it.
- Work committed on a branch does not affect `main` until you merge.
- `git merge branch` brings the work into your current branch.
- `git branch -d branch` safely deletes a branch that is already merged.
- Push branches with `git push -u origin branch` to share them on GitHub.

## Next lesson

**Lesson 03 · Resolving merge conflicts** — what happens when two branches change the same lines, and how to fix it calmly, step by step.

---

© 2026 Wilmer Prada. All rights reserved.
