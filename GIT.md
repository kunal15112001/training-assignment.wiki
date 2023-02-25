What is Version control?
 Version control is the practice of tracking and managing changes to software code. Version control systems are software tools that help software teams manage changes to source code over time. Version control software is an essential part of the every-day of the modern software team's professional practices.

**What is Git?**
Git is a free and open-source version control system, originally created by Linus Torvalds in 2005. Unlike older centralized version control systems such as SVN and CVS, Git is distributed: every developer has the full history of their code repository locally. 

it is used for:
1. Tracking code
2. Tracking who made changes.
3. Coding collaboration.

**git has designed by keeping flexibility, security and performance in mind.**
* Security: git uses secure hashing algorithm SHA1 it enables full traceable history of work if sudden or malicious changes occurred.
* Performance: Strong performance then alternatives. Git focuses on file content itself and is not fooled by file name. It uses delta encoding.
* flexibility: Flexible for both small and large projects and it supports branching and tagging as first class citizens and merging and reverting are also part of change history.

Why to use git for your Organization:-

1. Git branches are cheap and easy to merge as compare to Centralized version control system.

2.Distributed development: it is a distributed version control system. Instead of a working copy, each developer gets their own local repository, complete with a full history of commits.

3. Pull request : A Pull request is a way of asking another developer to merge one of your branches in their repository.
4. Faster release: Frequent changes enhance the speed of release cycle and promotes agile workflow.
5. Git repository: it is a virtual storage of your project. It allows saving version of your code which can be accessed when needed.

**GIT file Stage:-**
1. Untracked files: Those files for which are not added on git  and git is not aware of those file but are available locally.

