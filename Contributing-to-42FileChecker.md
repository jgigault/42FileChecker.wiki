Please
***

##### 1. Fork
*(to be written)*

##### 2. Create a new branch from master
*(to be written)*

##### 3. Make a Pull Request
*(to be written)*

##### 4. Rebase the Pull Request
Once you completed a Pull Request, there's often a few dirty commits you made quickly and that you would like to hide (e.g. `ok` or `fix f***ing segfault`)
*(to be written)*

##### 5. Merge
*(to be written)*

***

### Tips

##### <a name="tip1"></a>Rebasing a Pull Request
Rebasing consists in rewriting and/or grouping a number of recent commits of a branch, to make them clean and more explicit. Suppose you have these 5 last commits in a branch called `patch-1`:
```bash
git log --oneline

94b2ae8 finally ok
60fdff5 small changes
fd5b463 fix f***ing segfault
6fe7487 use ft_memmove instead of ft_putchar
636da7b first commit
...
```

We want to group them in a single commit and to rename it properly by `bug fix: segfault on libft`. First, run `git rebase` in interactive mode and specify the number of commits you want to rebase (here is 5):
```bash
git rebase -i HEAD~5
```

It opens the editor that is configured for git, and displays a list of instruction, one for each commit:
```
pick 636da7b first commit
pick 6fe7487 use ft_memmove instead of ft_putchar
pick fd5b463 fix f***ing segfault
pick 60fdff5 small changes
pick 94b2ae8 finally ok
```

The commits are sorted from oldest to newest. The first word of each line is a git command (`pick` by default). There are 6 available commands that are described just below in the same screen. Suppose you know what each commit means, the simplest way to group them in a single one, and to rename it properly, is to use `reword` for the first commit and `fixup` for all others like below:
```
reword 636da7b first commit
fixup 6fe7487 use ft_memmove instead of ft_putchar
fixup fd5b463 fix f***ing segfault
fixup 60fdff5 small changes
fixup 94b2ae8 finally ok
```
That means you will be asked only for editing the first commit message, which will contain all changes made in the 5 commits. Now, save and quit the editor, a new screen appears with the first commit message:
```
first commit
```
Edit the message properly (the first line is the title of the commit, you can add more info by adding new lines):
```
bug fix: segfault on libft

that commit fixes a bad behavior in libft resulting in a segfault
```
Finally, save and quit the editor, git tells you a success message after rebasing (or invites you to fix conflicts if necessary!):
```
Successfully rebased and updated refs/heads/patch-1.
```