# Git Branching

When more than one engineer commits to the same Git repository, branches enter
the picture, and there is a potential for conflicts between changes. It is
important to understand this fundamental concept and work harmoniously with
branches.


## What are Branches in Git?

In Git, a branch is all the commits behind a branch tag. Suppose you have
three commits in `master`, where commit `C` is the latest:

```
A--B--C (master)
```

We would say that commits `A`, `B`, and `C` are all part of the `master`
branch. Now let's add a few commits on a branch called `newfeature`:

```
A--B--C (master)
       \
        D--E (newfeature)
```

The `newfeature` branch includes `A`, `B`, `C`, `D`, and `E`. The branch tag
`master` lives only on commit node `C`. The branch tag `newfeature` is only
set on commit node `E`. The other commits in our example do not have tags.

This node-labeled approach is extremely powerful and sets up a git repository
as a tree of commit nodes, which may be traversed and transformed.


## How do we see a git commit tree?

If you prefer GUIs, `gitk` comes with git distributions. On the commandline,
you can use:

```
git log --graph --oneline --decorate
```

The result of running this command on a repository with the form

```
A--B--C (master)
       \
        D--E (HEAD -> newfeature)
```

might be

```
* E (HEAD -> newfeature) This is the topic line for commit E
* D This is the topic line for commit D
* C (master) This is commit C, the current master commit
* B This is the topic line for commit B
* A This is the topic line for commit A
```


The `graph` option displays the commit log as a tree instead of as a
chronological history. This has the advantage of showing how each new commit
changes the previous.

The `oneline` option displays commit message topic lines. A commit message has
this format:

```
Topic Line

Longer description
```

The `decorate` option annotates what tags are associated with each commit.

Life is easier with git aliases:

```
git config --global alias.tlog "log --graph --oneline --decorate"
git tlog
```


## What is the HEAD tag?

The `HEAD` tag is like a cursor in a text editor: it signifies which git
commit is being used for your working tree (the current set of files in your
git directory) and which branch it follows. It is controlled by commands
like `checkout` and `rebase`.

We will use this commit history as a base for each example:

```
* E (HEAD -> newfeature) This is the topic line for commit E
* D This is the topic line for commit D
* C (master) This is commit C, the current master commit
* B This is the topic line for commit B
* A This is the topic line for commit A
```

Example 1: `git checkout E`

This command detaches `HEAD` from the branch and just points it at the commit.
Git will inform you that it is in a detached `HEAD` state. Here is what our
log command would show:

```
* E (HEAD, newfeature) This is the topic line for commit E
* D This is the topic line for commit D
* C (master) This is commit C, the current master commit
* B This is the topic line for commit B
* A This is the topic line for commit A
```

Example 2: `git checkout master`

This changes the current working tree to reflect what is in `master`, and it
attaches `HEAD` to the `master` branch:

```
* E (newfeature) This is the topic line for commit E
* D This is the topic line for commit D
* C (HEAD -> master) This is commit C, the current master commit
* B This is the topic line for commit B
* A This is the topic line for commit A
```


## CRUD on Branches

Git has a lot of API for Creating, Reading, Updating, and Deleting branches,
and we will just cover a few basics using our current example:

```
* E (HEAD -> newfeature) This is the topic line for commit E
* D This is the topic line for commit D
* C (master) This is commit C, the current master commit
* B This is the topic line for commit B
* A This is the topic line for commit A
```

Use `git branch newbranch` to create a branch where HEAD is, and note that it
is not automatically checked out:

```
* E (newbranch, HEAD -> newfeature) This is the topic line for commit E
* D This is the topic line for commit D
* C (master) This is commit C, the current master commit
* B This is the topic line for commit B
* A This is the topic line for commit A
```

You already know how to use `git checkout newbranch` to switch to it:

```
* E (HEAD -> newbranch, newfeature) This is the topic line for commit E
* D This is the topic line for commit D
* C (master) This is commit C, the current master commit
* B This is the topic line for commit B
* A This is the topic line for commit A
```

To update a branch's position, `HEAD` must reference the branch, and you can
use `git reset --hard D` to set the current branch to be associated with
commit `D` now:

```
* E (newfeature) This is the topic line for commit E
* D (HEAD -> newbranch) This is the topic line for commit D
* C (master) This is commit C, the current master commit
* B This is the topic line for commit B
* A This is the topic line for commit A
```

You can rename a branch with `git branch -m renamedbranch`:


```
* E (newfeature) This is the topic line for commit E
* D (HEAD -> renamedbranch) This is the topic line for commit D
* C (master) This is commit C, the current master commit
* B This is the topic line for commit B
* A This is the topic line for commit A
```