![image](https://user-images.githubusercontent.com/109821019/220329167-4cf57d4b-42a6-467c-89d9-f90faca8cca9.png)


2. Unmodified: Files that are part of our git repository but we have not done any changes on that are Unmodified files. 


3. Modified: after changes in unmodified file it will treated as Modified files.

![image](https://user-images.githubusercontent.com/109821019/220333010-5b6d2558-8e51-4cda-b8e8-039dbfe6f93d.png)

4. Staged: After adding files to git it is available in staged area.
![image](https://user-images.githubusercontent.com/109821019/220323337-9ad31d97-ac2e-4115-8aab-4613548c8706.png)

**GIT commands:-**

1. git version:-To check if git is installed.
`git --version`

![image](https://user-images.githubusercontent.com/109821019/219620007-f8df3c9a-6e01-4e08-9536-f3eb315dd05b.png)

2. Configuration - Git config: The git config command is a convenience function that is used to set Git configuration values on a global or local project level. Git config helps us to create a powerful, customized Git workflow. The git config command can accept arguments to specify which configuration level to operate on. The following configuration levels are available:

Local
Global
System
Some basic commands used with git config:
`git config --global user.name "Kunal Bhade"`
`git config --global user.email "kunalbhade2@gmail.com"`

![image](https://user-images.githubusercontent.com/109821019/219621856-faf1fadf-3081-46cb-a8db-2517ba4b02c9.png)

Use global to set the username and e-mail for every repository on your computer. If you want to set the username/e-mail for just the current repo, you can remove global.

3. git help: To get help in Git
`git command name -help` 

![image](https://user-images.githubusercontent.com/109821019/219622443-76119dee-fe70-40b8-b218-6df6251b2352.png)


`git help --all`: Shows all commands in Git.

![image](https://user-images.githubusercontent.com/109821019/219621984-8b9df1ce-e5fd-44d9-ab72-1972be1b5b5a.png)

4.cd changes the current working directory.
`cd desktop`

mkdir makes a new directory.
`mkdir directorynname`

![image](https://user-images.githubusercontent.com/109821019/219626328-f457e372-53c8-4a0e-9c1c-ce27ae8e810e.png)

5. git clear: git clear is used to clear the terminal in git.

6. **ls -a**: This is command is used to view all files including hidden files in directory.

![image](https://user-images.githubusercontent.com/109821019/219635986-c4edd087-b15c-42ab-a494-2e2e1f4f39e3.png)

7. git init: This command is used to initialize an empty repository in git.

![image](https://user-images.githubusercontent.com/109821019/220330859-9acf9364-9be8-413e-9867-fa56164abdd1.png)


8. git add -A : This is to add all files to stage area.

![image](https://user-images.githubusercontent.com/109821019/220329536-d6cea310-3290-4b0f-87a9-1a5c7dd2c3f6.png)

9. git status: The git status command displays the state of the working directory and the staging area.

![image](https://user-images.githubusercontent.com/109821019/220330739-22bed9a1-5797-439f-bfac-80f4817489b8.png)

11. git commit: Git considers each commit change point or "save point". It is a point in the project you can go back to if you find a bug, or want to make a change. When we commit , we should always include a message.
`git commit`

![image](https://user-images.githubusercontent.com/109821019/220343027-16244c2e-6783-4187-a5ed-4cc248743878.png)

12. git log: Git log is a utility tool to review and read a history of everything that happens to a repository.

![image](https://user-images.githubusercontent.com/109821019/220341872-55cb1bea-8963-444e-bf85-24a5028d1647.png)

13. git branch: The git branch command allows you to create, list, rename and delete branches.

![image](https://user-images.githubusercontent.com/109821019/220346097-de884357-079f-4edf-a9c8-7623c574961b.png)

14. git checkout: The git checkout command is used to switch between branches in a repository.
using `git checkout branchname`

![image](https://user-images.githubusercontent.com/109821019/220344567-8f1ca7f7-2daf-4f37-a623-44a650a7f145.png)

14.1. git checkout also matches file from last commit.

![image](https://user-images.githubusercontent.com/109821019/220345636-ed760efb-1aa5-48e3-9c97-29b9fc6a48e2.png)

15. git .ignore: the term "ignore" is used to specify intentionally untracked files that Git should ignore. It doesn't affect the Files that already tracked by Git. Sometimes you don't want to send the files to Git service like GitHub. We can specify files in Git to ignore.
we have to write *.file extension in .gitignore file.

Implementation:
in first command it shows .txt file is untracked.

![image](https://user-images.githubusercontent.com/109821019/219659761-59f8db4d-36e8-4699-b843-937c4b4e18ed.png)

after adding `*.txt`in .gitignore file it doesn't shows .txt file as untracked.

![image](https://user-images.githubusercontent.com/109821019/219660200-a0d0ba86-f300-47c1-9f0e-24e3c75e2859.png)

16. git Diff: Diff command is used in git to track the difference between the changes made on file. Diff command takes two inputs and reflects difference between them.

![image](https://user-images.githubusercontent.com/109821019/221349389-22b31856-9ef0-4797-9f10-db7fa5f2c13f.png)

16.1 git diff head: This command is to check the changes in repository and working area.

![image](https://user-images.githubusercontent.com/109821019/221349816-365f0628-caee-44af-ac2b-400ff3c4427c.png)

17. git delete branch: Command is to delete the branch you want.
`git branch -d branch name`

![image](https://user-images.githubusercontent.com/109821019/221351949-5cb3a17f-8c30-422c-8940-ecd64938120b.png)

18.git merge: git merge command lets you take the independent lines of development created by git branch and integrate them into a single branch. 

![image](https://user-images.githubusercontent.com/109821019/221351914-8210febd-cc72-4ef5-9bea-23b35a1f1382.png)


![image](https://user-images.githubusercontent.com/109821019/221352509-24598eae-c96f-4746-b364-655e743446df.png)

17. Merge Conflicts: When two branches are trying to merge, and both are edited at the same time and in the same file, Git won't be able to identify which version is to take for changes. Such a situation is called merge conflict. If such a situation occurs, it stops just before the merge commit so that you can resolve the conflicts manually.



