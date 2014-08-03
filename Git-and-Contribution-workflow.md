This guide asumes some knowledge of google code and basic elements of git.
##Initialization##
###Create your own Freedomotic server clone (fork)###

1. Create an account on https://github.com
2. Navigate to: https://github.com/freedomotic
3. Click on Fork button

It will create a clone (fork) of the project in your account accessing by https://github.com/YOUR-GITHUB-USERNAME/freedomotic

### Create the local clone of your online sandbox ###
This repository is where all development is going to be made.
On the local pc (usually the development pc) create a clone of your sandbox:

`git clone https://github.com/YOUR-GITHUB-USERNAME/freedomotic.git`

Now the repository is ready to work with.

##Development##
A normal git development workflow should be used with some considerations:

1. Always, always, always develop on a feature branch. 
2. Never, never, never commit / rebase / merge changes from a feature branch to the master.
3. The master must reflect the Freedomotic master, and must be pulled frequently and rebased TO feature branches, never from feature branch to the master.
4. Failing to do the previous, will probably ends with a pull request rejected.
5. As a recommendation, use meaningful branches names, they are going to be public

![Git Worklflow](http://freedomotic.com/sites/default/files/easy_gallery/medium_Freedomotic_Workflow.png)

##Reference##
http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project#Public-Small-Project