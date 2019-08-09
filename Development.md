### Setup ###

* This project is using the fork-and-pull-request model, even for SIL developers.

* See <https://help.github.com/articles/fork-a-repo> for information on forking https://github.com/sillsdev/libpalaso, cloning your fork to your workstation, and adding the upstream remote.

* Get build dependencies:

    Windows:

    * Download dependencies:

        using a bash tool (e.g. Git Bash): libpalaso/build$ ./buildupdate.win.sh

    Linux:

    * Install package(s): libicu-dev dotnet-sdk-2.2

    * Download dependencies:

           libpalaso/build$ ./buildupdate.mono.sh

### Develop ###

* Update:

        $ git fetch upstream

* Create a local topic branch (eg. off of upstream/master). Commit work.

* Build: 

    Windows:

    Open Palaso.sln or "Palaso VS2010.sln" in Visual Studio. Select the Debug Configuration and the x86 Platform and build.
  
    Linux:

    Open and build Palaso.sln or "Palaso VS2010.sln" in Monodevelop.  
    Or use the commandline:

        libpalaso$ (. environ && build/TestBuild.sh)

* Verify that there were no new unit test failures:

    Linux:

        libpalaso/output/DebugMono$ nunit-console *.Tests.dll

### Contribute ###

* Push to your github fork:

        $ git push origin TOPICBRANCHNAME

* Send a pull request (<https://help.github.com/articles/using-pull-requests>). On the **Comparing** page, make sure to click **Edit** to specify the correct destination base branch if it's not `master`.
