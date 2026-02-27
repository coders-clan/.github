# Git Worktree — Quick Guide

## What is a Worktree?

A worktree lets you have **multiple working directories** for the same repo, each on a different branch — at the same time. No more `git stash` or `git checkout` to switch context.

Regular git: one folder, one branch at a time.
Worktrees: multiple folders, multiple branches, all live.

They all share the same `.git` history.

---

## Essential Commands

### Create a worktree

```bash
# From your main repo directory
git worktree add ../my-worktree -b my-new-branch

# Or attach to an existing branch
git worktree add ../my-worktree existing-branch
```

This creates a new folder `../my-worktree` checked out to that branch.

### Work in it

```bash
cd ../my-worktree
# edit files, run dev server, etc — it's a full repo copy
git add .
git commit -m "my changes"
git push -u origin my-new-branch
```

### List all worktrees

```bash
git worktree list
```

Output shows each worktree path, its HEAD commit, and branch:

```
/Users/me/project           abc1234 [main]
/Users/me/project-wt1       def5678 [DT-595]
/Users/me/project-wt2       abc1234 [bugfix] prunable
```

`prunable` = the worktree folder was deleted but git still tracks it.

### Remove a worktree (IMPORTANT)

```bash
# Go back to main repo first
cd /Users/me/project

# Remove the worktree
git worktree remove ../my-worktree
```

### Prune dead worktrees

```bash
git worktree prune
```

Cleans up entries for worktrees whose folders no longer exist.

---

## The Branch Lock Rule

**A branch can only be checked out in ONE worktree at a time.**

If worktree `/wt-1` is on branch `DT-595`, then:

```bash
git checkout DT-595  # from main repo
# fatal: 'DT-595' is already checked out at '/wt-1'
```

This is by design — it prevents two directories from making conflicting changes to the same branch.

### Fix: Unlock a locked branch

```bash
git worktree list                  # find which worktree holds it
git worktree remove <worktree-path>  # remove it, branch unlocks
git checkout DT-595                # now works
```

---

## Claude Code Worktrees

Claude Code creates worktrees under `.claude/worktrees/` with random names like `cuddly-noodling-pine`. These are auto-created per session.

**What can go wrong:**
- Session ends without committing → worktree left behind as `prunable`
- Branch stays locked to the dead worktree
- You can't checkout that branch anymore

**Fix:**

```bash
# From main repo root
git worktree list                          # spot the dead one
git worktree remove .claude/worktrees/<name>  # remove it
```

---

## Best Practices

1. **Always commit or stash** before ending a worktree session
2. **Run `git worktree list`** regularly to check for orphans
3. **Never delete worktree folders manually** — use `git worktree remove`
4. **Use `git worktree prune`** to clean up stale entries
5. **Name worktrees clearly** so you know what branch they hold:
   ```bash
   git worktree add ../dt-595-worktree DT-595
   ```

---

## Cheat Sheet

| Action | Command |
|--------|---------|
| Create worktree + new branch | `git worktree add <path> -b <branch>` |
| Create worktree on existing branch | `git worktree add <path> <branch>` |
| List all worktrees | `git worktree list` |
| Remove a worktree | `git worktree remove <path>` |
| Prune dead entries | `git worktree prune` |
| Unlock a branch | Remove the worktree that holds it |

## Graphs 
<img width="1090" height="660" alt="image" src="https://github.com/user-attachments/assets/e353ad62-cd1f-4f40-b295-ec1f936529ba" />


<img width="970" height="700" alt="image" src="https://github.com/user-attachments/assets/2b1ef4f3-2b42-405d-9aaf-7df5e6259b17" />


<img width="1060" height="690" alt="image" src="https://github.com/user-attachments/assets/c03d0d73-4f9d-4828-9000-9672c44ab59d" />


