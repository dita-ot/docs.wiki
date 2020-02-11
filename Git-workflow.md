## Contents

<!-- *MarkdownTOC autolink="true" bracket="round" levels="2,3,4" -->

- [Learning Git — Tutorials & Tools](#learning-gittutorials--tools)
  - [Books](#books)
  - [Tutorials](#tutorials)
  - [Desktop Applications](#desktop-applications)
    - [GitHub Desktop](#github-desktop)
    - [SourceTree](#sourcetree)
    - [Fork](#fork)
- [Working with branches: Git Flow](#working-with-branches-git-flow)
- [Best practices](#best-practices)
  - [Test before committing](#test-before-committing)
  - [Commit related changes](#commit-related-changes)
  - [Commit often](#commit-often)
  - [Writing good commit messages](#writing-good-commit-messages)
    - [Conventions](#conventions)
- [What to do when things go wrong](#what-to-do-when-things-go-wrong)

<!-- /MarkdownTOC -->

[![Git cartoon by xkcd – http://xkcd.com/1597/][image-1]][1]

## Learning Git — Tutorials & Tools

There is a broad range of resources available online for learning Git and desktop applications that make it easy to work with Git without memorizing command-line syntax.

### Books

The [Pro Git][2] book was one of the first, yet it’s been continually updated over the years and is still available to read for free.

### Tutorials

[Try Git][3] is a playful 15-minute online tutorial that gets you up & running quickly with an illustrated step-by-step guide that shows your how to use the basic Git commands on a sample project — all in your browser window.

For more detail, Atlassian provides a series of tutorials on version control. These are particularly helpful:

- [Syncing][4] — explains how Git’s collaboration model differs from Subversion and introduces the commands used to synchronize changes between repositories and share branches with others
- [Gitflow Workflow][5] — explains how branches are used in the Git Flow branching strategy as used in the DITA-OT project
- [Forking Workflow][6] — walks through the process of sharing changes between private local repositories and the “central” codebase on GitHub.

### Desktop Applications

If you’re still new to Git, or are not entirely comfortable with the command line, you may find it easier to use a desktop application to manage changes.

_(All of the following are available for free for both macOS and Windows.)_

#### GitHub Desktop

[GitHub Desktop][7] is one of the simplest _(and prettiest)_ graphical interfaces for Git. This free client by the makers of GitHub visualizes file changes and allows you to view project history, compose commits, create branches, sync changes with remote repositories and send pull requests without having to use Git on the command line.

#### SourceTree

Another highly recommended free client is [SourceTree][8] by Atlassian. It supports all of the basic Git operations like GitHub Desktop, but also provides access to more advanced Git features like interactive rebase and dialog-based support for the [Git Flow][9] branching strategy. Even many Git pros rely on SourceTree for convenient one-click access to operations that would require several steps on the command line.

**Note:** Recent versions require a (free) Atlassian account and lots of memory.

#### Fork

Billed as “a fast and friendly git client for Mac and Windows”, [Fork][10] has emerged as a viable replacement for SourceTree. Originally Mac-only, but now available for Windows too, with good Git Flow support, interactive rebasing options, and visual merge conflict resolution.

## Working with branches: Git Flow

The DITA-OT project uses the [Git Flow][9] branching strategy.

In this model, change requests are tracked in feature branches that are created by branching off of the main development baseline in the `develop` branch. This makes it easier to keep track of related changes and merge them back into the development stream later. To find out more about how this works, see the [Gitflow Workflow][11] tutorial.

To send a pull request, create a feature branch in your fork with a name like `feature/my-changes`, make your changes on that branch in your fork and issue the pull request from there.

For more information, see [Contributing to Open Source on GitHub][12].

## Best practices

Follow these guidelines to ensure your contribution meets our expectations and increase the chances that your changes will be included.

### Test before committing

Before committing, [run the docs Gradle build][18] to ensure your changes build without errors.

### Commit related changes

A commit should be a wrapper for related changes, with a subject line that says what’s inside. If you fix two different bugs, create two separate commits.

Small commits make it easier for others to understand the changes and roll them back if something doesn’t work. This approach also helps to prevent conflicts, as smaller, more granular changes are less likely to cause trouble when merging your work back into the main development stream.

Git’s [staging area][13] allows you to select which files to commit — or even which lines in a file — so you can craft individual commits for each related change, even if you have made many other changes.

### Commit often

Committing often ensures your commits remain small and include only related changes. This also help you to share your code more frequently with others and increases the chances of your changes being approved.

If you work on epic changes in isolation and then submit a huge commit with all your changes at once, maintainers may find it difficult to understand the changes you’re proposing, and they may conflict with changes made by others in the meantime.

### Writing good commit messages

We care about good commit messages. As the docs document the toolkit, our commit messages serve to document our changes to the docs.

Like the subject line of an email, the first line of your commit message should concisely explain the changes in the commit so anyone reviewing code later knows what to expect.

> Commit messages are a valuable form of documentation, and they’re nearly as important as the actual code we write: future engineers on your project will refer to them as part of the debugging process to try to figure out what changed, when, and why. If you didn’t do a good job in writing a commit message, you’re making life much harder for the developers on your team, including yourself.

— [Chris Dzombak][14]

#### Conventions

We appreciate commit messages that stick to the following well-established conventions as outlined in the article below:

> 1. Separate subject from body with a blank line
> 2. Limit the subject line to 50 characters
> 3. Capitalize the subject line
> 4. Do not end the subject line with a period
> 5. Use the imperative mood in the subject line
> 6. Wrap the body at 72 characters
> 7. Use the body to explain what and why vs. how

For details on the rationale behind these conventions, see “[How to Write a Git Commit Message][15].”

[![Git cartoon by xkcd – http://xkcd.com/1296/][image-2]][16]

<!-- PRs as conversation -->

## What to do when things go wrong

For instructions on how to recover from common errors, see [Git flight rules][17].

[1]: http://xkcd.com/1597/
[2]: http://git-scm.com/book/en/v2
[3]: https://try.github.io/
[4]: https://www.atlassian.com/git/tutorials/syncing
[5]: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
[6]: https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow
[7]: https://desktop.github.com/
[8]: https://www.sourcetreeapp.com/
[9]: http://nvie.com/posts/a-successful-git-branching-model/
[10]: https://fork.dev
[11]: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
[12]: https://guides.github.com/activities/contributing-to-open-source/
[13]: https://git-scm.com/about/staging-area
[14]: https://www.dzombak.com/blog/2015/10/Writing-good-commit-messages.html
[15]: http://chris.beams.io/posts/git-commit/
[16]: http://xkcd.com/1296/
[17]: https://github.com/k88hudson/git-flight-rules
[18]: https://github.com/dita-ot/docs#building-the-documentation-output

[image-1]: http://imgs.xkcd.com/comics/git.png "If that doesn’t fix it, git.txt contains the phone number of a friend of mine who understands git. Just wait through a few minutes of ‘It’s really pretty simple, just think of branches as...’ and eventually you’ll learn the commands that will fix everything."
[image-2]: http://imgs.xkcd.com/comics/git_commit.png "Git commit"
