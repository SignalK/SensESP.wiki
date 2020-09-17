### Contributing Code to SensESP
If you like SensESP and want to make it even better, please do! It's written in C++ and uses some JSON. There are always some active Issues here on the GitHub page, or feel free to write the interface for a new Sensor, or create a new Transport. But if you're going to contribute, your Pull Requests MUST be "clean":

- Please don't include any reformatting of code in a PR that has anything else in it. If you feel compelled to do some reformatting, make sure it follows the same style as you see in [sensor.h](https://github.com/SignalK/SensESP/blob/master/src/sensors/sensor.h) and [sensor.cpp](https://github.com/SignalK/SensESP/blob/master/src/sensors/sensor.cpp), and do it in a SEPARATE PULL REQUEST. When you reformat a bunch of code and a make modifications to the same file, it makes it very difficult to review.

- You MUST make a new git `branch` for each PR. If you don't, your PR will be rejected. We have had too many issues with PR's including commits that shouldn't be there. If you don't already have a git process that works perfectly, and that includes making a new branch for each PR, then please follow the steps below exactly.

- Normally, you should not need to modify `platformio.ini` for your PR. If you're adding code that requires a new Library, you might THINK you need to add it, but you don't. You might need to add it to `library.json`, but even that is unlikely. If you have questions, the best place to discuss SensESP is on [Slack](signalk-dev.slack.com), in the #sensors channel.

### Creating a Pull Request for SensESP

Unless you're an experienced git pro, please read [this article](https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project/) about how to start contributing to a GitHub project before you do anything else. It's a short read, and contains an excellent description of many of the steps below. In fact, some of the steps below say "(See article)", meaning you should see this article for details on doing that step.

1. Get PlatformIO ready to start the work (see below).
1.a. Do the work in PlatformIO, editing the files in .pio/libdeps/d1_mini/SensESP. Once everything is working properly and you're ready to create the PR, go to the next step. 
DO NOT COPY THE CHANGED FILES INTO THE WORKING DIRECTORY YET! The next steps get the working directory ready for you to do that.
2. Open terminal and go to the SensESP working directory.
3. "git checkout master"
4. "git pull upstream master" will pull down all changes from the main SensESP repo on GitHub and merge them into the local working directory files.
   UPDATE: "git pull --ff-only upstream master"
5. "git push origin master" will push changes in the local working directory files to "origin", which is my SensESP fork on GitHub.
    user: ba58smith, pw: life with fran with numbers
6. "git checkout <branchName>" OR if you are creating a new 
    branch: "git checkout -b <newBranchName>".
    UPDATED: "git checkout -b <newBranchName> upstream/master"
7. Copy each changed file from .pio/libdeps/d1_mini/SensESP to my SensESP working directory (/Documents/GitHubProjects/SensESP).
8. "git status" will show what files have changed in the working directory for branchName (but they're just there - not committed yet).
9. "git add -A" will "stage" all of the changed files in the entire working directory tree.
10. "git status" shows all the files in the staging area (ready to be committed) for branchName.
11. "git reset <filename>" will undo the "git add" for a particular file. i.e., it will remove it from the staging area.
12. "git commit -m "type your commit message here"" creates the commit for all staged files in branchName, and adds your commit message to it.
    At this point, the commit has been created, but only locally. It's not on GitHub yet, and neither are the file changes. 
    IF YOU FORGOT A FILE: you can amend a commit before you push it to "origin" with the "--amend" modifier - see below.
13. "git push -u origin <branchName>" pushes the commit (and the file changes) to "origin", which is MY SensESP page on GitHub.
(After doing this once, you can then shorten it to "git push origin", as long as you have <branchName> checked out, because the "-u" modifier makes a connections between local->branchName and origin-branchName.)
14. Go to ba58smith/SensESP on GitHub and refresh the page. There will be a section near the top prompting you to create a new Pull Request. Start the process, review all the changes in all the files to make sure they're what you want (and ONLY what you want), then create the PR.