To delete the branch, we checkout another commit and then
use `git branch -d renamedbranch`:

```
* E (HEAD -> newfeature) This is the topic line for commit E
* D This is the topic line for commit D
* C (master) This is commit C, the current master commit
* B This is the topic line for commit B
* A This is the topic line for commit A
```


## What about origin?

When we clone a git repository from Github using default settings, the Github
location is the default "remote" for cloned branches. You can get information
about remotes for which your repository is configured by using `git remote -v`:

```
origin	git@github.com:YourOrganization/SomeRepo (fetch)
origin	git@github.com:YourOrganization/SomeRepo (push)
```

If we added a remote for the same repository shared by William with

```
git add william ssh://server_with_william_stuff/Projects/SomeRepo
```

then `git remote -v` would now show:

```
origin	git@github.com:YourOrganization/SomeRepo (fetch)
origin	git@github.com:YourOrganization/SomeRepo (push)
william	ssh://server_with_william_stuff/Projects/SomeRepo (fetch)
william	ssh://server_with_william_stuff/Projects/SomeRepo (push)
```

By default, `git fetch` and `git pull` mean to fetch from the remote indicated
by the configured upstream branch for the current branch. We can also specify
which remote to use with `git fetch origin` or `git pull william`.


## What is git pull?

A pull is a fetch and then a merge by default.

* fetch -- Download the latest version of the repository from remote, and
  update the local repository's tags to be the same as the remote's tags.
* merge -- Merge differences for the current branch with the fetched upstream
  version of the branch.


For safer and non-destructive pulls, I highly recommend changing your default
settings to rebase by default after a fetch.

* rebase -- Apply new or differing changes in the current branch on top of the
  fetched upstream version of the branch.


You can use:

```
git config --global branch.autosetuprebase always
git config --local branch.master.rebase true
```

To get a better understanding of pulling from Github, we will use this picture:

```
Your Local:
A--B--C (master, origin/master)--D--E (HEAD->feature, origin/feature)

Teammate's Local:
A--B--C (master, origin/master)--D--E (HEAD->feature, origin/feature)

Github:
A--B--C (master)--D--E (feature)
```


### Fast-forward Merges

Suppose your teammate creates two new commits onto the `feature` branch:

```
Your Local:
A--B--C (master, origin/master)--D--E (HEAD->feature, origin/feature)

Teammate's Local:
A--B--C (master, origin/master)--D--E (origin/feature)--F--G (HEAD->feature)

Github:
A--B--C (master)--D--E (feature)
```

Then she pushes the two new commits to origin, which uploads the new commit
data and updates tags remotely:

```
Your Local:
A--B--C (master, origin/master)--D--E (HEAD->feature, origin/feature)

Teammate's Local:
A--B--C (master, origin/master)--D--E--F--G (HEAD->feature, origin/feature)

Github:
A--B--C (master)--D--E--F--G (feature)
```

Then you pull. First, git fetches (download and update tags):

```
Your Local:
A--B--C (master, origin/master)--D--E (HEAD->feature)--F--G (origin/feature)

Teammate's Local:
A--B--C (master, origin/master)--D--E--F--G (HEAD->feature, origin/feature)

Github:
A--B--C (master)--D--E--F--G (feature)
```

Then git merges. Since there are no new changes on your side, git uses a
technique called "fast forward merge", which is simply like a `git reset` to
move the current branch tag:

```
Your Local:
A--B--C (master, origin/master)--D--E--F--G (HEAD->feature, origin/feature)

Teammate's Local:
A--B--C (master, origin/master)--D--E--F--G (HEAD->feature, origin/feature)

Github:
A--B--C (master)--D--E--F--G (feature)
```


### Normal Merges

What if you made changes before pulling at the same time your teammate made
changes?

```
Your Local:
A--B--C (master, origin/master)--D--E (origin/feature)--H--I (HEAD->feature)

Teammate's Local:
A--B--C (master, origin/master)--D--E (origin/feature)--F--G (HEAD->feature)

Github:
A--B--C (master)--D--E (feature)
```

Your teammate pushes:

```
Your Local:
A--B--C (master, origin/master)--D--E (origin/feature)--H--I (HEAD->feature)

Teammate's Local:
A--B--C (master, origin/master)--D--E (origin/feature)--F--G (HEAD->feature)

Github:
A--B--C (master)--D--E--F--G (feature)
```

You pull. Git fetches:

```
Your Local:
A--B--C (master, origin/master)--D--E--F--G (origin/feature)
                                     \
                                      H--I (HEAD->feature)

Teammate's Local:
A--B--C (master, origin/master)--D--E (origin/feature)--F--G (HEAD->feature)

Github:
A--B--C (master)--D--E--F--G (feature)
```

