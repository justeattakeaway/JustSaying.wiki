When you are ready to release JustSaying:

1. (Major only) Check that the build number is correct at the top of [appveyor.yml](https://github.com/justeat/JustSaying/blob/master/appveyor.yml)  
1. And the same in [the appveyor settings](https://ci.appveyor.com/project/justeattech/justsaying/settings) - the `Next build number` will be the last part of the nuget package version.
1. Make sure that there is green build on master [in appveyor]( https://ci.appveyor.com/project/justeattech/justsaying)  
1. On your local machine, use git to make sure that you are on master and up to date with [master](https://github.com/justeat/JustSaying) e.g. `git checkout master; git pull upstream master`  
1. Open a powershell window  
1. Run `release.ps1 -version <the version you used in the appveyor.yml>`, you should use the major version number and the minor build number in step 2 (which will match the package version that is about to be built and released to nuget.org) When this completes, a build should run on appveyor, which will push to https://www.nuget.org/packages/JustSaying/
1. Be sure to head over to https://github.com/justeat/JustSaying/tags to add the artifacts from appveyor and a release not linking to the issues fixed.