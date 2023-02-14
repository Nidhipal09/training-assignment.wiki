# Basics of git and github
Git is a modern and widely used **distributed version control system** in the world. It is developed to manage projects with high speed and efficiency. The version control system allows us to monitor and work together with our team members at the same workspace. 
GitHub is a Git repository hosting service. GitHub also facilitates many of its features, such as access control and collaboration. It provides a Web-based graphical interface.

# Configuration - Git config
It includes operating system settings, hardware configuration, software configuration, test terminals, and other support to perform the operations.

## The Git config command
Git supports a command called git config that lets you get and set configuration variables that control all facets of how Git looks and operates. It is used to set Git configuration values on a global or local project level.

Setting user.name and user.email are the necessary configuration options as your name and email will show up in your commit messages.
** * Setting username- **
```java
git config --global user.name "Name"
```

** * Setting email id- **
```java 
git config --global user.email  "email"
```

** * This command will list all your settings.**
```java 
git config -list
```

The git config command can accept arguments to specify the configuration level. The following configuration levels are available in the Git config.
1. local- It is the default level in Git. Git config will write to a local level if no configuration option is given. 
2. global- The global level configuration is a user-specific configuration. User-specific means, it is applied to an individual operating system user. 
3. system- The system-level configuration is applied across an entire system. The entire system means all users on an operating system and all repositories. 

# Repository
In Git, the repository is like a data structure used by VCS to store metadata for a set of files and directories. It contains the collection of the files as well as the history of changes made to those files. The repository in Git is considered your project folder. A repository has all the project-related data. Distinct projects have distinct repositories.

There are two ways to obtain a repository. They are as follows:
 **1. Create a local repository and make it a Git repository.**
 **2. Clone a remote repository (already exists on a server).**

# Commit
It is used to record the changes in the repository. It is the next command after the git add. Every commit contains the index data and the commit message. When we add a file in Git, it will take place in the staging area. A commit command is used to fetch updates from the staging area to the repository.

Commits are the snapshots of the project. Every commit is recorded in the master branch of the repository. We can recall the commits or revert it to the older version. Two different commits will never overwrite because each commit has its commit-id. This commit-id is a cryptographic number created by SHA (Secure Hash Algorithm) algorithm.

```java
git commit
``` 
It will prompt a default editor and ask for a commit message. 

```java
git commit -a
```
The commit command also provides a -a option to specify some commits. It is used to commit the snapshots of all changes. This option only consider already added files in Git. It will not commit the newly created files. 

```java       
git commit -m "commit message"
```
The -m option of the commit command lets you write the commit message on the command line. 

# Stages of a file - Untracked, Staged, Tracked & Modified/Dirty
1. **Tracked**: Tracked files are such files that are previously staged or committed.
2. **Untracked**: Untracked files are such files that are not previously staged or committed.
3. **Ignored**: Ignored files are such files that are explicitly ignored by git. We have to tell git to ignore such files.
4. **Staged**: The file has been added to its version control but changes have not been committed. Git status is used to understand what stage the files in a repository are at.

# .gitignore
The term "ignore" is used to specify intentionally untracked files that Git should ignore. It doesn't affect the Files that are already tracked by Git.
_How to Ignore Files Manually-_ Create a file named .gitignore if you do not have it already in your directory. 
Now, add the files and directories to the .gitignore file that you want to ignore. To add the files and directory to the .git ignore the file, open the file and type the file name, directory name, and pattern to ignore files and directories.
Now, to share it on Git, we have to commit it.

# Diffing
Git diff is a command-line utility. It's a multiuse Git command. When it is executed, it runs a diff function on Git data sources. These data sources can be files, branches, commits, and more. It is used to show changes between commits, commit, working tree, etc.

* **Scenario 1**: Track the changes that have not been staged.
* **Scenario 2**: Track the changes that have been staged but not committed.
* **Scenario 3**: Track the changes after committing a file.
* **Scenario 4**: Track the changes between two commits.

