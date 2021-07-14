# Note to self - How to bump the version of a package

First, update the metadata for the package and create a pull request:

```
brew bump-formula-pr --no-fork <package name> --version=<version>
```

When the builds on the pull request are done and successful, add the "pr-pull" label on the pull request.
This will trigger a new job that uploads the bottled X86 builds to a new release on GitHub and merges the pull request.

When the pull request has been merged, then build the bottle for macOS ARM64:
```
brew update
brew install --build-bottle <package name>
brew bottle <package name>
```

Upload the built bottle file from the current directory to the GitHub release created previously - remember to adjust the file name to match the existing files.

Edit the formula in the repository and add the "sha256 cellar: ..." line outputted from `brew bottle` to the file and commit the change with a message such as "Add ARM64 macOS bottle for <package name>".