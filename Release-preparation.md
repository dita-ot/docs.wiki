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
    For _Release Notes_, see [dita-ot.org/3.7/release-notes/#v3.7](https://www.dita-ot.org/3.7/release-notes/#v3.7).
    ```

6.  Update project website (see [Release preparation][2] in the project website wiki).
7.  Publish artifacts to [Sonatype][3].

## Docs Release Process

1.  Update _Release Notes_ based on the list of resolved issues in the release milestone.
2.  Increment (verify/update) version numbers in `key-definitions.ditamap`  
    (compare w/ [version][4] setting in dita-ot `build.gradle`):
    - `version` &
    - `release` keys
    - version number in [`samples/docker/Dockerfile`][5]
3.  Update the list of contributors for the target release based on `git-extras` output from `dita-ot` repo:

    <!-- https://github.com/tj/git-extras/blob/master/Commands.md#git-summary -->

        git summary 3.7..

4.  Run the docs build via the Gradle wrapper to generate/update the messages & parameters topics, HTML & PDF output:

        ./gradlew

5.  Run the `site` build task in the docs repo, output to `dita-ot-website/dev`.

        ./gradlew site -PoutputDir=~/dita-ot-website/dev

    _(For more information, see [Building site output][6] in the project website README.)_

## Post-Release Tasks

1.  Close [release milestone][7] and related [project][8].
2.  Move any remaining unresolved issues to new milestone/project.
3.  Remove remote release branch.\
    ⚠️ _This will close any remaining PRs that target the branch — consider rebasing on `develop`._
4.  Update [Wikipedia page][9] with latest release info _(at least for major releases)_
5.  Add release date to _Release Notes_ on `develop` branch.
6.  ~~Manually run the [GitHub Action][10] to update the `dita-ot` [Homebrew formula][11] and [open a pull request][12] in `homebrew-core`.~~

    ![](images/dita-ot-bump-homebrew-formula-action.png)

7.  ~~Manually run the [GitHub Action][13] to generate the website release PR.~~

    ![](images/dita-ot-docs-actions-workflows-release.png)

8.  ~~Increment the Docker image version in the GitHub Action~~:
    - [dita-ot-action/Dockerfile][14]

    > **Note**
    >
    > These steps should now be performed automatically via GitHub Actions

9.  Announce the new release via [GitHub Discussions][15].

[1]: https://github.com/petervanderdoes/gitflow-avh
[2]: https://github.com/dita-ot/website/wiki/Release-preparation
[3]: http://central.sonatype.org/pages/releasing-the-deployment.html
[4]: https://github.com/dita-ot/dita-ot/blob/develop/build.gradle#L17
[5]: https://github.com/dita-ot/docs/blob/develop/samples/docker/Dockerfile#L2
[6]: https://github.com/dita-ot/website/blob/master/README.md#building-documentation-output
[7]: https://github.com/dita-ot/docs/milestones
[8]: https://github.com/dita-ot/docs/projects
[9]: https://en.wikipedia.org/wiki/DITA_Open_Toolkit
[10]: https://github.com/dita-ot/dita-ot/actions/workflows/bump-homebrew-formula.yml
[11]: https://formulae.brew.sh/formula/dita-ot
[12]: https://github.com/Homebrew/homebrew-core/pulls?q=is%3Apr+dita-ot+is%3Aopen
[13]: https://github.com/dita-ot/docs/actions/workflows/release.yml
[14]: https://github.com/dita-ot/dita-ot-action/blob/master/Dockerfile#L6
[15]: https://github.com/orgs/dita-ot/discussions/categories/announcements
