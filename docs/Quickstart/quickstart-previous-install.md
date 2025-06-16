---
title: Previous Install
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## Users with previous `ascend` tool installs

If you have previously installed other Ascend CLI tools that go by the same command name - `ascend` - read on.

If this happens to you, check to make sure that the `ascend` command is pointing at the right executable.  For example, on Linux/Unix/MacOS run `which ascend` - the path printed should point at the executable in your virtual environment.  If it does not, read on.

Some shells, like bash/zsh/fish, maintain a shell cache of commands which may cause an issues running the CLI.  For those shells, you might try clearing your shell cache (this does not affect your shell history) by running:

```shell Clearing shell command cache on bash/zsh/fish
hash -r
```

...then try to run the `ascend` command again.

If you no longer need the previously installed `ascend` tools, we recommend that you uninstall them to avoid this issue.
