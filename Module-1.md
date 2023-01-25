# 17-01-2023
## Basics of git and github
Git is a modern and widely used **distributed version control system** in the world. It is developed to manage projects with high speed and efficiency. The version control system allows us to monitor and work together with our team members at the same workspace. 
GitHub is a Git repository hosting service. GitHub also facilitates with many of its features, such as access control and collaboration. It provides a Web-based graphical interface.

## Git Commands
### Git config- 
This command sets the author name and email address to be used with your commits. Git config is also used in other scenarios. 
cmd- git config --global user.email "your_email@example.com"
git config --global user.name "your_name"

### Git Init- 
This command is used to create a local repository.

### Git clone-
This command is used to make a copy of a repository from an existing URL. 
cmd- git clone <repository URL>  

### Git add-
To add one file- git add Filename  

To add more than one file- git add*  

### Git commit-
cmd- git commit -m " Commit Message"  

### Git status-
The status command is used to display the state of the working directory and the staging area. It allows you to see which changes have been staged, which haven't, and which files aren?t being tracked by Git.

### Git push-
It is used to upload local repository content to a remote repository. Pushing is an act of transfer commits from your local repository to a remote repo. It's the complement to git fetch, but whereas fetching imports commits to local branches on comparatively pushing exports commits to remote branches. Remote branches are configured by using the git remote command. Pushing is capable of overwriting changes, and caution should be taken when pushing.

Git push origin master- This command sends the changes made on the master branch, to your remote repository.

Git push -all- This command pushes all the branches to the server repository.

### Git pull-
Pull command is used to receive data from GitHub. It fetches and merges changes on the remote server to your working directory.
git pull URL  

### Git Branch-
This command lists all the branches available in the repository.

### Git Merge-
This command is used to merge the specified branch?s history into the current branch.
git merge BranchName 

### Git log-
This command is used to check the commit history.

### Git remote-
Git Remote command is used to connect your local repository to the remote server. This command allows you to create, view, and delete connections to other repositories. 



# 18-01-2023
## Repository- 
In Git, the repository is like a data structure used by VCS to store metadata for a set of files and directories. It contains the collection of the files as well as the history of changes made to those files. Repository in Git is considered as your project folder. A repository has all the project-related data. Distinct projects have distinct repositories.

There are two ways to obtain a repository. They are as follows:
1. Create a local repository and make it as Git repository.
2. Clone a remote repository (already exists on a server).

