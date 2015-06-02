## Developer workflow (aka. branching policy)

The main/official repositories under the [epics-base github group](https://github.com/epics-base) are used for releases.
Development is done outside of the official repositories.

It is suggested to use the [github fork process](https://help.github.com/articles/fork-a-repo/)
for work in progress.
Either as a prelude to [creating a pull request](https://help.github.com/articles/using-pull-requests/),
or to work with others
[as collaborators](https://help.github.com/articles/permission-levels-for-a-user-account-repository/).

A developer may allow other github users to push changes to a personal repository by
[adding them as collaborators](https://help.github.com/articles/adding-collaborators-to-a-personal-repository/)
for that repository.

## Branch and Tag names

In the main/official repository the focus of active development is the "default" branch.
Releases are marked by tags with the release number seperated by dots (ie "4.0.1").
Bugfix/patch releases are made on branches named for the series ("release/<series>").
For example, "release/4.0" would contain bugfixes in the 4.0.X series.

Release branches need not be created until the first bugfix is committed.
