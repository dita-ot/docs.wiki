Checklist of steps to follow when preparing a new release of the DITA-OT documentation.

## High-Level Process

1.  Finalize docs content.
2.  Use [Git Flow][1] to finish the release branch in the `docs` repo:

         git flow release finish RELEASE

    This performs the following steps automatically:

    - merges the release branch back to `master`
    - tags the merge commit on the `master` branch
    - merges the release tag into `develop`

3.  Update the `docsrc` submodule pointer in the main `dita-ot` repo.
4.  Use Git Flow to finish the release branch in the main `dita-ot` repo:

        git flow release finish RELEASE

5.  Edit release on <https://github.com/dita-ot/dita-ot/releases>.

    ```markdown
    For _Release Notes_, see [dita-ot.org/3.5/release-notes/#v3.5.1](https://www.dita-ot.org/3.5/release-notes/#v3.5.1).
    ```

6.  Update project website (see [Release preparation][2] in the project website wiki).
7.  Publish artifacts to [Sonatype][3].

## Docs Release Process

1.  Update _Release Notes_ based on the list of resolved issues in the release milestone.
2.  Increment (verify/update) version numbers in `key-definitions.ditamap`  
    (compare w/ [version][4] setting in dita-ot `build.gradle`):
    - `version` &
    - `release` keys
3.  Update the list of contributors for the target release based on `git-extras` output from `dita-ot` repo:

    <!-- https://github.com/tj/git-extras/blob/master/Commands.md#git-summary -->

        git summary 3.3..

4.  Run the docs build via the Gradle wrapper to generate/update the messages & parameters topics, HTML & PDF output:

        ./gradlew

5.  Run the `site` build task in the docs repo, output to `dita-ot.github.io/dev`.

        ./gradlew site -PoutputDir=~/dita-ot.github.io/dev

    _(For more information, see [Building site output][5] in the project website README.)_

## Post-Release Tasks

1.  Close [release milestone][6] and related [project][7].
2.  Move any remaining unresolved issues to new milestone/project.
3.  Remove remote release branch.
4.  Update [`.travis.yml`][8] to use the new DITA-OT version for CI builds.
5.  Update [Wikipedia page][9] with latest release info _(at least for major releases)_
6.  Update the `dita-ot` [Homebrew formula][10] and [open a pull request][11] in `homebrew-core`.
7.  Add release date to _Release Notes_ on `develop` branch.

[1]: https://github.com/petervanderdoes/gitflow-avh
[2]: https://github.com/dita-ot/dita-ot.github.io/wiki/Release-preparation
[3]: http://central.sonatype.org/pages/releasing-the-deployment.html
[4]: https://github.com/dita-ot/dita-ot/blob/develop/build.gradle#L17
[5]: https://github.com/dita-ot/dita-ot.github.io/blob/master/README.md#building-site-output
[6]: https://github.com/dita-ot/docs/milestones
[7]: https://github.com/dita-ot/docs/projects
[8]: https://github.com/dita-ot/docs/blob/develop/.travis.yml
[9]: https://en.wikipedia.org/wiki/DITA_Open_Toolkit
[10]: https://formulae.brew.sh/formula/dita-ot
[11]: https://docs.brew.sh/How-To-Open-a-Homebrew-Pull-Request
