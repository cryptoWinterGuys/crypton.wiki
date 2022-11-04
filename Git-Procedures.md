# Introduction

Use this document to both understand the workflow for pushing / pulling code, as well as a general instructive help to understand good git and github usage procedures more generally.

# Code Review

Code reviewing a developer's code can take on many forms.  In general, it is good in the beginning stages of a project to:

1. Review the code and demo the functionality live, with a code review buddy, and 
2. To push that same code (share code) into the repo, which the same code reviewer can review.

The advantage of doing these two steps together is that the reviewer gets to see the code working, ask questions, and understand your work approach before diving into the code itself.

What follows is a step-by-step guide for this workflow.  Remember that as the team gets use to working together and the code is commonly understood across a team, the in-person reviews may become less and less of a requirement, as it were.

## Step-by-step guide with A Buddy 👤👤

### Pro Tip :zap: 

> Start the review with your code review buddy prior to running the `$ git add .` command.  This way you can use the UI tools in your IDE and the git bash window to quickly and easily identify pending changes in the working directory.

**_A Few Starting Assumptions..._**

These instructions assume that you are:

1. NOT IN (main) -- you are in your own branch.  

- You did this prior to working on your code changes by running the `$ git checkout -b my-branch-name` command.  

- If you are not on your own branch, you should run this command:

```bash
git checkout -b my-branch-name
```

> Change "my-branch-name" to either your name, like "alice" or "james" etc, or to the name of the feature you are building, such as "blog" or "news" etc.

## Steps

1. Find a buddy 👤👤 (i.e. team members) do all of these steps with you.

2. Open your IDE (VS code, etc) and **first** demo the feature and it's functionality live, such as by launching with Live Server in the browser.

> This is an interactive process so if you are the buddy 👤👤, you should ask questions and make sure you understand what you are seeing.

3. Return to VS code and show the changes, deletions, additions you have made.

> Mr/s. Buddy 👤👤 -- make sure you understand the code and if it impacts any other parts of the application.  ASK QUESTIONS.

4. Open a "Git Bash" or terminal window (MacOS) (inside the IDE is quickest) and ensure you are in the project parent working folder on your local machine.

### Summary / Recap of the Above Steps:

- You should run :runner: your code and demonstrate a working product
- Your buddy should review all your code changes with you.
- You should explain to your buddy what the code is doing and why.
- Verify that there are no errant changes to files that should not be modified. 
- Verify all changes are meaningful (and that you are not just committing changes deleting or adding white space, for example).

## Verify Changes

Next, we will verify pending changes in preparation to push the code up to git / github.

1. ### View Pending Changes

``` bash
git status
```
Add all current changes, i.e. stage untracked files and changes

``` bash
# Add current changes
git add -A

# or
git add .
```

Commit changes with message -- do not forget the commit message or the terminal will hang 

``` bash
# Commit changes
git commit -m 'meaningful messages of what you did'
```

Switch (or checkout) to main branch.  This is an extra step to try and keep things in an easier place to roll back from.

```bash
# switch to main 
git checkout main
```

Pull the last master code down to your local main.

```bash
# this will `fetch` and `merge` your local main with the remote main
git pull origin main
```

There should not be any messages that indicate a merge up to this point. 

> If there is, pause here and speak with an instructor until you know how to handle these situations. Next we switch back to our branch

```bash
git checkout MY-BRANCH-NAME
```
## Time to Merge  

```bash
# merge the local main into your local branch
git merge main
```

At this point you may find yourself in a merge situation. 

A place where you have to manually look at the code files and determine why Git could determine which changes to adopt. 

---

## To Merge Or Not To Merge...

If you find yourself in a merge situation, you have to be very careful to resolve all changes before moving forward. 

Moving forward without resolving all the conflicts in every file will leave your code files in corrupted format or may cause undesired deletions. 

> Work through this with your code review buddy 👤👤

- You and your buddy must inspect all conflicts and decide what code to adopt. 
- Make note of these decisions.
- Use your UI tools to resolve any conflicts in all files.
- Run, test, and verify your code

**You are not done "merging" until your git bash command line is free of the "(xxxxxx | merging)" messages.** 

If you were prompted to merge, make sure you run the `git add` and `git commit` commands first to complete the merge process. 

-------------

What happens next is determined by if you had to merge. 

1. If you did NOT have to merge you can just run through the code again as a sanity check and then move on to the next steps.

**2. If you did have to merge**, you have to treat this code base like it was brand new and give it a thorough walk through by code review and demo and run the code.

## Merge with Care​ 

Every time you go through a merge you have to take great care in testing your code. 

The merge indicates that there are changes to your application. 

Your application is your work product. 

Examine it carefully.

You will have ample opportunities to double check, or triple check your work before you accept any merge requests. 

Take every advantage to make sure you are not removing anyone's work.


```bash
# check status of files
git status
```

## Push to server

```bash
# push to server
git push origin HEAD
```

## Pull Request

It is now time to submit a pull request or PR on github.