---
title: Install
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# Installation

## Prerequisites

Ascend is supported on Python 3.10.x to 3.11.x.  Check your python version before installing by running one of the following commands:

```shell If using python3 command...
python3 --version
```
```shell If using python command...
python --version
```
```shell If using py command (common on Windows)
py --version
```

> 📘
>
> If this returns Python 2.x, then ensure you run the example code with `python3` and `pip3` commands.

## Configure

### Set up a virtual environment:

```shell
mkdir my_ascend
cd my_ascend
python -m venv .venv
```

Next, activate the virtual environment.

On Linux/Unix/Mac, run:

```shell Activate virtualenv on Linux/Unix/Mac
source .venv/bin/activate
```

On Windows, run:

```shell Activate virtualenv on Windows
.venv\Scripts\activate
```

When you went to exit the virtual environment later (not now!), typing `deactivate` and pressing enter will do so.

### Set up user profile `profile.yaml`

#### On Linux/Unix/Mac:

Create a new user profile `~/.ascend/profile.yaml` with the following contents:

```yaml ~/.ascend/profile.yaml
cli:
  log_level: INFO
  log_file_path: ~/.ascend/logs/ascend.log.json
  log_file_max_bytes: 10485760
  log_file_backup_count: 10
```

#### On Windows:

> 📘
>
> On Windows, when running shell commands to reference your home directory, you can use `%USERPROFILE%` for `cmd` or `$env:USERPROFILE` for PowerShell.  Be sure to use backslashes vs. forward slashes.  The examples assume the Windows `cmd` shell/command prompt is used.
>
> In Ascend YAML config files, always use `%USERPROFILE%`, not `$env:USERPROFILE`.

Create a new user profile with the following contents in your `%userprofile%` directory (e.g. `C:\Users\<username>`).

First create a new subdirectory:

```shell
mkdir %userprofile%\.ascend
```

Then create the file `profile.yaml` in that subdirectory:

```yaml %userprofile%.ascend\profile.yaml
cli:
  log_level: INFO
  log_file_path: \%userprofile\%\.ascend\logs\ascend.log.json
  log_file_max_bytes: 10485760
  log_file_backup_count: 10
```

NOTE: to use the variable `%userprofile%` in this file, you must escape the "percent-sign" characters with slashes as in the example.

{/*- TODO: There are also [advanced options](doc:user-profile-advanced) available for your user profile. //*/}

## Install

Install `ascend-core` using `pip`:

```shell
pip install <name-or-module-url>
```

> 📘
>
> If you have multiple Python interpreters installed, you can run `python -m pip install <name-or-module-url>` to ensure it uses Python from the virtual environment you configured and activated earlier.

## Test

After installation completes, run the `ascend` command to view the built-in CLI help:

```shell
ascend
```

This should print the CLI usage documentation.

> 📘
>
> Did you receive an error message trying to run, and previously installed a different `ascend` command line tool?  Check [this documentation](doc:quickstart-previous-install) if this occurs.

## Create

Create your first project:

```shell
ascend create project my_first_project
```

## Run

Run your first flow:

```shell
ascend run flow my_first_project my_flow --deployment local
```

This is a sample flow that runs entirely locally, so you can get a feel for what is possible!

## Done

You're ready to rock and roll!  Let's get to building with Ascend 🚀!

## Learn More

When you're ready to have more fun and build a new flow, head over to our [My First Flow](doc:quickstart-my-first-flow) tutorial!