```java
git diff <commit1> <commit2>
``` 
The git diff command lets track the changes between two commits. 

```java
git diff --staged  
```
To check the staged changes, run the git diff command along with the --staged option.

# Branching
A branch is a version of the repository that diverges from the main working project. It is a feature available in most modern version control systems. A Git project can have more than one branch. These branches are a pointer to a snapshot of your changes. When you want to add a new feature or fix a bug, you spawn a new branch to summarize your changes. So, it is complex to merge the unstable code with the main code base and it also facilitates you to clean up your future history before merging with the main branch.

**The master branch is a default branch in Git.** It is instantiated when the first commit is made to the project. When you make the first commit, you're given a master branch to the starting commit point. 

The git branch command allows you to create, list, rename and delete branches.

### Create Branch- 
```java 
git branch  <branch name>
```
### List Branch- 
```java
git branch --list  
```

### Delete Branch-
```java    
git branch -d <branch name>   
```

### Delete a Remote Branch-
```java
git push origin -delete <branch name>    
``` 

### Switch Branch- 
```java
git checkout<branch name>  
```
### Rename Branch- 
```java 
git branch -m <old branch name><new branch name>
```
### Merge Branch- 
```java
git merge <branch name>
```

# Log command
Git log is a utility tool to review and read the history of everything that happens to a repository. Multiple options can be used with a git log to make history more specific.

Generally, the git log is a record of commits. A git log contains the following data:

A commit hash is a 40-character checksum data generated by SHA (Secure Hash Algorithm) algorithm. It is a unique number.    
**Commit Author metadata**: The information of authors such as author name and email.     
**Commit Date metadata**: It's a date timestamp for the time of the commit.     
**Commit title/message**: It is the overview of the commit given in the commit message.      

_How to Exit the git log Command? Press the q (Q for quit). _

```java
git log --oneline
``` 
So, usually, we can say that the --oneline flag causes the git log to display:
One commit per line
The first seven characters of the SHA
The commit message

```java
git log --patch
``` 
We can say that the --patch flag is used to display:
Modified files
The location of the lines that you added or removed
Specific changes have been made.

**Filtering the Commit History**- We can filter the output according to our needs. It's a unique feature of Git. We can apply many filters like amount, date, author, and more on output. 
1. By Amount: We can limit the number of output commits by using the git log command. It is the most specific command. This command will remove the complexity if you are interested in fewer commits. 
2. By Date and Time: We can filter the output by date and time. We have to pass --after or -before the argument to specify the date.
3. By Author: We can filter the commits by a particular user.
4. By Commit message: To filter the commits by the commit message. We can use the grep option, and it will work as the author option.

# Reset
The term reset stands for undoing changes. The git reset command is used to reset the changes. The git reset command has three core forms of invocation. These forms are as follows.
## Soft- 
The soft option does not touch the index file or working tree at all, but it resets the Head as all options do. When the soft mode runs, the refs pointers are updated, and the resets stop there. It will act as a git amend command.
```java
git reset --soft commit-id
```
## Mixed- 
A mixed option is a default option of the git reset command. If we would not pass any argument, then the git reset command is considered as --mixed as the default option. A mixed option updates the ref pointers. The staging area also reset to the state of a specified commit. The undone changes are transferred to the working directory. 
```java
git reset --mixed  
```
## Hard- 
It will first move the Head and update the index with the contents of the commits. It is the most direct, unsafe, and frequently used option. The --hard option changes the Commit History, and ref pointers are updated to the specified commit. Then, the Staging Index and Working Directory need to reset to match that of the specified commit. Any previously pending commits to the Staging Index and the Working Directory get reset to match Commit Tree. It means any awaiting work will be lost.
```java
git reset --hard  
```


If we say in terms of Git, then Git is a tool that resets the current state of HEAD to a specified state. It is a sophisticated and versatile tool for undoing changes. It acts as a time machine for Git. You can jump up and forth between the various commits. 

