### Dependencies ###

Windows:

  * Download dependencies:

    (Using a bash tool (e.g. Git Bash))

        libpalaso/build$ ./buildupdate.win.sh

Ubuntu Linux:

  * Add access to packages.microsoft.com repo for dotnet sdk:

        cd $(mktemp -d) &&
        curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg &&
        sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/ &&
        (source /etc/os-release && wget -q https://packages.microsoft.com/config/${ID}/${VERSION_ID}/prod.list -O prod.list) &&
        sudo mv prod.list /etc/apt/sources.list.d/microsoft-prod.list &&
        sudo chown root:root /etc/apt/trusted.gpg.d/microsoft.gpg /etc/apt/sources.list.d/microsoft-prod.list &&
        sudo chmod 644 /etc/apt/trusted.gpg.d/microsoft.gpg /etc/apt/sources.list.d/microsoft-prod.list

  * In Ubuntu 18.04 and earlier, add access to download.mono-project.com for mono 6 by following instructions at https://www.mono-project.com/download/stable/ .

  * Install package dependencies: 

        sudo apt update
        sudo apt install libicu-dev dotnet-sdk-2.1 mono-complete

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

* Send a pull request (<https://help.github.com/articles/using-pull-requests>). Specify destination branch if not `master`.
