### Contributing Code to SensESP
If you like SensESP and want to make it even better, please do! It's written in C++ and uses some JSON. There are always some active Issues that you could tackle here on the GitHub page, or feel free to write the interface for a new Sensor, or create a new Transport - there are lots of great examples of these two things. But if you're going to contribute, your Pull Requests MUST be "clean":

- Don't include any reformatting of code in a PR that has anything else in it. If you feel compelled to do some reformatting, make sure it follows the same style as you see in [sensor.h](https://github.com/SignalK/SensESP/blob/master/src/sensors/sensor.h) and [sensor.cpp](https://github.com/SignalK/SensESP/blob/master/src/sensors/sensor.cpp), and do it in a SEPARATE PULL REQUEST. When you reformat a bunch of code and a make code modifications to the same file, it makes it very difficult to review, so you will be asked to split out the reformatting into a separate PR.

- You MUST make a new Git `branch` for each PR. If you don't, your PR will be rejected. We have had too many issues with PR's including commits that shouldn't be there, because of modifications directly to the `master` branch. If you don't already have a Git process that works perfectly, and that includes making a new branch for each PR, then please follow the steps below exactly.

- Normally, you should not need to modify `platformio.ini` for your PR. If you're adding code that requires a new Library, you might THINK you need to add it to `platformio.ini`, but you don't. You might need to add it to `library.json`, but even that is unlikely. If you have questions, the best place to discuss SensESP is on [Slack](https://signalk-dev.slack.com), in the #sensors channel.

### GitHub / Git / SensESP Overview (skip if you already know how Git / GitHub work)
- Your Git SensESP "working directory" (the directory where Git will store all of its info, manage commits, etc.) is the directory where you clone your fork of SensESP into. For example: ~./Documents/GitHubProjects/SensESP

- You will have two Git remotes:
  `origin` is your GitHub page for your fork of SensESP: https://github.com/YOUR_GITHUB_NAME/SensESP.git
  `upstream` is the main SensESP page: https://github.com/SignalK/SensESP.git

- You do all of your updating of files (code changes you make) to your "development directory" on your local computer, then copy them to your Git "working directory". From there, the changes become "commits", and are sent up to "origin". Because "origin" is a fork of the main SensESP repo (called "upstream"), you then use GitHub to make a Pull Request from "origin" to "upstream" (from your GitHub repo of the SensESP fork, to the main SensESP repo).

- By always submitting your code changes in a new Git `branch`, your commits can't be mixed up with other commits (which causes big problems, which is why we require all PR's to be in a separate branch).

### Creating a Pull Request for SensESP

Unless you're an experienced git pro, please read [this article](https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project/) about how to start contributing to a GitHub project before you do anything else. It's a short read, and contains an excellent description of many of the steps below. 

After you've read the article, then complete steps 1 and 2 in the article, to create your fork of SensESP, and your local clone of that fork on your computer.

Then:

1. Get PlatformIO ready to start development work (see below).

2. Do the work in PlatformIO, editing the files in .pio/libdeps/d1_mini/SensESP. (Your path will be different if you aren't using a Wemos D1 Mini, and if your PlatformIO Project name isn't "SensESP".) Once all of your code changes are working properly and you're ready to create the PR, go to the next step.

DO NOT COPY THE CHANGED FILES INTO THE WORKING DIRECTORY YET! The next steps get the working directory ready for you to do that.

3. Open terminal and go to the Git SensESP working directory (for example, ~./Documents/GitHubProjects/SensESP).

4. `git checkout master`

5. `git pull --ff-only upstream master` will pull down all changes from the main SensESP repo on GitHub and merge them into the local Git working directory files.

6. `git push origin master` will push changes in the local working directory files to "origin", which is your SensESP fork on GitHub.
    
7. `git checkout -b <newBranchName> upstream/master` creates a new Git branch for all the changes in this PR, and checks it out.

8. Copy each changed file from your "development directory" (for example, .pio/libdeps/d1_mini/SensESP) to your Git SensESP working directory (for example, ~./Documents/GitHubProjects/SensESP).

