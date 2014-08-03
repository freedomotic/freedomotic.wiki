This guide asumes some knowledge of google code and basic elements of git.
##Initialization##
###Create your own Freedomotic clone (fork)###

1. Create an account on https://github.com if you don't have one.
2. For freedomotic following this link: https://github.com/freedomotic/freedomotic/fork

It will create a clone (fork) of the project in your account which can be accessed from https://github.com/YOUR-GITHUB-USERNAME/freedomotic

### Create the local clone of your online sandbox ###
This repository is where all development is going to be made.
On the local PC create a clone of your sandbox:

`git clone https://github.com/YOUR-GITHUB-USERNAME/freedomotic.git`

Now the repository is ready to work with.

##Development##
Some rules:

1. Always, always, always develop on a feature branch. 
2. Never, never, never commit / rebase / merge changes from a feature branch to the master.
3. The master must reflect the Freedomotic master, and must be pulled frequently and rebased TO feature branches, never from feature branch to the master.
4. Failing to do the previous, will probably ends with a pull request rejected.
5. As a recommendation, use meaningful branches names, they are going to be public

![Git Worklflow](http://freedomotic.com/sites/default/files/easy_gallery/medium_Freedomotic_Workflow.png)

##Reference##
http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project#Public-Small-Project