# Revert
In Git, the term revert is used to revert some changes. The git revert command is used to apply the revert operation. It is an undo-type command. However, it is not a traditional undo alternative. It does not delete any data in this process; instead, it will create a new change with the opposite effect and thereby undo the specified commit. Generally, git revert is a commit. If you want to remove something from history then git revert is the wrong choice.

```java 
git revert   
```

**< commit>**: The commit option is used to revert a commit. To revert a commit, we need the commit reference id. The git log command can access it.
```java
git revert <commit-id>  
```
**<edit>**: It is used to edit the commit message before reverting the commit. It is a default option in the git revert command.
```java
git revert -e <commit-id> 
```

# Cherry Pick
Applying some commit from one branch into another branch. 
In case you made a mistake and committed a change into the wrong branch, but do not want to merge the whole branch. You can revert the commit and apply it on another branch.

Suppose you are working with a team of developers on a medium to large-sized project. Some changes were proposed by another team member and you want to apply some of them to your main project, not all. Managing the changes between several Git branches can become a complex task, and you don't want to merge a whole branch into another branch. You only need to pick one or two specific commits. To pick some changes to your main project branch from other branches is called cherry-picking.
```java
git cherry-pick <commit id>  
```

uses- 
* **Scenario 1**: Accidently make a commit in the wrong branch.
* **Scenario 2**: Made the changes proposed by another team member.

# Merge conflicts- 
The "git merge" command- The git merge command is used to merge the branches. It can be used in various contexts. Some are as follows:
* **Scenario 1**: To merge the specified commit to the currently active branch
* **Scenario 2**: To merge commits into the master branch.

**Git Merge Conflict**- When two branches are trying to merge, and both are edited at the same time and in the same file, Git won't be able to identify which version to take for changes. Such a situation is called a merge conflict. If such a situation occurs, it stops just before the merge commit so that you can resolve the conflicts manually.

**Resolve Conflict**: git mergetool- To resolve the conflict, it is necessary to know whether the conflict occurs and why it occurs. The Git merge tool command is used to resolve the conflict.

```java
git rebase --continue
``` 
To resolve the conflict, enter the insert mode by merely pressing the I key and making changes as you want. Press the Esc key, to come out from insert mode. Type the: w! at the bottom of the editor to save and exit the changes. To accept the changes, use the rebase command.

# Stashing
Sometimes you want to switch branches, but you are working on an incomplete part of your current project. You don't want to make a commit to half-done work. Git stashing allows you to do so. The git stash command enables you to switch branches without committing to the current branch.

Generally, the stash's meaning is "store something safely in a hidden place." The sense in Git is also the same for stash; Git temporarily saves your data safely without committing. 

```java
git stash
```

# Remote
In Git, the term remote is concerned with the remote repository. It is a shared repository that all team members use to exchange their changes. A remote repository is stored on a code hosting services like an internal server, GitHub, Subversion, and more.

The developers can perform many operations with the remote server. These operations can be a clone, fetch, push, pull, and more.

```java
git remote
``` 
The git remote command allows accessing the connection between remote and local.
```java
git remote -v
``` 
To show the URLs that Git has stored as a short name.
```java
git remote add <short name><remote URL>
``` 
When we fetch a repository implicitly, git adds a remote for the repository. Also, we can explicitly add a remote for a repository. We can add a remote as a shot nickname or short name.
```java
git remote set-url <remote name><newURL>
```
We can change the URL of a remote repository. The git remote set command is used to change the URL of the repository.

# Git push
The push term refers to uploading local repository content to a remote repository. Pushing is an act of transferring commits from your local repository to a remote repository. Pushing is capable of overwriting changes.
```java
git push <option> [<Remote URL><branch name>]
```

```java 
git push origin master  
``` 
Generally, the term origin stands for the remote repository, and master is considered the main branch. So, the entire statement "git push origin master" pushed the local content on the master branch of the remote location.

# Git pull
The term pull is used to receive data from GitHub. It fetches and merges changes from the remote server to your working directory. The git pull command is used to pull a repository.