## Commit- 
It is used to record the changes in the repository. It is the next command after the [git add](https://www.javatpoint.com/git-add). Every commit contains the index data and the commit message. When we add a file in Git, it will take place in the staging area. A commit command is used to fetch updates from the staging area to the repository.

Commits are the snapshots of the project. Every commit is recorded in the master branch of the repository. We can recall the commits or revert it to the older version. Two different commits will never overwrite because each commit has its own commit-id. This commit-id is a cryptographic number created by SHA (Secure Hash Algorithm) algorithm.

cmd- git commit. It will prompt a default editor and ask for a commit message. 
git commit -a. The commit command also provides -a option to specify some commits. It is used to commit the snapshots of all changes. This option only consider already added files in Git. It will not commit the newly created files. 

git commit -m "Commit message." The -m option of commit command lets you to write the commit message on the command line. 

## .gitignore- 
The term "ignore" is used to specify intentionally untracked files that Git should ignore. It doesn't affect the Files that already tracked by Git.

Sometimes you don't want to send the files to Git service like GitHub. We can specify files in Git to ignore.
The file system of Git is classified into three categories:

Tracked: Tracked files are such files that are previously staged or committed.
Untracked: Untracked files are such files that are not previously staged or committed.
Ignored: Ignored files are such files that are explicitly ignored by git. We have to tell git to ignore such files.

Some commonly ignored files are as follows:
dependency caches
compiled code
build output directories, like /bin, /out, or /target
runtime file generated, like .log, .lock, or .tmp

The ignored files can be tracked on a .gitignore file that is placed on the root folder of the repository. No explicit command is used to ignore the file. 

How to Ignore Files Manually- Create a file named .gitignore if you do not have it already in your directory. 
Now, add the files and directories to the .gitignore file that you want to ignore. To add the files and directory to the .git ignore the file, open the file and type the file name, directory name, and pattern to ignore files and directories.
Now, to share it on Git, we have to commit it.


## Diffing- 
Git diff is a command-line utility. It's a multiuse Git command. When it is executed, it runs a diff function on Git data sources. These data sources can be files, branches, commits, and more. It is used to show changes between commits, commit, and working tree, etc.

Scenerio1: Track the changes that have not been staged.
Scenerio2: Track the changes that have staged but not committed.
Scenerio3: Track the changes after committing a file.
Scenario4: Track the changes between two commits.

## Branching- 
A branch is a version of the repository that diverges from the main working project. It is a feature available in most modern version control systems. A Git project can have more than one branch. These branches are a pointer to a snapshot of your changes. When you want to add a new feature or fix a bug, you spawn a new branch to summarize your changes. So, it is complex to merge the unstable code with the main code base and also facilitates you to clean up your future history before merging with the main branch.

The master branch is a default branch in Git. It is instantiated when first commit made on the project. When you make the first commit, you're given a master branch to the starting commit point. 

The git branch command allows you to create, list, rename and delete branches.

Create Branch- git branch  <branch name> 
List Branch- git branch --list  
Delete Branch- git branch -d<branch name>  
Delete a Remote Branch- git push origin -delete <branch name>  
Switch Branch- git checkout<branch name>  
Rename Branch-  git branch -m <old branch name><new branch name>
Merge Branch- git merge <branch name>  

## Log command- 
The advantage of a version control system is that it records changes. These records allow us to retrieve the data like commits, figuring out bugs, updates. But, all of this history will be useless if we cannot navigate it. At this point, we need the git log command.

Git log is a utility tool to review and read a history of everything that happens to a repository. Multiple options can be used with a git log to make history more specific.

Generally, the git log is a record of commits. A git log contains the following data:

A commit hash, which is a 40 character checksum data generated by SHA (Secure Hash Algorithm) algorithm. It is a unique number.
Commit Author metadata: The information of authors such as author name and email.
Commit Date metadata: It's a date timestamp for the time of the commit.
Commit title/message: It is the overview of the commit given in the commit message.

How to Exit the git log Command? Press the q (Q for quit). 

git log --oneline- So, usually we can say that the --oneline flag causes git log to display:
One commit per line
The first seven characters of the SHA
The commit message

git log --patch - we can say that the --patch flag is used to display:
Modified files
The location of the lines that you added or removed
Specific changes that have been made.

Filtering the Commit History- We can filter the output according to our needs. It's a unique feature of Git. We can apply many filters like amount, date, author, and more on output. 
By Amount:
We can limit the number of output commit by using git log command. It is the most specific command. This command will remove the complexity if you are interested in fewer commits. 

By Date and Time:
We can filter the output by date and time. We have to pass --after or -before argument to specify the date.

By Author:
We can filter the commits by a particular user.

By Commit message:
To filter the commits by the commit message. We can use the grep option, and it will work as the author option.



## Reset and Revert- 

Git Revert- In Git, the term revert is used to revert some changes. The git revert command is used to apply revert operation. It is an undo type command. However, it is not a traditional undo alternative. It does not delete any data in this process; instead, it will create a new change with the opposite effect and thereby undo the specified commit. Generally, git revert is a commit. If you want to remove something from history then git revert is a wrong choice.
  
cmd- git revert   

< commit>: The commit option is used to revert a commit. To revert a commit, we need the commit reference id. The git log command can access it.
git revert <commit-ish>  

<--edit>: It is used to edit the commit message before reverting the commit. It is a default option in git revert command.
git revert -e <commit-ish> 

Git Reset- The term reset stands for undoing changes. The git reset command is used to reset the changes. The git reset command has three core forms of invocation. These forms are as follows.
Soft
Mixed
Hard

If we say in terms of Git, then Git is a tool that resets the current state of HEAD to a specified state. It is a sophisticated and versatile tool for undoing changes. It acts as a time machine for Git. You can jump up and forth between the various commits. 

## Cherry Pick- 
Applying some commit from one branch into another branch. 
In case you made a mistake and committed a change into the wrong branch, but do not want to merge the whole branch. You can revert the commit and apply it on another branch.

Suppose you are working with a team of developers on a medium to large-sized project. Some changes proposed by another team member and you want to apply some of them to your main project, not all. Since managing the changes between several Git branches can become a complex task, and you don't want to merge a whole branch into another branch. You only need to pick one or two specific commits. To pick some changes into your main project branch from other branches is called cherry-picking.

uses- Scenerio1: Accidently make a commit in a wrong branch.
Scenario2: Made the changes proposes by another team member.


## Merge conflicts- 
The "git merge" command- The git merge command is used to merge the branches.

It can be used in various context. Some are as follows:
Scenario1: To merge the specified commit to currently active branch
Scenario2: To merge commits into the master branch.

Git Merge Conflict- When two branches are trying to merge, and both are edited at the same time and in the same file, Git won't be able to identify which version is to take for changes. Such a situation is called merge conflict. If such a situation occurs, it stops just before the merge commit so that you can resolve the conflicts manually.

Resolve Conflict: git mergetool- To resolve the conflict, it is necessary to know whether the conflict occurs and why it occurs. Git merge tool command is used to resolve the conflict.

git rebase --continue- To resolve the conflict, enter in the insert mode by merely pressing I key and make changes as you want. Press the Esc key, to come out from insert mode. Type the: w! at the bottom of the editor to save and exit the changes. To accept the changes, use the rebase command.

## Stashing- 
Sometimes you want to switch the branches, but you are working on an incomplete part of your current project. You don't want to make a commit of half-done work. Git stashing allows you to do so. The git stash command enables you to switch branches without committing the current branch.

Generally, the stash's meaning is "store something safely in a hidden place." The sense in Git is also the same for stash; Git temporarily saves your data safely without committing. 

cmd- git stash  

## Remote- 
In Git, the term remote is concerned with the remote repository. It is a shared repository that all team members use to exchange their changes. A remote repository is stored on a code hosting service like an internal server, GitHub, Subversion, and more.

The developers can perform many operations with the remote server. These operations can be a clone, fetch, push, pull, and more.

cmd- git remote. The git remote command allows accessing the connection between remote and local.
git remote -v. To show the URLs that Git has stored as a short name.
git remote add <short name><remote URL>. When we fetch a repository implicitly, git adds a remote for the repository. Also, we can explicitly add a remote for a repository. We can add a remote as a shot nickname or short name.
git remote set-url <remote name><newURL>. We can change the URL of a remote repository. The git remote set command is used to change the URL of the repository.

## Forking- 
A fork is a rough copy of a repository. Forking a repository allows you to freely test and debug with changes without affecting the original project. One of the excessive use of forking is to propose changes for bug fixing. To resolve an issue for a bug that you found, you can:
Fork the repository.
Make the fix.
Forward a pull request to the project owner.

There is no particular command for forking the repository; instead, it is a service provided by third-party Git service like GitHub.


## GitLab and GitHub-
GitLab: GitLab is a repository hosting manager tool that is developed by GitLab Inc and is used for the software development process.
Following are some features of GitLab: 
* Open-source community edition repository management platform.
* Easy Maintaining of a repository on a server.
* Offers tools like Group Milestones, Time Tracking and Issue Tracker, etc. for effective development.
* More Spontaneous User interface and authentication features.
* User Permission and Branch protection are enhanced.

GitHub: It is a platform for programmers to fix bugs together and host open-source projects. GitHub is designed for the developers and to help them track their changes into a project through the repository. A graphical web-based Git repository hosting service is called [GitHub]. It is the largest coding group on the planet. When you publish a piece of code or a project on GitHub, it gets a lot of attention. Programmers can find source codes in a variety of languages and make and monitor changes using Git, a command-line interface.
Following are some features of GitHub: 
* Specifies milestones and labels to the projects.
* Comparison view between branches is allowed.
* GitHub Pages allows us to publish and host websites within GitHub.
* Syntax highlight feature.
* It allows third-party API integrations for bug tracking and cloud hosting.

Both GitLab and GitHub are web-based repositories that help in code management and remote file sharing.
Gitlab is more secure than Github. Github is less secure as security Dashboard, License Compliance is missing in GitHub.
GitLab is open-source for community edition. GitHub is not open source.


# 19-01-2023
## AVL- Self balanced binery search tree.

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

