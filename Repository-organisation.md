## Global organisation
This git is (or will be) organised in **branches**. The important fact is to remember that branches are free: **use and abuse branches**. Branches are easy to use when you're used to.

Most important point for this project: **NEVER MERGE MANUALLY** (never, nerver, never).  
Always use a **Pull Request (PR)**, and let somebody else accept it. This is very important to avoid messy merges.  
Branch merges are the main source of misusage of git, and produce sometimes very horrible results ("oops, lost everything done last 2 mounths"). PR are a very great way to avoid that, they allow people to read a merge before accept it. This is why it is so important that you never merge manually branches, and let **somebody else** read your PR before accepting it, he will notice merge errors better than you.


## Branches

The main branches of this project:
* **master**: never modify anything here. This is the branch of fully working things, everything here muste be stable and pass the tests. To push something finished in *master*, create a *pull request* from your branch to *master*.
* **feature-xyz**: branch to develop a new feature (the number is the number of the issuer related to the feature).
* **bug-xyz**: branch to debug (the number is the number of the issue related to the bug).

### How to develop something new ?
First, if your feature is not listed in the [issues](), create one.
Then, just create a new branch. This branch must have a name like *feature-xyz*, where xyz is the number of the issue related to the feature.
The main word is: **one feature, one branch**.

You're now the master of this branch, don't hesitate to create sub-branches for your feature, to test risky things, debug, ... And merge (always with PRs) them when needed.

When your feature is ready, or is in a stable step, create a pull request for *master*. When your branch is merged to master, if the feature is totally finished, close your branch, then, close your issue.


### How to debug something
First, if the bug is not listed in the [issues](), create one.
Then, just create a new branch. This branch must have a name like *bug-xyz*, where xyz is the number of the issue related to the bug.
Here, again: **one bug, one branch**.

The bug can come from *master* (but it will not, as *master* will have no bugs); or another branch, please use the same methodology to correct bugs in branches *feature-xyz*. Just remember to fork the right branch, the one where the bug is.

When the bug is corrected, never merge directly, even for a small bug. Just create a PR and let somebody else read your modifications and accept (or reject) the PR.
