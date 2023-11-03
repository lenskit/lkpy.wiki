We try to make LKPY usable in a wide range of environments.  Some of these are routinely exercised in our CI environment; others require manual testing.

We follow [SPEC 0](https://scientific-python.org/specs/spec-0000/) (formerly NEP 29) for determining supported Python versions, and test on Windows, Linux, and macOS.  Not all sub-packages are guaranteed to work on all platforms.

Both Conda and vanilla Python installs are supported, but the developers primarily use Conda.