# Typical Git Workflow

> :warning: IF YOU ARE NEW TO GIT AND GITHUB:
>
> we highly recommend that you read about [Git Branches](https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows) and read this entire page CAREFULLY and COMPLETELY


If you haven't already done so, navigate to your local repo and use the following command to pull the most recent version of the repo:
```
$ git pull
```

## Create a New Branch

1. We are using the `main` branch as our deployment branch. You'll want to create a new branch for the issue you are contributing to.
2. Use the following to create a new branch:
```
$ git checkout -b NameOfYourNewBranch
```
3. Publish your new *local* branch to remote
```
$ git push origin NameOfYourNewBranch
```

## Work With Your Branch

1. Add, create or modify files as you see fit according to the issue you are working on. Git will track any changes you make (provided they are in the project folder) 
2. You want to **add** the files you want to keep track of to the *staging area* of git. You do so with:
```
To add a specific file
$ git add fileName

Or to add all changes
$ git add .
```

3. It is good practice to make a new commit every time there is significant change to the file(s) you are tracking:
```
$ git commit -m "brief description of what you did"
```

4. If this seems confusing, Codecademy has a [Git Course](https://www.codecademy.com/learn/learn-git) or check the [Git Handbook](https://guides.github.com/introduction/git-handbook/#basic-git)

5. Once you are finished with all your changes and you have used commit to add them to the staging area, **push** them to remote:
```
$ git push origin NameOfYourNewBranch
```

6. After your changes are pushed to GitHub, you can go to the repo page and create a *pull request* (PR for short) so that others can review your work and approve the changes.

## PRs

1. Once your commits are pushed to origin (the repo hosted on GitHub), you will see a new message on the site, something like "[branch name] has recent pushes" and a green button with "Compare & Pull Request". Click it.
2. On the right side you should see a menu with an option to add reviewers. Invite others to review your work! Lyallstewart, aedwardg, Victoria-DR and mikejoh12 are the main contributors so feel free to request a review from one, or multiple, of us.
3. Don't forget to add a meaningful commment to your PR. It should be brief and explain why your changes should be merged into the DEV branch. 
4. You can also use keywords to automatically link your PR to an open issue. [Read all about it here](https://docs.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue).
5. Congrats on your contribution! Reviewers might either approve the PR and merge it, or post comments with feedback.

Remember to check out the **main** branche to ensure you have the most recent version of the code. You can get the latest version by using the following command:
```
$ git pull origin
```

## Clean Up

1. Typically, we want to use one branch per issue. That means that once your PR is merged into the `dev` branch, you should delete the branch (and create a new one if there is another issue you want to work on).
2. Once your PR has been merged you will be able to delete the branch by clickig on the "delete branch" button at the bottom of the PR.