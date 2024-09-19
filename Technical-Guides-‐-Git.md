[![Git](https://imgs.xkcd.com/comics/git.png)](https://xkcd.com/1597/)

## 📋 Description

[Git] is a _distributed version control system_ (DVCS). You can interact with it via the `git` CLI, or various GUI tools including the GitHub web interface.

Most of our repos have two (sometimes three) deployed branches, whose names correspond with the environment they're deployed to

It's a very powerful tool, but if misused can create [very confusing results](https://x.com/HenryHoffman/status/694184106440200192).

## ✅ Do

### Know your repo state

<details>
<summary>Keep track of what state your repository is in by regularly running <code>git status</code> and carefully reading what it says.</summary>

Run `git status` frequently, as often as between every other command you're running, to make sure you know exactly what changes you're making. Keep an eye on which branch you're on, which files you've changed (and which you've added that aren't yet being tracked) and which changes are _staged_ (i.e. prepared for inclusion in the next commit). If you see something unfamiliar or unexpected (e.g. _"You are currently rebasing."_) make sure you stop, understand and resolve it _before_ trying to keep working on top of it - in the worst case, your work may become unrecoverable otherwise.

</details>

## 🤔 Consider

### Configuring `git`

<details>
<summary>Adding some configuration to create aliases and override some less helpful default behaviour can make using the <code>git</code> CLI much easier.</summary>

For example, you can run the following as a shell script on Linux/macOS:

```bash
#!/bin/sh

## Aliases - selected from https://github.com/pivotal/workstation-setup
git config --global alias.ci commit
git config --global alias.co checkout
git config --global alias.ds "diff --staged"
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative"
git config --global alias.st status

## Config - selected from https://jvns.ca/blog/2024/02/16/popular-git-config-options/
git config --global branch.sort "-committerdate"
git config --global diff.algorithm histogram
git config --global diff.context 10
git config --global log.date iso
git config --global merge.conflictstyle zdiff3
```

This will give you a few shortcuts to do frequent actions with fewer keystrokes (try using `git st` instead of `git status`, for example) and some other selected configuration.

</details>

### GUIs

<details>
<summary>It can be helpful to use a tool that can give you a more graphical interface to your branches and commits. But remember: the <code>git</code> CLI works everywhere, you might not always have access to other UIs.</summary>

For example, you may already have [GitHub Desktop](https://desktop.github.com/) installed from the CYF course. Many IDEs (including [Visual Studio Code](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git) and e.g. JetBrains' [WebStorm](https://www.jetbrains.com/help/webstorm/using-git-integration.html)) have their own version control integration. There are also specific tools optimised around working with `git` in _and out_ of GitHub, like [Tower](https://www.git-tower.com/).

</details>

## ❌ Don't

### Make meaningless commit messages

<details>
<summary>Think of commit messages like <a href="https://github.com/CodeYourFuture/cyf-tech-products/wiki/Style-Guides-%E2%80%90-Comments">comments</a> - they should add context telling the reader <em>why</em> those changes were made.</summary>

Although you _can_ use the [`--message`/`-m`](https://git-scm.com/docs/git-commit#Documentation/git-commit.txt--mltmsggt) option to add the message inline, it's easier to write a good, multi-line commit message with sensible line lengths in an actual text editor (it's usually something lightweight like `vim` or `nano` by default, but you can use e.g. [VS Code](https://code.visualstudio.com/docs/sourcecontrol/overview#_vs-code-as-git-editor) for this too).

</details>

### Just commit everything

<details>
<summary><code>git add .</code> is the easiest way to make a commit but also the easiest way to include things you didn't intend to! Be the first reviewer of your own work, give yourself the chance to spot simple errors or e.g. debugging code you've left lying around.</summary>

Use the [`--patch`/`-p`](https://git-scm.com/docs/git-add#Documentation/git-add.txt--p) option to interactively review each change and decide what you want to stage for the next commit. This will show you all of your changes bit-by-bit and for each one give you the option to:

 - `y` stage the change
 - `a` stage the change and subsequent changes in the same file (useful for generated files like e.g. `package-lock.json` or `yarn.lock`)
 - `n` don't stage the change 
 - `d` don't stage the change or subsequent changes in the same file
 - `q` stop reviewing changes

If you've created _new_ files, you'll see the following in your status:

```bash
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        # ... files and directories
```

So that these will be included as part of what you're reviewing, use the [`--intent-to-add`/`-N`](https://git-scm.com/docs/git-add#Documentation/git-add.txt--N) option; run e.g. `git add -N <files-or-directories>` to start tracking those files, but **not** stage all of their content without review.

</details>

## 📚 Resources

- 📖 [Git documentation][git]
- 📖 [Git articles](https://jvns.ca/#git) by Julia Evans
- 📖 [Tell Git Your Intentions](https://nodunayo.medium.com/tell-git-your-intentions-1ed062294320) by Nadia Odunayo

[git]: https://git-scm.com/