Then git merges, creating a new commit `J` to represent the merge:

```
Your Local:
A--B--C (master, origin/master)--D--E--F--G (origin/feature)
                                     \     \
                                      H--I--J (HEAD->feature)

Teammate's Local:
A--B--C (master, origin/master)--D--E (origin/feature)--F--G (HEAD->feature)

Github:
A--B--C (master)--D--E--F--G (feature)
```

You can share your changes with `git push`, which will upload data for three
commits and change tags:

```
Your Local:
A--B--C (master, origin/master)--D--E--F--G (origin/feature)
                                     \     \
                                      H--I--J (HEAD->feature)

Teammate's Local:
A--B--C (master, origin/master)--D--E (origin/feature)--F--G (HEAD->feature)

Github:
A--B--C (master--D--E--F--G------
                           \     \
                            H--I--J (feature)
```


### Rebase

If you had configured your branch to rebase instead of merge, git would have
fetched the same way:

```
Your Local:
A--B--C (master, origin/master)--D--E--F--G (origin/feature)
                                     \
                                      H--I (HEAD->feature)

Teammate's Local:
A--B--C (master, origin/master)--D--E (origin/feature)--F--G (HEAD->feature)

Github:
A--B--C (master)--D--E--F--G (feature)
```

And then git would have replayed commits `H` and `I` on top of
`origin/feature`, and no new merge commit would have been created:

```
Your Local:
A--B--C (master, origin/master)--D--E--F--G (origin/feature)--H'--I' (HEAD->feature)
                                     \
                                      H--I

Teammate's Local:
A--B--C (master, origin/master)--D--E (origin/feature)--F--G (HEAD->feature)

Github:
A--B--C (master)--D--E--F--G (feature)
```

We have a change in notation here. Assuming no conflicts, `H'` is the same
patch as commit `H` except that it has a new history behind it.

Rebase is not destructive. The original commits `H` and `I` still exist. We
can do things like `git reset` to `I` to undo the rebase. After 30 days by
default, git will eventually prune the orphaned branch, destroying commits `H`
and `I`. The can be preserved by adding a branch to `I`.

You can share your changes with `git push`, which will upload data for the two
commits on the `feature` branch and change tags:

```
Your Local:
A--B--C (master, origin/master)--D--E--F--G (origin/feature)--H'--I' (HEAD->feature)
                                     \
                                      H--I

Teammate's Local:
A--B--C (master, origin/master)--D--E (origin/feature)--F--G (HEAD->feature)

Github:
A--B--C (master)--D--E--F--G--H'--I' (feature)
```


## Commit Trees with Pure Merge vs Pure Rebase vs Hybrid

With a firm understanding of the basic nature of branches, remotes, merging,
and rebasing, I recommend a hybrid approach to managing commits. The extremes
are more difficult to review and maintain.

Some code reviewers look at the final differences of a pull request from the
base branch. This can be efficient for small numbers of changes, but according
to studies, once we exceed about 400 lines of changes, defect discovery starts
to drop. An alternative approach is to review each shorter commit, but this
requires that the committers were kind enough to use interactive rebase to
author good-looking commits when they were done so that reviewers do not waste
time noting down typos or bugs that were fixed in later commits.

Sometimes when developing, run into a line of code and want to understand why
the original author put that code into place. Comments that focus on answering
"Why" and good commit history can all give context to assist the future
maintainer.

Following is a comparison of the three approaches, where we use `git tlog`
from the alias above to view history.


### Pure Merge

This example is a very shortened excerpt from a real repository that expanded
out to effectively five simultaneous branches multiple times over about eight
pages of logs before converging into a single commit that we might call
current or `master`. In order to capture a reasonably-sized snapshot, this
example has some dangling branches indicating more commits that we will be
ignoring.

In addition to readability of this spaghetti being terrible, when something
goes wrong, it is difficult to pinpoint what branch to revert.

