# GIT
## What is Version control?
 Version control is the practice of tracking and managing changes to software code. Version control systems are software tools that help software teams manage changes to source code over time. Version control software is an essential part of the every-day of the modern software team's professional practices.

## What is Git?
Git is a free and open-source version control system, originally created by Linus Torvalds in 2005. Unlike older centralized version control systems such as SVN and CVS, Git is distributed: every developer has the full history of their code repository locally. 

it is used for:
1. Tracking code
2. Tracking who made changes.
3. Coding collaboration.

**git has designed by keeping flexibility, security and performance in mind.**
* Security: git uses secure hashing algorithm SHA1 it enables full traceable history of work if sudden or malicious changes occurred.
* Performance: Strong performance then alternatives. Git focuses on file content itself and is not fooled by file name. It uses delta encoding.
* flexibility: Flexible for both small and large projects and it supports branching and tagging as first class citizens and merging and reverting are also part of change history.

## Why to use git for your Organization:-

1. Git branches are cheap and easy to merge as compare to Centralized version control system.

2. Distributed development: it is a distributed version control system. Instead of a working copy, each developer gets their own local repository, 
   complete with a full history of commits.

![image](https://user-images.githubusercontent.com/109821019/221484529-364be2c2-5a4d-482d-a829-82488704d12b.png)


3. Pull request : A Pull request is a way of asking another developer to merge one of your branches in their repository.
4. Faster release: Frequent changes enhance the speed of release cycle and promotes agile workflow.
5. Git repository: it is a virtual storage of your project. It allows saving version of your code which can be accessed when needed.

#  Configuration 

Git config: The git config command is a convenience function that is used to set Git configuration values on a global or local project level. Git config helps us to create a powerful, customized Git workflow. The git config command can accept arguments to specify which configuration level to operate on. The following configuration levels are available:

**--local**
By default, git config will write to a local level if no configuration option is passed. Local level configuration is applied to the context repository git config gets invoked in. Local configuration values are stored in a file that can be found in the repo's .git directory: .git/config
 
**--global**
Global level configuration is user-specific, meaning it is applied to an operating system user. Global configuration values are stored in a file that is located in a user's home directory. C:\Users\\.gitconfig on windows

**--system**
System-level configuration is applied across an entire machine. This covers all users on an operating system and all repos.The system level configuration file lives in a gitconfig file off the system root path.

Some basic commands used with git config:

`git config --global user.name "Kunal Bhade"`

`git config --global user.email "kunalbhade2@gmail.com"`

![image](https://user-images.githubusercontent.com/109821019/219621856-faf1fadf-3081-46cb-a8db-2517ba4b02c9.png)

Use global to set the username and e-mail for every repository on your computer. If you want to set the username/e-mail for just the current repo, you can remove global.

**Git Config Commands:**
There are several git config commands that allow you to view, set, and remove configuration settings. Here are some of the most commonly used commands:

git config --list: This command lists all the configuration settings for the current repository.

git config --global core.editor "nano": This command sets the default text editor for Git.

git config --unset-all: This command removes all configuration settings for a repository.

git config --edit: This command opens the Git configuration file in your default text editor, allowing you to edit it directly.

# Repository:
In Git, the repository is like a data structure used by VCS to store metadata for a set of files and directories. It contains the collection of the files as well as the history of changes made to those files. Repository in Git is considered as your project folder. A repository has all the project-related data. Distinct projects have distinct repositories.

Getting a Git Repository
There are two ways to obtain a repository. They are as follows:

Create a local repository and make it as Git repository.
Clone a remote repository (already exists on a server).
In either case, you can start working on a Git repository.

To initialize empty git repository:

**git init:** This command is used to initialize an empty repository in git.

![image](https://user-images.githubusercontent.com/109821019/220330859-9acf9364-9be8-413e-9867-fa56164abdd1.png)

## git commit
It is used to record the changes in the repository. When we add a file in Git, it will take place in the staging area. A commit command is used to fetch updates from the staging area to the repository. Git considers each commit change point or "save point". It is a point in the project you can go back to if you find a bug, or want to make a change. When we commit , we should always include a message.

```
git commit -m "Updated file1.txt" 
```

if message is not included it will open an editor to write message.
```
git commit
```

![image](https://user-images.githubusercontent.com/109821019/220343027-16244c2e-6783-4187-a5ed-4cc248743878.png)

```
git commit -a
```

Commit a snapshot of all changes in the working directory. This only includes modifications to tracked files (those that have been added with git add at some point in their history).

```
git commit -m "commit message"
```

A shortcut command that immediately creates a commit with a passed commit message. By default, git commit will open up the locally configured text editor, and prompt for a commit message to be entered. Passing the -m option will include inline message.

```
git commit -am "commit message"
```

A power user shortcut command that combines the -a and -m options. This combination immediately creates a commit of all the staged files with a commit message.

```
git commit --amend
```

Passing this option will modify the last commit message.


## **GIT file Stage:-**
1. **Untracked files:** Those files for which are not added on git  and git is not aware of those file but are available locally.

   ![image](https://user-images.githubusercontent.com/109821019/220329167-4cf57d4b-42a6-467c-89d9-f90faca8cca9.png)


2. **Unmodified:** Files that are part of our git repository but we have not done any changes on that are Unmodified files. 


3. **Modified:** after changes in unmodified file it will treated as Modified files.

   ![image](https://user-images.githubusercontent.com/109821019/220333010-5b6d2558-8e51-4cda-b8e8-039dbfe6f93d.png)

4. **Staged:** After adding files to git it is available in staged area.
   ![image](https://user-images.githubusercontent.com/109821019/220323337-9ad31d97-ac2e-4115-8aab-4613548c8706.png)

## .gitignore

The term "ignore" is used to specify intentionally untracked files that Git should ignore. It doesn't affect the Files that already tracked by Git. Sometimes you don't want to send the files to Git service like GitHub. We can specify files in Git to ignore.
we have to write *.file extension in .gitignore file.

Implementation:
in first command it shows .txt file is untracked.

![image](https://user-images.githubusercontent.com/109821019/219659761-59f8db4d-36e8-4699-b843-937c4b4e18ed.png)

after adding `*.txt`in .gitignore file it doesn't shows .txt file as untracked.

![image](https://user-images.githubusercontent.com/109821019/219660200-a0d0ba86-f300-47c1-9f0e-24e3c75e2859.png)

## Diffing

Diff command is used in git to track the difference between the changes made on file. Diff command takes two inputs and reflects difference between them.
Diff Command will produce the changes in all the files that are present. For the changes on some specific files only, type the name of the file after the command name.

 ![image](https://user-images.githubusercontent.com/109821019/221349389-22b31856-9ef0-4797-9f10-db7fa5f2c13f.png)

git diff head: This command is to check the changes in repository and working area.

 ![image](https://user-images.githubusercontent.com/109821019/221349816-365f0628-caee-44af-ac2b-400ff3c4427c.png)

## Branching

git branch: The git branch command allows you to create, list, rename and delete branches.

`git branch <branchname>` is to create a New Branch.

 ![image](https://user-images.githubusercontent.com/109821019/220346097-de884357-079f-4edf-a9c8-7623c574961b.png)

`git branch -d <branchname>` is to delete an existing Branch.

![image](https://user-images.githubusercontent.com/109821019/221491763-a108401a-dd84-47e4-8150-e589b6573582.png)

`git checkout <branchname>` is to switch to that branch.

![image](https://user-images.githubusercontent.com/109821019/220344567-8f1ca7f7-2daf-4f37-a623-44a650a7f145.png)

`git checkout -b <branchname>` is to create and directly switch to that branch.

![image](https://user-images.githubusercontent.com/109821019/221493417-9af19b5b-662a-4641-ab70-3f7266817fc8.png)

git checkout also matches file from last commit.

![image](https://user-images.githubusercontent.com/109821019/220345636-ed760efb-1aa5-48e3-9c97-29b9fc6a48e2.png)


## git log

Git log is a utility tool to review and read a history of everything that happens to a repository.

 ![image](https://user-images.githubusercontent.com/109821019/220341872-55cb1bea-8963-444e-bf85-24a5028d1647.png)

Git Log Oneline: The oneline option is used to display the output as one commit per line. It also shows the output in brief like the first seven characters of the commit SHA and the commit message.

It will be used as follows:
`git log --oneline`  

 ![image](https://user-images.githubusercontent.com/109821019/221488932-6d606b59-b819-4ae6-8e0b-d977f68afe4e.png)

## Reset
reset is the command we use when we want to move the repository back to a previous commit, discarding any changes made after that commit or
git reset is used when we want to unstage a file and bring our changes back to the working directory. git reset can also be used to remove commits from the local repository.

There are three different modes of git reset: soft, mixed, and hard.

**git reset --soft:** This mode moves the HEAD pointer to the specified commit, but leaves the changes from subsequent commits in the staging area. This allows you to make changes to the staging area before committing the changes again.

**git reset --mixed:** This mode is the default mode and moves the HEAD pointer to the specified commit and removes the changes from subsequent commits from the staging area. The changes will still be present in your working directory, and you can make changes to them before committing the changes again.

**git reset --hard:** This mode moves the HEAD pointer to the specified commit and removes all changes from subsequent commits. This means that any changes you have made to the files in your working directory will be permanently lost.

Command to Reset all the staging file
`git reset --mixed OR git reset`

HEAD~1 here means that we are going to remove the topmost commit or the latest commit that we have done.
We cannot remove a specific commit with the help of git reset

## git revert
git revert is used to remove the commits from the remote repository. Since now our changes are in the working directory, let’s add those changes to the staging area and commit them.

`git revert <commit id of the commit that needs to be removed>`

Unlike git reset, git revert does not delete any commit history it creates a new commit that undoes the changes made by the specified commit, so we can view the history of both the original commit and the revert commit.

Using git revert we can undo any commit , not like git reset where we could just remove “n” recent commits.

Example:

```
git reset HEAD~1 // undo the last commit
git revert HEAD // create a new commit that undoes the changes made in the last commit
```

## Cherry Pick
Cherry-picking in Git stands for applying some commit from one branch into another branch. In case you made a mistake and committed a change into the wrong branch, but do not want to merge the whole branch. You can revert the commit and apply it on another branch.

![image](https://user-images.githubusercontent.com/109821019/221854913-5abd9e92-fe8c-4663-81c8-977b0763296d.png)

Steps to use git cherry-pick:

Be Ensure that you are on the branch where you want to apply the changes.

```$ git checkout target_branch```

Next, identify the commit hash of the commit that you want to cherry-pick. You can get the commit hash by running the git log command.
```$ git log```

Once you have the commit hash, use git cherry-pick command to apply the changes to the target branch.
```$ git cherry-pick commit_hash```

If the changes conflict with other changes in the target branch, Git will prompt you to resolve the conflicts. You will need to manually resolve the conflicts before proceeding.

Finally, commit the changes with a new commit message.

```$ git commit```

Example:
```git cherry-pick <commit id>```

## Merge conflicts
Git can handle most merges on its own with automatic merging features. A conflict arises when two separate branches have made edits to the same line in a file, or when a file has been deleted in one branch but edited in the other. Conflicts will most likely happen when working in a team environment.

When two branches are trying to merge, and both are edited at the same time and in the same file, Git won't be able to identify which version is to take for changes. Such a situation is called merge conflict. If such a situation occurs, it stops just before the merge commit so that you can resolve the conflicts manually.

## Stashing
Stashing
Sometimes you want to switch the branches, but you are working on an incomplete part of your current project. You don't want to make a commit of half-done work. Git stashing allows you to do so. The git stash command enables you to switch branches without committing the current branch.

![image](https://user-images.githubusercontent.com/109821019/221857917-b589e125-63f9-4d26-9cab-36f85c3f8207.png)

`git stash`

Git Stash Save (Saving Stashes with the message):
In Git, the changes can be stashed with a message. To stash a change with a message, run the below command:

`git stash save "<Stashing Message>"`  

Git Stash List (Check the Stored Stashes)
Command to check the stored stashes:

`git stash list`

Git Stash Apply
You can re-apply the changes that you just stashed by using the git stash command. To apply the commit, use the git stash command, followed by the apply option. It is used as:

`git stash apply`

Git Stash Clear
The git stash clear command allows deleting all the available stashes at once. To delete all the available stashes:

`git stash clear`

## Git remote

The git remote command lets you create, view, and delete connections to other repositories. Remote connections are more like bookmarks rather than direct links into other repositories. Instead of providing real-time access to another repository,

![image](https://user-images.githubusercontent.com/109821019/221861565-2708914e-a430-4b0f-b1c9-c42fd3526ef4.png)

To check the configuration of the remote server, run the git remote command. The git remote command allows accessing the connection between remote and local. 

`git remote`

git Remote Add
When we fetch a repository implicitly, git adds a remote for the repository. Also, we can explicitly add a remote for a repository. We can add a remote as a shot nickname or short name. To add remote as a short name, follow the below command:

`git remote add <short name><remote URL> `

## Pull and Push

The pull command is used to access the changes (commits)from a remote repository to the local repository. It updates the local branches with the remote-tracking branches. Remote tracking branches are branches that have been set up to push and pull from the remote repository. 

Command for Pull:

`git pull  `

Push:
The git push command is used to upload local repository content to a remote repository. Pushing is how you transfer commits from your local repository to a remote repo. It's the counterpart to git fetch, but whereas fetching imports commits to local branches, pushing exports commits to remote branches. Remote branches are configured using the git remote command. Pushing has the potential to overwrite changes, caution should be taken when pushing

Commands:

```
git push <remote> <branch>

git push <remote> --force

git push <remote> --all
```

## Gitlab vs Github

<html>
<body>
<!--StartFragment-->

Parameters | GitLab | GitHub
-- | -- | --
Defination | Web based Devops lifecycle tool that provides a git repository manager. | Web based hosting service for version control using Git.
Developed by | GitLab was developed by Dmitriy Zaporozhets and Valery Sizov. | GitHub was developed by Chris Wanstrath, Tom Preston-Werner, P. J. Hyett, and Scott Chacon.
Launched in | GitLab was developed in 2011. | GitHub was developed in 2008.
Written in | Ruby, GO and Vue.jst | Ruby
Owned by | Gitlab.inc | Microsoft
Security | Gitlab is More Secure | Github is Less Secure
Open-sourced | GitLab is open-source for community edition. | GitHub is not open source.
Public Repository | It allows users to make public repository. | It allows users to have unlimited free repository.
Private Repository | GitLab also provides free private repository. | GitHub allows users to have free private repository but with a maximum of three collaborators.

<!--EndFragment-->
</body>
</html>

## Pull Request
Pull requests are a GitHub and Bitbucket-specific feature that offers an easy, web-based way to submit your work, alternately called “patches,” to the project. The name “pull request” comes from the idea that you’re requesting the project to “pull” changes from your fork. You initiate a pull request when you’re ready to begin merging new changes in the code to the project’s main repository. You’re informing the rest of the project team about your intentions. This request allows the team to discuss and review the suggested changes, perhaps even adding follow-up commits, before the changes are merged with the base branch.

## Forking
The Forking Workflow is fundamentally different than other popular Git workflows. Instead of using a single server-side repository to act as the “central” codebase, it gives every developer their own server-side repository. This means that each contributor has not one, but two Git repositories: a private local one and a public server-side one. The Forking Workflow is most often seen in public open source projects.

The main advantage of the Forking Workflow is that contributions can be integrated without the need for everybody to push to a single central repository. Developers push to their own server-side repositories, and only the project maintainer can push to the official repository. This allows the maintainer to accept commits from any developer without giving them write access to the official codebase.

## Common git Commands:
1. git version:-To check if git is installed.
`git --version`

 ![image](https://user-images.githubusercontent.com/109821019/219620007-f8df3c9a-6e01-4e08-9536-f3eb315dd05b.png)

2. git help: To get help in Git
`git command name -help` 

![image](https://user-images.githubusercontent.com/109821019/219622443-76119dee-fe70-40b8-b218-6df6251b2352.png)


`git help --all`: Shows all commands in Git.

![image](https://user-images.githubusercontent.com/109821019/219621984-8b9df1ce-e5fd-44d9-ab72-1972be1b5b5a.png)

3.cd changes the current working directory.
`cd desktop`

mkdir makes a new directory.
`mkdir directorynname`

![image](https://user-images.githubusercontent.com/109821019/219626328-f457e372-53c8-4a0e-9c1c-ce27ae8e810e.png)

4. git clear: git clear is used to clear the terminal in git.

5. **ls -a**: This is command is used to view all files including hidden files in directory.

![image](https://user-images.githubusercontent.com/109821019/219635986-c4edd087-b15c-42ab-a494-2e2e1f4f39e3.png)


6. git add -A : This is to add all files to stage area.

![image](https://user-images.githubusercontent.com/109821019/220329536-d6cea310-3290-4b0f-87a9-1a5c7dd2c3f6.png)

7. git status: The git status command displays the state of the working directory and the staging area.

![image](https://user-images.githubusercontent.com/109821019/220330739-22bed9a1-5797-439f-bfac-80f4817489b8.png)


