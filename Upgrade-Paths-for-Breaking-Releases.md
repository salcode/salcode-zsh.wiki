While we strive to maintain backwards-compatibility (BC), this is not always in the best interest of the project.

When we break BC, we will make a major version increment (since we follow [SEMVER](https://semver.org/) for our version numbers) and we'll document the recommended way(s) to handle the upgrade on this page.

## 2.0.0

In release `2.0.0` we've replaced the `gl` function with an alias to `git lg`, this maintains the current functionality when the user has an existing Git alias for `git lg`. However, if the user does _not_ have a Git alias for `git lg`, this now results in an error that looks something like the following.

> ```
> git: 'lg' is not a git command. See 'git --help'.
>
> The most similar command is  
>        log
> ```

Previously, in this situation `gl` would fallback to running `git log --oneline --graph`.

The recommended resolution is to create a Git alias for `git lg` by running the following command once, which will add the alias to your global Git configuration.

```
git config --global alias.lg "log --oneline --graph"
```

### Alternatives

You could fork this project and modify the `gl` alias in this project to

```
alias gl="git log --oneline --graph"
```

which would also maintain the current behavior.