9. `git status` will show what files have changed in the working directory for newBranchName (but they're just there - not committed yet).

10. `git add -A` will "stage" all of the changed files in the entire working directory tree, including any new files you've created.

11. `git status` again shows all the files in the staging area (ready to be committed) for newBranchName.

12. `git commit -m "type your commit message here"` creates the commit for all staged files in NewBranchName, and adds your commit message to it.

    At this point, the commit has been created, but only locally. It's not on GitHub yet.

    IF YOU FORGOT A FILE: you can amend a commit before you push it to "origin" with the "--amend" modifier - see below.

13. `git push origin <newBranchName>` pushes the commit to "origin", which is your SensESP fork page on GitHub.

14. Go to YOUR_GITHUB_NAME/SensESP on GitHub and refresh the page. There will be a section near the top prompting you to create a new Pull Request. Start the process, review all the changes in all the files to make sure they're what you want (and ONLY what you want), then create the PR.

### Update an Existing Pull Request Before it is Merged
To Update a PR with changes before merging the PR:
Do these steps in the above section:
2.
3. 
`git checkout branchName` - for the branch you created for this PR
`git status` to see the current status of branchName - should say `nothing to commit, working directory clean`
8.
9.
10.
12.
13.
Got to Signalk/SensESP (the main repo) on GitHub and bring up the PR. At the bottom of all the activity, you should see your most recent commit message. If you don't, something didn't work right.

### After Your PR Has Been Merged to the Main SensESP Repo
After the PR has been approved and merged, delete the branch, with the [Delete branch] button near the bottom of the PR (it appears after the PR has been merged). That will delete it from upstream and origin. Then do "git branch -d branchName" to delete it locally. 

THEN, do all the numbered steps in "Get PlatformIO Ready to Start Development", below.

### Get PlatformIO Ready to Start Development

After you've read the article [referenced above](https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project/), complete steps 1 and 2 in the article, to create your fork of SensESP, and your local clone of that fork on your computer.

After you've done that, and you have SensESP compiling in PlatformIO on your computer, do the following:

In the platformio.ini file of the SensESP Project, add this in the `lib_deps` section:
   `file:///home/butch/Documents/GitHubProjects/SensESP` (obviously this will be different on your computer - be sure to start with THREE forward slashes, not two)

Comment out the existing line in that section that points to the SensESP GitHub repo:
`;    https://github.com/SignalK/SensESP.git`

That tells PlatformIO to pull all the files for the SensESP library from your Git "working directory" on your computer, rather than from the latest master on SignalK/SensESP. It pulls files from there whenever there is no `.pio` directory in the Project. Then PlatformIO uses (compiles from) the ones that it has placed under the newly-created `.pio` directory.

So, to start a new round of work on SensESP code changes:
1. Open terminal and go to the working directory (for example, ~./Documents/GitHubProjects/SensESP). 

2. `git checkout master`

3. `git pull --ff-only upstream master` will pull down all changes from the main SensESP repo on GitHub and merge them into the local Git working directory files.

4. `git push origin master` will push changes in the local working directory files to "origin", which is your SensESP fork on GitHub.

At this point, the local master branch and the master branch on your fork of the SensESP repo should be in sync with /SignalK/SensESP.

5. Delete the "development directory" (for example, ~./Documents/PlatformIO/Projects/SensESP/.pio), so that the next Build will use all the new files from the repo.

6. Build and run the project to make sure it works.

Now you can start making code modifications.

### Miscellaneous Helpful Git Info
Excellent article on how to updo things in git: (https://github.blog/2015-06-08-how-to-undo-almost-anything-with-git/)

[Git Cheat Sheet](https://rubygarage.org/blog/most-basic-git-commands-with-examples)

-`git remote -v` shows the remotes that are set up - should be only "origin" (your online repo fork) and "upstream" (the main online repo).

-`git status` shows what files will be included in the next commit, for whatever branch you currently have checked out

-`git branch` shows all branches, and uses an asterisk to show you which one is currently checked out

-`git checkout <branchName>` (makes branchName the current working branch

-If you forgot to include a particular file in the commit, and you haven't yet pushed the commit:
`git add file-i-forgot-to-add.html`

-`git commit --amend -m "Add the remaining file"`

-`git log --oneline` shows you the history of commits, including the ID of each commit. Needed if you need to revert a commit. Type the letter `q to exit the log.

-`git revert <commitID> -m "Revert <msg of the commit you're reverting>"`   will revert the commit with that commitID, and give it that revert msg.