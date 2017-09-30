This page describes our Git and GitHub policy. For the most part this follows what is known as "Git Flow", described [here](http://nvie.com/posts/a-successful-git-branching-model/).

Here's how it works:
1. `master` is the main branch. All code on `master` MUST compile AND pass tests. `master` may not be pushed to directly or have its history rewritten. All progress on this branch is merged in from `develop`.
2. `develop` is the "latest" branch. All code on `develop` SHOULD compile and MAY pass tests. It cannot be pushed to directly by most members, but core developers/lead programmers may do so occasionally. Branches are merged here first.
3. Feature branches
    - Feature branches are named as follows: `feature/<the-feature-you-are-adding>`. Examples from our previous project: `feature/DOCUMENT-EVERYTHING`, `feature/lidar`, etc.
    - Feature branches are usually worked on by one or two developers. There's not many guidelines for them other than that.
    - When a feature branch is complete, propose it as a **PR** on GitHub. See [this](https://help.github.com/articles/about-pull-requests/) for more information.
4. PRs
    - Pull Requests MUST be proposed against `develop` or other branches, not `master`.
    - One core developer MUST approve the PR before it is merged, if the target is `develop`.