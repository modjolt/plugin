# ModJolt

You ask a coding agent to add a feature to an open-source app you actually use. It does. What you get is a fork, and the next release throws the change away.

ModJolt keeps that change as a mod: the behaviour, checks that re-run when the app updates, and a pin you can share. Your agent writes the change. ModJolt makes it reusable. You approve it in your own terminal before anything from the mod runs. Share the feature, not the fork.

This is the Claude Code plugin for that. Vibe modding: game modding for everyday open-source software, powered by AI. It is a pre-release. There is no account.

Add the plugin in Claude Code:

```
/plugin install modjolt --marketplace modjolt/plugin
```

That line installs these instructions. It does not install the `modjolt` command.

## What installing this plugin does

It teaches Claude Code the workflow. It does not install the `modjolt` command, and it does not download an app by itself. These files are instructions. They do not contact a server.

When you ask Claude to use them, Claude runs the ModJolt command-line tool, which you install from [modjolt/modjolt](https://github.com/modjolt/modjolt). That tool then downloads the open-source app you named. If you ask it to search public mods, the words you give `modjolt find` are sent to GitHub. Someone else's mod does not run until you approve that exact mod in your own terminal. An agent cannot approve it for you.

The command `/modjolt:try-pyenv` is the demonstration that can be finished on an Apple silicon Mac with no browser and no virtual machine: pyenv, opt-in, reads `requires-python` from `pyproject.toml`.

## Where a mod can actually be installed

The Mac path with no extra setup is pyenv, plus two other mods named on the project page (changelog links for npm-check-updates, and a delay for json-server). Mods whose checks drive a browser can be verified on a Mac only after you install Lima yourself and run `modjolt vm setup` once. That result is labelled as a Linux VM on the Mac, not as a native Mac app. Linux has been verified in Debian 13 virtual machines, not on real hardware and not in a desktop session. Windows is not supported.

Nothing here is a completed install by someone outside the project. If you finish one, the project page has a "Did it work for you?" link. That report is the useful reply.