The pull request is a process for a developer to notify team members that they have completed a feature. Once their feature branch is ready, the developer files a pull request via their remote server account. Pull request announces to all the team members that they need to review the code and merge it into the master branch.

```java 
git pull <option> [<repository URL>]  
``` 
The pull command is used to access the changes (commits)from a remote repository to the local repository. It updates the local branches with remote-tracking branches. Remote tracking branches are branches that have been set up to push and pull from the remote repository. Generally, it is a collection of the fetch and merges commands. First, it fetches the changes from the remote and combined them with the local repository.

# Merge Request
The concept of git merging is basically to merge multiple sequences of commits, stored in multiple branches in a unified history or to be simple you can say in a single branch.

What happens is when we try to merge two branches, git takes two commit pointers and starts searching for a common base commit in those two specified bit branches. When git finds the common base commit it simply creates a “merge commit” automatically and merges each queued merge commit sequence.

A git merge operation is performed by running the command
```java 
git merge <name of the branch to be merged>
```

# GitLab and GitHub
## GitLab: 
GitLab is a repository hosting manager tool that is developed by GitLab Inc and is used for the software development process.
The following are some features of GitLab: 
* Open-source community edition repository management platform.
* Easy Maintaining of a repository on a server.
* Offers tools like Group Milestones, Time Tracking and Issue Tracker, etc. for effective development.
* More Spontaneous User interface and authentication features.
* User Permission and Branch protection are enhanced.

## GitHub: 
It is a platform for programmers to fix bugs together and host open-source projects. GitHub is designed for developers to help them track their changes in a project through the repository. A graphical web-based Git repository hosting service is called [GitHub]. It is the largest coding group on the planet. When you publish a piece of code or a project on GitHub, it gets a lot of attention. Programmers can find source codes in a variety of languages and make and monitor changes using Git, a command-line interface.
The following are some features of GitHub: 
* Specifies milestones and labels for the projects.
* Comparison view between branches is allowed.
* GitHub Pages allows us to publish and host websites within GitHub.
* Syntax highlight feature.
* It allows third-party API integrations for bug tracking and cloud hosting.

Both GitLab and GitHub are web-based repositories that help in code management and remote file sharing.
Gitlab is more secure than Github. GitHub is less secure as a security Dashboard, License Compliance is missing in GitHub.
GitLab is open-source for community edition. GitHub is not open source.

# Forking- 
A fork is a rough copy of a repository. Forking a repository allows you to freely test and debug with changes without affecting the original project. One of the excessive use of forking is to propose changes for bug fixing. To resolve an issue for a bug that you found, you can:
Fork the repository.
Make the fix.
Forward a pull request to the project owner.

There is no particular command for forking the repository; instead, it is a service provided by a third-party Git service like GitHub.

# AVL- Self-balanced binary search tree.

