# Why
The proposal of a new releasing strategy comes from the need to push changes or fixes to production, without pushing new features that may have already been merged into the master branch.
# How
By creating a branch per release and pushing that branch to production / staging, we will be able to cherry pick commits from master and backport them to the last published version.

Follow [the main guide](https://github.com/iov-one/ponferrada/wiki/Releasing) but perform the `yarn` commands in the release branch instead of master.