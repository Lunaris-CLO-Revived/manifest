# Lunaris-CLO-Revived

## Set up your machine

You must run a 64-bit Linux distribution to build Lunaris-CLO-Revived.
Follow the system setup instructions on the [Android Open Source Project website](https://source.android.com/source/initializing.html#setting-up-a-linux-build-environment).
Google provides Ubuntu-specific setup packages and instructions.
Complete the environment setup before you proceed.

## Obtain the source

[Repo](https://source.android.com/source/developing.html) is a tool provided by Google that simplifies using [Git](https://git-scm.com/book) with Android source trees.

### Install Repo

Create a directory for `repo` and add it to your `PATH`:
```bash
mkdir -p ~/.local/bin
export PATH=~/.local/bin:$PATH
```

Download the `repo` binary:
```bash
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.local/bin/repo
```

Make the binary executable:
```bash
chmod a+x ~/.local/bin/repo
```

### Initialize Repo

Create a working directory on a case-sensitive filesystem and navigate into it.
Replace `WORKSPACE` with your chosen directory path.
```bash
mkdir WORKSPACE
cd WORKSPACE
```

Initialize the manifest repository:

> [!IMPORTANT]
> Configure your real name and email address in Git before you initialize Repo if you plan to submit patches.

```bash
repo init -u https://github.com/Lunaris-CLO-Revived/manifest -b 17
```

### Download the source tree

Run `repo sync` to pull upstream source code.

> [!NOTE]
> Initial synchronization downloads the entire source history and takes significant time.

The `-j` option specifies the number of concurrent network jobs.
```bash
repo sync --current-branch --no-tags -j4
```

> [!TIP]
> A value of four jobs (`-j4`) works well for most internet connections.
> Adjust this value based on your connection speed.

#### Sync specific projects

You can synchronize individual projects instead of the entire source tree.
Specify projects by repository path or remote name.

> [!WARNING]
> Partial synchronization can cause build failures if changes span across projects.

For example, specify `frameworks/base`:
```bash
repo sync frameworks/base
```

## Build

The bundled builder script `./rom-build.sh` automates all build steps for a target device.
Provide the target device codename as the argument.

Navigate to your workspace root and execute the build script:
```bash
cd WORKSPACE
./rom-build.sh DEVICE
```

## Licensing

### Source code

The codebase uses the Apache License, Version 2.0 unless otherwise specified.
Retain all copyright and license notices when you use or modify the source code.
State any modifications you make to the code.
Read the full license text at https://www.apache.org/licenses/LICENSE-2.0.
