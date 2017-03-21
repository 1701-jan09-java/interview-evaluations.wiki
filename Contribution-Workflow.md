# Contribution Workflow

## Claim an issue
Check our [GitHub issues](https://github.com/1701-jan09-java/interview-evaluations/issues) for anything that interests you. We have many labels you can search by, including a `for-new-contributors` label.

If there is no one assigned to the issue, you may claim it by commenting.

## Fork

If you haven't already, fork the [interview-evaluations repository](https://github.com/1701-jan09-java/interview-evaluations) by clicking the **Fork** button on the top right.

### Sync forked repo

Make sure you have a remote for the *upstream* repository.

```
git remote -v
```

If you don't have it, add it.

```
git remote add upstream https://github.com/1701-jan09-java/interview-evaluations.git
```

Fetch changes from the **upstream master** branch.

```
git checkout master
git fetch upstream master
```

Rebase local master with the **upstream/master** branch.

```
git rebase upstream/master
```

Check status.

```
git status
```

Push changes to **origin master**.

```
git push origin master
```

### Create feature branch

Create a feature branch to work on your issue (in the format of **XX-description** where **XX** is the issue number).

```
git checkout -b 77-fix-person-not-found
```

## Work on your issue

Test your changes frequently.

```
mvn test
```

Add and commit changes.

```
git add src/main/java/com/revature/controllers/PersonController.java

git commit -m "Fix response for person not found"
```

Push changes to your repository.

```
git push origin 77-fix-person-not-found
```

## Create a pull request (PR)

### Checkout your feature branch

```
git checkout 77-fix-person-not-found
```

### Run tests

```
mvn test
```

### Rebase from upstream

```
git fetch upstream master

git rebase -i upstream/master
```

### Push changes to your repository
If it fails, you may need to *force push* by adding the `-f` flag.

```
git push origin 77-fix-person-not-found
```

### Create a PR

Go to your fork and create a PR.

**base fork:** 1701-jan09-java/interview-evaluations  
**base:** master  
**head fork:** *your forked repo*  
**compare:** 77-fix-person-not-found

## Review process

### Status checks

The CI pipeline will do some analysis of your changes. All status checks must pass before the PR can be merged.

### Review

Maintainers will review your code and may request further changes. Be active in the discussion to ensure a quick turnaround. 

