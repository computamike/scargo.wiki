Part of the SCARGO project was to establish a film construction system.  We took the ideas of continuous integration and applied them to films.  

##Why does the build take so long?
As part of the build process, the server builds an MPEG file which can take considerable time to process.  This is due the fact that a virtalised server doesn't have a GPU present, and therefore we decided to try and reduce the re-work required, and to do this required some analysis of how the build process is triggered, and what happens when the build process is started.

##How does the build process begin?
Build typically starts when a user checks in a change by pushing up to the master branch.  GitHub is configured to call a [webhook](https://developer.github.com/webhooks/) upon pushing code to the repository.  This hook is used to inform the [[Jenkins]] server that the repository has updated.  This notification is used to then build the relevant projects based on the GiHhub repositories configured within the project.  There is an article on [[setting up your own Jenkins server]]

##How the GitHub code is updated
The GitHub plugin is used to automatically pull down the latest code from the GitHub repository.  This has the unfortunate effect of reverting any changes made to the kdenlive project file in any previous builds, as this is a tracked file.  Untracked files (such as the previously rendered scenes) are still preserved between jobs.

##Building all the scenes.  
Initially we build any and all SIF files that were found within the project. This had the unfortunate disadvantage that the build spent a large amount of time rebuilding movies that already existed and hadn't changed since the last build.  To resolve this the script was modified to only build SIF files where a movie file doesn't already exist.  This would work well when a new SIF file is added to the project - however there would be a problem in the event of a scene modification - where a SIF and Move file already existed.

##Determining what changed
To allow the script to take into consideration SIF files that may have changed, we need to determine which files were changed according to the GIT logs.  Therefore a script runs before checking out the code.  This script takes the GIT revision string and writes it to a file - the GitRevision file.  the main build script is now modified to take the GIT revision string now, and ask GIT to pull a list of changes between the pre-SCM revision number and post-SCM revision number.  For Automatic builds this should be a single change, but equally it is possible that this could be a scheduled process (build movie at 8am every day).  In this instance there may be multiple commits that have occurred.  This list of changes shows the individual source files that were affected by this.  These file names are written to a file, known as the workfile, and passed into the buildscript under the --workfile parmater.

##Processing the Workfile
If a workfile is passed into the application, Fixer.py iterates through each entry and tries to locate any movies that exist along side the entry, and deletes them.  This means that if a SIF file is modified, that it shown in the GIT Logs, and therefore any video file for it is removed.  The remainder of the script therefore only builds SIF files that are missing a video file - and the modified SIF file is then rendered.

![](https://raw.githubusercontent.com/wiki/computamike/scargo/wiki-resources/continuous-integration-flowchart.png)