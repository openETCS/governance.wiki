### Purpose
This guidance aims to explain how SmartGit manages branches so any committer is capable of switching between them, creating local branches and pushing contributions into the corresponding github repository.

### Creating new local branches
Whenever it is necessary to work with a branch different from the default one (the master branch), a local branch shall be created and linked to the branch available remotely. 
As you see in the next image you have in the ‘Branches’ tab two sections:
* _Local branches_: list of the branches created and managed locally by the user. By default the master branch is created and linked to the master branch available remotely in github.
* _Origin_: all the branches available remotely in github.

At the moment of the creation of this guidance there were the following remote branches available in the origin (github). Additional information about the last commit is provided by putting the pointer over any of them:

![Branches](https://github.com/openETCS/governance/wiki/images/Smartgit/1.jpg)

The remote branches cannot be managed using the Smartgit tool, so the user should work with local branches linked to the remote ones. Any change done in the local branches, once it has been confirmed by doing the commit and push operations, is reflected remotely.

In the example given there is only one local branch available: the master branch. It appears by default and it is linked to the master tree in the origin. In this way the user can work with that branch without further configuration.

However, in the openETCS project we shall work in a branch in case we are completing sections or after the launch of a revision process. In this way, the version available in the tree master is stable and maintains coherence and integrity while the authors of the document or committers are working on it using a different branch.

The new branch shall be created remotely (directly on github) by the Product Owner and then the committers should create a local branch an link it to this branch available in the origin before pushing contributions. Otherwise the changes shall be included in the master branch and it is not the behavior desired.

Follow these steps to create a new branch and link it to the remote branch: 

1.Click on **Branch –> Add Branch**.
  
![Add branch](https://github.com/openETCS/governance/wiki/images/Smartgit/2.jpg)

2.Enter a **new branch name**. It is highly recommended to use the same name the remote branch has in order to avoid confusion.

![Introduce the name of the new branch](https://github.com/openETCS/governance/wiki/images/Smartgit/3.jpg)

3.Click the button **Add branch**.

!['Add branch' button](https://github.com/openETCS/governance/wiki/images/Smartgit/4.jpg)

4.You have now two branches called ‘RC_QAPlan_0.9.5.4’; the remote github branch and one called with the same name at your PC.

![New branch appears](https://github.com/openETCS/governance/wiki/images/Smartgit/5.jpg)

5.However the branches are not linked yet. You need to inform Smartgit to what remote branch you want to link the new local branch. To do this, selected the branch you have just created locally and in the contextual menu select **Set tracked branch**. A new dialog appears and there you should select the remote branch you want be linked to.

![Indicate the remote branch you want to be linked to](https://github.com/openETCS/governance/wiki/images/Smartgit/6.jpg)

6.From this moment on, you can see that the local branch ‘RC_QAPlan_0.9.5.4’ is linked to the remote one thanks to the label ‘origin’ that has just appeared. Sometimes you see some numbers on red or/and green: 

a. The _green numbers_ indicate there are some changes available in that branch that have been not download in the local repository you have. If you click on the ‘Pull’ button the local repository is updated for the selected branch and the green numbers disappear.  

b. The _red numbers_: you have pushable commits in that local branch that have been not included in the remote repository. You can perform a synchronization or a push and then the numbers disappear.

In the image the master branch has been updated and the green numbers have disappeared.

![Local branch linked to the remote one](https://github.com/openETCS/governance/wiki/images/Smartgit/7.jpg)

7.Now the ‘RC_QAplan_0.9.5.4’ branch is ready to use. As you are by default in the master branch you shall switch the branch to put this local branch as the working branch.  To do this, select in the context menu of the new branch the **Switch branch** option and confirm the operation.

![Switch to the local branch](https://github.com/openETCS/governance/wiki/images/Smartgit/8.jpg)

![Working branch](https://github.com/openETCS/governance/wiki/images/Smartgit/9.jpg)