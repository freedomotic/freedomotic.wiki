Some rules:

1. Always, always, always develop on a feature branch. 
2. Never, never, never commit / rebase / merge changes from a feature branch to the master.
3. The master must reflect the Freedomotic master, and must be pulled frequently and rebased TO feature branches, never from feature branch to the master.
4. Failing to do the previous, will probably ends with a pull request rejected.
5. As a recommendation, use meaningful branches names, they are going to be public

![Git Worklflow](http://freedomotic.com/sites/default/files/easy_gallery/medium_Freedomotic_Workflow.png)

##Reference##
http://git-scm.com/book/en/Distributed-Git-Contributing-to-a-Project#Public-Small-Project