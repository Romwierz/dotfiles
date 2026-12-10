### Create config for specific directory

The config will be applied to all git repositories within this directory.
For example, create configuration for `~/work` directory.

Create config file `~/.config/git/config-work`:
```
[user]
    name = John Worker
    email = jworker@email.com
```

Add to local git config `~/.config/git/gitconfig.local`:
```
[includeIf "gitdir:~/work/"]
    path = ~/.config/git/config-work
```
