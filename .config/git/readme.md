### Create config for specific non-git directory

For example, create configuration for `~/work` directory.

Create config file `~/.config/git/config-work`:
```
[user]
    name = John Worker
    email = jworker@email.com
```

Add to local git config `~/.config/git/local`:
```
[includeIf "gitdir:~/work/"]
    path = ~/.config/git/config-work
```