![WhatsApp Image 2023-01-20 at 11 42 32 AM](https://user-images.githubusercontent.com/89642500/214487223-479c5b91-eb93-4254-851e-972f9763ed45.jpeg)
![WhatsApp Image 2023-01-20 at 11 42 26 AM](https://user-images.githubusercontent.com/89642500/214487343-7d2bc179-8d59-45ca-9d9e-03d52cd62dd0.jpeg)
![WhatsApp Image 2023-01-20 at 11 42 23 AM](https://user-images.githubusercontent.com/89642500/214487371-b3c2fae1-ba22-46b5-9497-0923e6904389.jpeg)
![WhatsApp Image 2023-01-20 at 11 42 18 AM](https://user-images.githubusercontent.com/89642500/214487290-fd2ac978-6365-485e-a553-2d6d6122736f.jpeg)

```java
import java.util.Scanner;

public class AVL {

  public static class Node{
    int data;
    Node left; //left child
    Node right; //right child

    int ht=1; // height
    int bal=0; // balance

    Node(int data){
      this.data=data;
    }
  }

  public static void main(String[] args) {
     Node root=null;

     Scanner sc=new Scanner(System.in);

     while (true) {
       System.out.println("Your tree: ");
       display(root);

       System.out.println("Enter 1 to add a node");
       System.out.println("Enter 2 to remove a node");
       System.out.println("Enter 3 to end the program");

       int n=sc.nextInt();

       if (n==1) {
        System.out.println("Enter the value of the node: ");
        int val=sc.nextInt();
        root=add(root, val);
       } else if (n==2) {
        System.out.println("Enter the value of the node: ");
        int val=sc.nextInt();
        root=remove(root, val);
       } else{
         return;
       }
     }
      
  }

  static int height(Node node) {
    int lh = (node.left == null ? 0 : node.left.ht);
    int rh = (node.right == null ? 0 : node.right.ht);
    return Math.max(lh, rh) + 1;
  }

  static int balance(Node node) {
    int lh = (node.left == null ? 0 : node.left.ht);
    int rh = (node.right == null ? 0 : node.right.ht);
    return lh - rh;
  }

  static void display(Node node) {

    if (node == null)
      return;

    String lstr = (node.left == null ? "" : node.left.data + "");
    String rstr = (node.right == null ? "" : node.right.data + "");
    String str = lstr + "  <---- " + node.data + "[ height = " + node.ht + ", balance = " + node.bal + "]" + " ----> " + rstr;

    System.out.println(str);

    display(node.left);
    display(node.right);
  }

  static Node add(Node node, int val) {
    if (node == null)
      return new Node(val);

    if (val < node.data) {
      node.left = add(node.left, val);
    } else if (val > node.data) {
      node.right = add(node.right, val);
    }

    node.ht = height(node);
    node.bal = balance(node);

    if (node.bal > 1) { // ll or lr

      if (node.left.bal >= 0) { // ll
        node = rightRotate(node);
      } else { // lr
        node.left = leftRotate(node.left);
        node = rightRotate(node);
      }
    } else if (node.bal < -1) { // rr or rl

      if (node.right.bal >= 0) { // rl
        node.right = rightRotate(node.right);
        node = leftRotate(node);
      } else { // rr
        node = leftRotate(node);
      }
    }

    return node;
  }

  static Node rightRotate(Node z) {

    Node y = z.left;

    Node t3 = y.right;

    // rotate
    z.left = t3;
    y.right = z;

    z.ht = height(z);
    z.bal = balance(z);

    y.ht = height(y);
    y.bal = balance(y);

    return y;
  }

  static Node leftRotate(Node z) {

    Node y = z.right;

    Node t2 = y.left;

    // rotate
    z.right = t2;
    y.left = z;

    z.ht = height(z);
    z.bal = balance(z);

    y.ht = height(y);
    y.bal = balance(y);

    return y;
  }

  static Node remove(Node node, int val) {
    if (node == null) {
      return null;
    }

    if (val == node.data) {
      if (node.left != null && node.right != null) {
        int lmax = max(node.left);
        node.data = lmax;
        node.left = remove(node.left, lmax);
      } else if (node.left != null) {
        return node.left;
      } else if (node.right != null) {
        return node.right;
      } else {
        return null;
      }
    } else if (val < node.data) {
      node.left = remove(node.left, val);
    } else if (val > node.data) {
      node.right = remove(node.right, val);
    }

    node.ht = height(node);
    node.bal = balance(node);

    // bal = lh - rh
    if (node.bal > 1) { // ll, lr
      if (node.left.bal >= 0) { // ll
        node = rightRotate(node);
      } else { // lr
        node.left = leftRotate(node.left);
        node = rightRotate(node);
      }
    } else if (node.bal < -1) { // rr, rl
      if (node.right.bal < 0) { // rr
        node = leftRotate(node);
      } else { // rl
        node.right = rightRotate(node.right);
        node = leftRotate(node);
      }
    }

    return node;
  }

  static int max(Node node) {
    if (node.right == null) {
      return node.data;
    } else {
      return max(node.right);
    }
  }

}
```

