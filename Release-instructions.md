When you are ready to release JustSaying:

1) Check that the build number is correct at the top of [appveyor.yml](https://github.com/justeat/JustSaying/blob/master/appveyor.yml)  
2) And the same in [the appveyor settings](https://ci.appveyor.com/project/justeattech/justsaying/settings)  
3) Make sure that there is green build on master [in appveyor]( https://ci.appveyor.com/project/justeattech/justsaying)  
4) On your local machine, use git to make sure that you are on master and up to date with [master](https://github.com/justeat/JustSaying) e.g. `git checkout master; git pull upstream master`  
4) Open a powershell window  
5) Run `release.ps1 -version <the version you used in the appveyor.yml>`  When this completes, a build should run on appveyor, which will push to https://www.nuget.org/packages/JustSaying/
