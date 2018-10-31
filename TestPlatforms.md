We try to make LKPY usable in a wide range of test environments.  Some of these are routinely exercised in our CI environment; others require manual testing.

Our basic target is to support Python version 3.5 and later on Windows, macOS, and Linux.  We optimize for Conda-based installs, but LKPY should work in any supported Python environment.  This optimization priority means that we are fine with optimizations that work in Conda-provided Python environments but are harder to get working in other settings.  One specific class of such optimizations is using direct MKL calls (typically via CFFI) to accelerate some operations; we always provide a fallback using SciPy.

Our minimum Python version is the latest available in default repositories for the current stable or long-term support release of the major Linux distributions (Ubuntu, CentOS/RHEL, and Debian).  Since RHEL7 does not ship Python 3, we use the version in EPEL as our baseline.  As of August 2018, this means we support Python 3.5, the latest shipped in Debian Stretch.

## Linux

Pythons:

- Conda Python 3.6–3.7, Conda GCC
- System Python (when >= 3.5), System GCC
- Vanilla Python 3.5–3.7 (with [pyenv](https://github.com/pyenv/pyenv) or [Docker](http://hub.docker.com/_/python)), System GCC

Distributions:

- Conda (any Linux distro)
- Debian Stable (Stretch)
- Latest Ubuntu LTS
- Latest RHEL/CentOS with Python from EPEL
- Alpine is nice-to-have but not currently tested

CI runs Vanilla Python 3.5-3.7 and Conda Python 3.6–3.7 on Ubuntu 16.04.

## Windows

Pythons:

- Conda Python 3.6–3.7
- Vanilla Python 3.6–3.7 ([Scoop](https://scoop.sh) is useful for installing)

## macOS

Pythons:

- Conda Python 3.6–3.7

Potential future Pythons to target:
- Homebrew Python
- Vanilla Python 3.5–3.7 (from pyenv?), system `clang`, no OpenMP