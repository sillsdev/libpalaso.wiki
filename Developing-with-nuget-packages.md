# Developing with nuget packages

Working in a project that uses libraries that come as nuget packages requires a slightly different
approach when it comes to debugging and making changes in a library that the project depends on.

This document shows different ways how this can be done. 

...

## Trying local changes

1. Copy library to output directory. Disadvantage: gets overwritten when rebuilding client project
2. Replace library files in the nuget package by copying library to `packages/nuget.package.name.version/` (for old-style projects)
   or `$HOME/.nuget/packages/nuget.package.name/version/` (for sdk-style projects). _(Note: when done debugging, the package can be deleted so that rebuilding will restore it to its original condition.)_
3. Locally commit the library changes and create a nuget package. Copy that to a local directory that you add as additional nuget source.
   Then update the nuget package version that the client project uses. If you commit the library changes to the `master` branch you'll get
   the same version number that the nuget package will have later on (if the GitHub PR gets rebased).

## Debugging nuget packages

If the nuget package provides a symbol package it's possible to debug into the nuget package.

You'll have to enable Source Link support in VS (https://docs.microsoft.com/en-us/visualstudio/debugger/general-debugging-options-dialog-box?f1url=%3FappId%3DDev16IDEF1%26l%3DEN-US%26k%3Dk(VS.ToolsOptionsPages.Debugger.General)%26rd%3Dtrue&view=vs-2019)

Possible useful links:
- https://devblogs.microsoft.com/nuget/improved-package-debugging-experience-with-the-nuget-org-symbol-server/#consume-snupkg-from-nuget-org-in-visual-studio
- https://capgemini.github.io/development/debugging-into-a-nuget-package/
- https://docs.microsoft.com/en-us/dotnet/standard/library-guidance/sourcelink