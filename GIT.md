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

7. git .ignore: the term "ignore" is used to specify intentionally untracked files that Git should ignore. It doesn't affect the Files that already tracked by Git. Sometimes you don't want to send the files to Git service like GitHub. We can specify files in Git to ignore.
we have to write *.fileextension in .gitignore file.
Implementation:
in first command it shows .txt file is untracked.

![image](https://user-images.githubusercontent.com/109821019/219659761-59f8db4d-36e8-4699-b843-937c4b4e18ed.png)


after adding `*.txt`in .gitignore file it doesn't shows .txt file as untracked.

![image](https://user-images.githubusercontent.com/109821019/219660200-a0d0ba86-f300-47c1-9f0e-24e3c75e2859.png)

