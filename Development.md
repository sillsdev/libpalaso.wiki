### Dependencies ###

Windows:

  * Download dependencies:

    (Using a bash tool (e.g. Git Bash))

        libpalaso/build$ ./buildupdate.win.sh

Ubuntu Linux:

  * Install package(s): `libicu-dev dotnet-sdk-2.2`

  * Install `mono-complete` version 6. This is in Ubuntu 20.04 (focal). For earlier Ubuntu releases, first setup access to the download.mono-project.com package repository by following instructions at https://www.mono-project.com/download/stable/ .

  * Download dependency assemblies:

         build/download-dependencies

### Develop ###

* Create a local topic branch:

      git fetch
      git checkout -b my-work origin/master

* Build: 

    Windows:

    Open Palaso.sln or "Palaso VS2010.sln" in Visual Studio. Select the Debug Configuration and the x86 Platform and build.
  
    Linux:

    Open and build Palaso.sln or "Palaso VS2010.sln" in Monodevelop.  
    Or use the commandline. `environ` is not needed if you installed mono-complete version 6.

        build/build

* Verify that there were no new unit test failures:

    Linux:

        AssertUiEnabled=false build/build Test

    or

        libpalaso/output/DebugMono$ nunit-console *.Tests.dll

### Contribute ###

* Commit. Push:

        $ git push origin TOPICBRANCHNAME

* Send a pull request (<https://help.github.com/articles/using-pull-requests>). On the **Comparing** page, make sure to click **Edit** to specify the correct destination base branch if it's not `master`.
