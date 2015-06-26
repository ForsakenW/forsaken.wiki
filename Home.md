# Forsaken for Windows

## Developer Setup

### Requirements

* Visual Studio 2013
* Windows SDK

The community edition of Visual Studio 2013 can be used.

### Building

1. Clone the forsaken repo
2. Be sure that the skeleton submodule was cloned under forsaken [1]
3. Clone the external repo next to the forsaken repo (optional)

There are ProjectX.vcxproj and ProjectX.sln files under forsaken\ProjectX. Open the solution (.sln) file and build. This should create an .exe file within the skeleton folder, which can be run.

Note: the ProjectX.vcxproj.user file is checked in to the repo, which isn't a best practice. The reason is that there are specific debug settings required to run the project. For now, it was easier to specify them there than to have everyone set up their own.

[1] http://stackoverflow.com/a/4438292/51558
