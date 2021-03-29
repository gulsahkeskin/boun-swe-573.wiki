# Git
Git is a free and open source distributed version control system designed to manage from small to large software development projects.

You can reach their official site from [here.](https://git-scm.com)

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

`$ git init myproject` - initializes the project from the command line

`$ cd myproject` - creates the directory of the project file will be located and also historical elements of your docs, images, source code

`$ git add .` - notices the files and makes the files ready to be "committed"

`$ git commit -m"your message for the code"` - allows to commit permanently record historical version


