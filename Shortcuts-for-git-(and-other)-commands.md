One easy way to create shortcuts for common git commands is to use bash aliases. E.g., this way you can simply type `gs` rather than `git status`.

1. Find and open `.bash_profile` as a text file

    - E.g., my `.bash_profile` is in `Mac/Users/tcejka`.

2. Add the aliases that you want to create using the `alias` command:

    alias [shortcut] = '[command]'

3. Save the `.bash_profile`. 

4. Restart your terminal/SSH session or type `source ~/.bash_profile` in the terminal for the change to take effect.

#### Example:

```
#[Aliases]
alias ga='git add'
alias gc='git commit'
alias gs='git status'
alias gb='git branch'
alias glast='git log -1'
```

You can also create aliases for other SSH commands, e.g.:

```
alias cdu='cd repo/uieip'
alias hist='history 20'
```
