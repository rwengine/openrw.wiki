# How to Contribute
If you would like to contribute to OpenRW, there are a few ways to help out.

Please drop into the IRC channel #openrw on chat.freenode.net to discuss any questions about contributing.

# Contributing as a User

> this belongs on some "user guide" page rather than here.

## Get help & support
If you need help running openrw please check the subreddit [r/openrw](https://reddit.com/r/openrw) or the IRC channel #openrw on chat.freenode.net. Do not post support issues on GitHub as they will be closed.

## Reporting issues
If you would like to report an issues with OpenRW, please check the [issues](https://github.com/rwengine/openrw/issues) page first to make sure it has not already been reported. You may be able to provide extra information on an already reported issues.

# Contributing without writing code

## Document behaviour
Some of the complex behaviour is not known. If you would like to help others make implementing OpenRW easier and more correct, please check out the issues tagged with [behaviour](https://github.com/rwengine/openrw/labels/behaviour). These issues document what behaviours need investigate to improve the implementation of OpenRW.

# Contributing as a developer

There are many open issues for [bugs](https://github.com/rwengine/openrw/labels/bug), [enhancements](https://github.com/rwengine/openrw/labels/enhancement) and others. Tackling these tasks help get OpenRW closer to the goal of a 1.0 release.

## Check the tasks

We also keep [a list of tasks](https://github.com/rwengine/openrw/wiki/Tasks) to avoid having too many opened issues at once.

# Submitting pull requests
If you are submitting a pull request for OpenRW:

1. Include a reference to any issue the pull request is intended to address.
2. Keep unrelated changes in separate pull requests so they can be accepted individually.
3. If you aren't ready to merge your changes but are looking for feedback, include "[not ready]" in the title.
4. Changes in behaviour should be shown to match the behaviour in the original game, if applicable.
5. Ensure that the test suite still passes after your change, updating tests if required.

# Guidelines
These guidelines cover the types of changes that are likely to be accept and how to get those changes accepted.

## What will be accepted
* Changes that increase compatibility with the game data.
* Changes that fix incorrect behaviour.
* Fixes for technical issues, such as wide-screen or UHD resolution support.
* Feature enhancements, such as improved support for different input schemes.

## What will not be accepted
* Changes where the ownership of the code is in question.
* Changes to support non-GTA titles.

# Evaluating pull requests

Pull requests should be reviewed by as many people as possible for merging.
Ideally at least two active contributors should review the changes before it is
accepted, including the person who will accept the pull request.

If you have reviewed a pull request and think it should be accepted, comment with "+1" and leave any notes about the change you may have.

New code introduced by a change must follow the [coding conventions](https://github.com/rwengine/openrw/wiki/Coding-Conventions) to ensure new code is consistent.

Changes that are likely to cause problems on different platforms, such as including a new system header or adding a dependency should be reviewed on at least Linux, macOS and Windows to ensure that OpenRW continues to work on supported platforms.
