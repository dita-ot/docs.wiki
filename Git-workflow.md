[![Git cartoon by xkcd – http://xkcd.com/1597/][image-1]][1]

## Learning Git — Tutorials & Tools

There is a broad range of resources available online for learning Git and desktop applications that make it easy to work with Git without memorizing command-line syntax.

### Books

The [Pro Git][8] book was one of the first, yet it's been continually updated over the years and is still available to read for free.

### Tutorials

[Try Git][9] is a playful 15-minute online tutorial that gets you up & running quickly with an illustrated step-by-step guide that shows your how to use the basic Git commands on a sample project — all in your browser window.

For more detail, Atlassian provides a series of tutorials on version control. These are particularly helpful:

* [Syncing][10] — explains how Git's collaboration model differs from Subversion and introduces the commands used to synchronize changes between repositories and share branches with others
* [Gitflow Workflow][11] — explains how branches are used in the Git Flow branching strategy as used in the DITA-OT project
* [Forking Workfloow][12] — walks through the process of sharing changes between private local repositories and the “central” codebase on GitHub. 

GitHub's own training staff provides a series of online courses, including:

* [https://training.github.com/classes/][13]
* [GitHub for Developers][14]

    > GitHub for Developers is designed for command-line users who are new to Git and GitHub. This course will help you master the basics of both, from performing essential Git operations to dealing with merge conflicts in Pull Requests. 

### Desktop Applications

If you're still new to Git, or are not entirely comfortable with the command line, you may find it easier to use a desktop application to manage changes.

[GitHub Desktop][15] is one of the simplest _(and prettiest)_ graphical interfaces for Git. This free client by the makers of GitHub visualizes file changes and allows you to view project history, compose commits, create branches, sync changes with remote repositories and send pull requests without having to use Git on the command line.

Another highly recommended free client is [SourceTree][16] by Atlassian. It supports all of the basic Git operations like GitHub Desktop, but also provides access to more advanced Git features like interactive rebase and dialog-based support for the Git Flow branching strategy. Even many Git pros rely on SourceTree for convenient one-click access to operations that would require several steps on the command line.

_(Both are available for free for both Mac OS X and Windows.)_

## Writing good commit messages

We care about good commit messages. As the docs document the toolkit, our commit messages serve to document our changes to the docs.

Like the subject line of an email, the first line of your commit message should concisely explain the changes in the commit so anyone reviewing code later knows what to expect.

> Commit messages are a valuable form of documentation, and they’re nearly as important as the actual code we write: future engineers on your project will refer to them as part of the debugging process to try to figure out what changed, when, and why. If you didn’t do a good job in writing a commit message, you’re making life much harder for the developers on your team, including yourself.

— [Chris Dzombak][2]

### Conventions

We appreciate commit messages that stick to the following well-established conventions as outlined in the article below: 

> 1. Separate subject from body with a blank line
> 2. Limit the subject line to 50 characters
> 3. Capitalize the subject line
> 4. Do not end the subject line with a period
> 5. Use the imperative mood in the subject line
> 6. Wrap the body at 72 characters
> 7. Use the body to explain what and why vs. how

For details on the rationale behind these conventions, see “[How to Write a Git Commit Message][3].”

[![Git cartoon by xkcd – http://xkcd.com/1296/][image-2]][4]

## Branching out and going with the flow

The DITA-OT project uses the [Git Flow][5] branching strategy. 

In this model, change requests are tracked in feature branches that are created by branching off of the main development baseline in the `develop` branch. This makes it easier to keep track of related changes and merge them back into the development stream later. To find out more about how this works, see the [Gitflow Workflow][6] tutorial.

To send a pull request, create a feature branch in your fork with a name like `feature/my-changes`, make your changes on that branch in your fork and issue the pull request from there. 

For more information, see [Contributing to Open Source on GitHub][7].

<!-- PRs as conversation -->


[1]:	http://xkcd.com/1597/
[2]:	https://www.dzombak.com/blog/2015/10/Writing-good-commit-messages.html
[3]:	http://chris.beams.io/posts/git-commit/
[4]:	http://xkcd.com/1296/
[5]:	http://nvie.com/posts/a-successful-git-branching-model/
[6]:	https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
[7]:	https://guides.github.com/activities/contributing-to-open-source/
[8]:	http://git-scm.com/book/en/v2
[9]:	https://try.github.io/
[10]:	https://www.atlassian.com/git/tutorials/syncing
[11]:	https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
[12]:	https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow
[13]:	https://training.github.com/classes/
[14]:	https://github.com/blog/2083-start-learning-git-and-github-today-with-self-paced-training
[15]:	https://desktop.github.com/
[16]:	https://www.sourcetreeapp.com/

[image-1]:	http://imgs.xkcd.com/comics/git.png "If that doesn't fix it, git.txt contains the phone number of a friend of mine who understands git. Just wait through a few minutes of 'It's really pretty simple, just think of branches as...' and eventually you'll learn the commands that will fix everything."
[image-2]:	http://imgs.xkcd.com/comics/git_commit.png "Git commit "