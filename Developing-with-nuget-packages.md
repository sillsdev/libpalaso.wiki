# Developing with nuget packages

Working in a project that uses libraries that come as nuget packages require a slightly different
approach when it comes to debugging and making changes in a library that the project depends on.

This document shows different ways how this can be done. 

...

## Trying local changes

1. Copy library to output directory. Disadvantage: gets overwritten when rebuilding client project
2. Replace library files in the nuget package by copying library to `packages/nuget.package.name.version/` (for old-style projects)
   or `$HOME/.nuget/packages/nuget.package.name/version/` (for sdk-style projects)
3. Locally commit the library changes and create a nuget package. Copy that to a local directory that you add as additional nuget source.
   Then update the nuget package version that the client project uses. If you commit the library changes to the `master` branch you'll get
   the same version number that the nuget package will have later on (if the GitHub PR gets rebased).