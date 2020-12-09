# Developing with locally-modified nuget packages

Working in a project that uses libraries that come as nuget packages requires a slightly different
approach when it comes to debugging and making changes in a library that the project depends on.

This document shows different ways how this can be done. 

...

## Methods to use local changes

1. Copy library to output directory. Disadvantage: gets overwritten when rebuilding client project
2. Replace library files in the nuget package by copying library to `packages/nuget.package.name.version/` (for old-style projects)
   or `$HOME/.nuget/packages/nuget.package.name/version/` (for sdk-style projects). _(Note: when done debugging, the package can be deleted so that rebuilding will restore it to its original condition.)_
3. Locally commit the library changes and create a nuget package. Copy that to a local directory that you add as additional nuget source.
   Then update the nuget package version that the client project uses. If you commit the library changes to the `master` branch you'll get
   the same version number that the nuget package will have later on (if the GitHub PR gets rebased).
4. Some nuget packages may allow specifying a custom path to the assemblies (eg SIL.ReleaseTasks).

### Examples

#### Using locally-built SIL.ReleaseTasks.dll with flexbridge by copying:

(Note that dotnet may be too rigorous with project dependencies for this to work, but it does work with just msbuild 16.6.0 in mono 6.12.0.90.)

Find where flexbridge already has SIL.ReleaseTasks.dll:

```bash
flexbridge$ find -name SIL.ReleaseTasks.dll
./packages/SIL.ReleaseTasks/tools/net461/SIL.ReleaseTasks.dll
./packages/SIL.ReleaseTasks/tools/netstandard2.0/SIL.ReleaseTasks.dll
```

Find where SIL.BuildTasks places SIL.ReleaseTasks.dll:

```bash
SIL.BuildTasks$ find -name SIL.ReleaseTasks.dll
...
./output/Release/net461/SIL.ReleaseTasks.dll
...
```

Copy the locally-built assembly over the assembly from nuget:
```bash
flexbridge$ cp ~/projects/SIL.BuildTasks/output/Release/net461/SIL.ReleaseTasks.dll packages/SIL.ReleaseTasks/tools/net461/SIL.ReleaseTasks.dll
```

#### Using locally-built SIL.ReleaseTasks.dll with flexbridge via variable:

SIL.ReleaseTasks looks for a SilReleaseTasksPath property to find its assembly, as seen in SIL.BuildTasks/SIL.ReleaseTasks/SIL.ReleaseTasks.props:

```xml
  <SilReleaseTasksPath Condition="$(SilReleaseTasksPath) == '' And '$(MSBuildRuntimeType)' != 'Core'"
    >$(MSBuildThisFileDirectory)..\tools\net461</SilReleaseTasksPath>
  ...
  <UsingTask TaskName="CreateChangelogEntry" AssemblyFile="$(SilReleaseTasksPath)/SIL.ReleaseTasks.dll" />
```

Flexbridge can import this .props file in FLExBridge.proj:

```xml
<Import Project="$(RootDir)/packages/SIL.ReleaseTasks/build/SIL.ReleaseTasks.props"
 Condition="Exists('$(RootDir)/packages/SIL.ReleaseTasks/build/SIL.ReleaseTasks.props')" />
```

Build SIL.ReleaseTasks (in SIL.BuildTasks):

```bash
SIL.BuildTasks$ msbuild build/SIL.BuildTasks.proj
```

Use the locally SIL.ReleaseTasks.dll assembly with Flexbridge:

```bash
flexbridge$ msbuild build/FLExBridge.proj /t:PreparePublishingArtifacts /p:UploadFolder=Stable \
            /p:SilReleaseTasksPath=${HOME}/projects/SIL.BuildTasks/output/Release/net461/
```

## Debugging nuget packages

If the nuget package provides a symbol package it's possible to debug into the nuget package.

You'll have to enable Source Link support in VS (https://docs.microsoft.com/en-us/visualstudio/debugger/general-debugging-options-dialog-box?f1url=%3FappId%3DDev16IDEF1%26l%3DEN-US%26k%3Dk(VS.ToolsOptionsPages.Debugger.General)%26rd%3Dtrue&view=vs-2019)

Possible useful links:
- https://devblogs.microsoft.com/nuget/improved-package-debugging-experience-with-the-nuget-org-symbol-server/#consume-snupkg-from-nuget-org-in-visual-studio
- https://capgemini.github.io/development/debugging-into-a-nuget-package/
- https://docs.microsoft.com/en-us/dotnet/standard/library-guidance/sourcelink