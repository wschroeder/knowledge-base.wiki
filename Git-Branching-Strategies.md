# Branching Strategies

Here are a few branching strategies your team may incorporate:

* Agile (recommended)
* Gitflow
* Continuous Integration


## Agile

In an agile branching strategy, the idea is to accept branches of work as
inevitable but to keep them short. There is no concept of a Release branch
because pairs of engineers on the team are able release often instead of on a
schedule. Hotfixes are just additional feature branches or commits since a
high functioning team is able to release multiple times in an hour. Releases
are equivalent to providing the code for other developers quickly, and merge
conflicts may be resolved earlier and in smaller form than with long-running
branches.

This strategy looks like the Hybrid commit tree approach above:

```
*--*--*---------*------*--*------*  master = release
       \       / \    /    \    /
        *--*--*   *--*      *--*    feature branches
```


You can have features branching off features, too:

```
*--*--*-------------*------*--*------*  master = release
       \           / \    /    \    /
        *------*--*   *--*      *--*    feature branches
         \    /
          *--*                          subfeature branches
```


This strategy can be modified with temporary branches and tags in order to
incorporate hotfix releases if the team is unable to release quickly. For
example, if we have this situation:

```
A--B--C--D    new features 1 and 2 not released but on master
   |\
   | E--F     new feature 3 not ready
    \
     G--H     new feature 4 not ready
```

Commit B represents our last release. We need to make a hotfix, so we branch
it off B:

```
A--B--C--D
   |\
   | E--F
   |\
   | G--H
    \
     I--J--K    hotfix made of three commits
```

Build a release off the branch of commit K, and tag K as a hotfix release
according to your team's tagging standard:

```
git tag hotfix-2020-04-13 K
```

Then rebase K on top of D and merge:

```
A--B--C--D-----------L    master has the hotfix
   |\     \         /
   | E--F  I'--J'--K'
   |\
   | G--H
    \
     I--J--K              tagged hotfix made of three commits
```


## Gitflow

Gitflow is a strategy used by teams that plan features for specific releases.
As always, complexity rises when the CI/CD system is slow. In this strategy,
engineers maintain several kinds of branches:

* master -- commits are version-tagged merges of hotfixes and releases
* develop -- commits are merges of features, hotfixes, and releases and
  represent work towards the next immediate release
* release-X -- branches from develop and includes bugfixes discovered during
  the staging and release process; these should be merged back in develop
* feature -- freeform branches that need to be in sync with develop and only
  merged into develop when approved for the next release

Visit https://jeffkreeftmeijer.com/git-flow/ for more information.

![GitFlow at a Glance](https://jeffkreeftmeijer.com/git-flow/git-flow.png)


## Continuous Integration

As a branching strategy, this is an extreme approach that stresses the
avoidance of conflicts by requiring engineers to commit to `master` often and
avoid using feature branches. Features that are not ready or are undesirable
are hidden behind feature toggles. This approach can be useful for a small
team and requires a fast testing and release process in order to deploy often.
If breaking changes or bugs are introduced, the entire team halts current work
and pitches in to resolve the conflict or breakage; this should be easy since
everyone knowledgeable about the situation is present and the commits are
small.

Visit https://www.martinfowler.com/articles/continuousIntegration.html for
more information about this approach. Note, however, that this approach was
promoted for and most useful if you are using older source code control
systems, such as SVN, CVS, or Perforce, which had little or no features for
managing commits.

While this strategy is not as useful for git, the core takeaway is that
features and deployments should be quick. The latest changes should be quickly
available for other engineers on the team to use, test, and manage conflicts.
