# Git
Git is a free and open source distributed version control system designed to manage from small to large software development projects.

You can reach more detail from [ official website of Git](https://git-scm.com).

Let's break down into small chapters to understand the basics of Git.

## What is version control?

Consider your daily efforts when you are working on a project; alone or with your team. What are the most basic actions you make in a day? 

* Create
* Save 
* Edit
* **Save again**

This where version control helps on when you did the change, why you did it and the content of the modification. It can be a typo correction, color change, creating new documents, descriptions etc. These all will be available to you at any time in future. This is commonly referred as **History tracking**.

Now consider the times when you work with other people your colleagues, coworkers. Simple revision history would not be enough. This is where Git really shines: _Collaboration_.

Here Git provides more details about who made the change, when the change is happened and why. There may be similar or adjacent files that needs to be merged when working as a team. Git provides the team to identify if changes needs to be merged thanks to its precise tracking mechanism. 

## Recap for the Git as a version control system

* Fast and modern implementation of version control
* Provides history of content changes
* Modifications can be done by multiple users, simultaneously
* Can be used by anyone - not only coders but also designers, authors, knowledge workers in general

# Git basics

Step by step description to set up Git control structure for a project is described below, along with respective codes.

***

* initialize the project from the command line

`$ git init myproject`

* create directory for the project file will be located and also historical elements of your docs, images, source code

`$ cd myproject`

* Make the files ready to be "committed"

`$ git add .` 

* Commit your updates permanently record historical version

`$ git commit -m"your message for the code"` 

***

The next step is when working with others, from different machines, on different times. Assume two developers working on the same project.

Here is how they should work on their own part of the project.
***

* _Developer A_ creates her branch

`$ git checkout master`

* Made her revisions and commits them

`$ git commit -a -m"developer update note"`

* Sends it to central server

`$ git push`

* _Developer B_ creates a new branch

`$ git checkout -b myfeature`

* Commits her changes 

`$ git commit -a -m"herchanges`

* Pushes her changes to origin

`$ git push origin myfeature`

Last step is critical. Bringing all the code and merging together the work of both of developers. Master first pull the files to her machine then merge with other developers work. It will work step by step through changes to show if there are any collapses.

`$ git pull`

`$ git merge myfeature`

You can also benefit from advanced features of Git. For advanced users, it is possible to make graphical representations, glue together small programs etc. 

Git works well for both beginners and advanced users.