```
*   7d3b3c2358 Author11 Merge branch 'master' of github.com:YourOrganization/SomeRepo
|\
* | 92a3b55158 Author11 Implemented a feature
| * bac99a7990 Author10 Fixed a bug
| *   9f74f70d56 Author10 Merge pull request #0003 from a branch
| |\
| | * 86178581ce Author10 Improved more stuff
| | * 9729e9f2ef Author10 Improved stuff
| * |   f908d6a9c4 Author9 Merge branch 'release'
| |\ \
| * \ \   067d3268fe Author8 Merge pull request #0002 from a branch
| |\ \ \
|/ / / /
| * | | 4be72f0f27 Author8 Improved stuff
| | * | ddb09205d9 Author9 Changed a config
| | | * 8b1f12809f Author10 Implemented another feature
| | | * ea9e975b9c Author10 Implemented a feature
* | | | 7713d7b30f Author7 Incorporate PR feedback
* | | |   da5eb195d0 Author7 Merge pull request #0001 from a branch
|\ \ \ \
| * | | | de08f9c9fd Author11 Add new test
* | | | | 233e3dbb13 Author6 Add config value
| * | | | 52ff34e7ea Author11 Change an existing feature
* | | | | a7fce78296 Author5 minor typo fixes
|/ / / /
* | | / 515a69043c Author4 Remove some stuff
* | | | d5346e4dd0 Author7 Merge pull request #0000 from a branch
| * | | 0ace966960 Author3 Update stuff
* | | | ac34c8260f Author2 Merge and Squash a branch, plus add changes
|/ / /
* | | 79d8db1a2d Author1 Implemented a feature
```


### Pure Rebase

We take the example above and rearrange it to how it would look if the authors
followed a strict religion of rebasing all commits. Although flat and short,
its drawbacks include lack of topic organization and difficulty with
pinpointing which commits to revert if a defect was introduced.

```
* 92a3b55158 Author11 Implemented a feature
* bac99a7990 Author10 Fixed a bug
* 86178581ce Author10 Improved more stuff
* 9729e9f2ef Author10 Improved stuff
* 8b1f12809f Author10 Implemented another feature
* ea9e975b9c Author10 Implemented a feature
* ddb09205d9 Author9 Changed a config
* 4be72f0f27 Author8 Improved stuff
* 0ace966960 Author3 Update stuff
* 7713d7b30f Author7 Incorporate PR feedback
* de08f9c9fd Author11 Add new test
* 52ff34e7ea Author11 Change an existing feature
* 233e3dbb13 Author6 Add config value
* a7fce78296 Author5 minor typo fixes
* 515a69043c Author4 Remove some stuff
* d5346e4dd0 Author7 Implemented feature 3
* ac34c8260f Author2 Implemented feature 2
* 79d8db1a2d Author1 Implemented feature 1
```


### Hybrid

Finally, we look at a hybrid version of the above example. We have not yet
achieved ideal readability because there are typo and review fixes mixed into
things, but we have probably reached a satisfactory shape for easier
maintenance.

I intentionally replace the useless "Merge branch" messages with descriptions
of the introduced feature.

```
* 92a3b55158 Author11 Implemented a feature
* bac99a7990 Author10 Fixed a bug
* 9f74f70d56 Author10 Implemented feature 7
|\
| * 86178581ce Author10 Improved more stuff
| * 9729e9f2ef Author10 Improved stuff
| * 8b1f12809f Author10 Implemented another feature
| * ea9e975b9c Author10 Implemented a feature
|/
* ddb09205d9 Author9 Changed a config
* 067d3268fe Author8 Implemented feature 6
|\
| * 4be72f0f27 Author8 Improved stuff
| * 0ace966960 Author3 Update stuff
|/
* 7713d7b30f Author7 Incorporate PR feedback
* a6a7ecf70e Author11 Implemented feature 5
|\
| * de08f9c9fd Author11 Add new test
| * 52ff34e7ea Author11 Change an existing feature
|/
* da5eb195d0 Author7 Implemented feature 4
|\
| * 233e3dbb13 Author6 Add config value
| * a7fce78296 Author5 minor typo fixes
| * 515a69043c Author4 Remove some stuff
|/
* d5346e4dd0 Author7 Implemented feature 3
* ac34c8260f Author2 Implemented feature 2
* 79d8db1a2d Author1 Implemented feature 1
```


### Visual Comparison of Pure Merge, Pure Rebase, and Hybrid

```
*             *      *
|\            *      *
* |           *      *
| *           *      |\
| *           *      | *
| |\          *      | *
| | *         *      | *
| | *         *      | *
| * |         *      |/
| |\ \        *      *
| * \ \       *      *
| |\ \ \      *      |\
|/ / / /      *      | *
| * | |       *      | *
| | * |       *      |/
| | | *       *      *
| | | *       *      *
* | | |       *      |\
* | | |              | *
|\ \ \ \             | *
| * | | |            |/
* | | | |            *
| * | | |            |\
* | | | |            | *
|/ / / /             | *
* | | |              | *
* | | |              |/
| * | |              *
* | | |              *
|/ / /               *
* / /
```

## Resources

* https://learngitbranching.js.org/?NODEMO -- freeform play
* https://learngitbranching.js.org/ -- guided play
