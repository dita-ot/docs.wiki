Checklist of steps to follow when preparing a new release of the DITA-OT documentation.

## High-Level Process

1.  Finalize docs content.
2.  Use Git Flow to finish the release branch in the `docs` repo:

         git flow release finish RELEASE

    This performs the following steps automatically:

    - merges the release branch back to `develop` & `master`
    - tags the merge commit on the `master` branch

3.  Update the `docsrc` submodule pointer in the main `dita-ot` repo.
4.  Use Git Flow to finish the release branch in the main `dita-ot` repo:

        git flow release finish RELEASE

5.  Edit release on https://github.com/dita-ot/dita-ot/releases

    ```
    For complete _Release Notes_, see [www.dita-ot.org/<rel>/release-notes](http://www.dita-ot.org/<rel>/release-notes/).
    ```

6.  Update project website (see [Release preparation][2] in the project website wiki).
7.  Publish to artifacts to [Sonatype][8]

## Docs Release Process

1.  Update _Release Notes_ based on the list of resolved issues in the release milestone.
2.  Increment (verify/update) version numbers in `key-definitions.ditamap`  
    (compare w/ [version][3] setting in dita-ot `build.gradle`):
    - `version` &
    - `release` keys
3.  Update the list of contributors for the target release based on `git-extras` output from `dita-ot` repo:

    <!-- https://github.com/tj/git-extras/blob/master/Commands.md#git-summary -->

         git summary 2.2..

4.  Run the `docs` build via the Gradle wrapper to generate/update the messages & parameters topics, HTML & PDF output:

        ./gradlew

5.  Run the `site.gradle` build in the docs repo, output to `dita-ot.github.io/dev`.
    _(For more information, see [building site output][4] in the project website wiki.)_

## Post-Release Tasks

1.  Close [release milestone][5] and related [project][9].
2.  Move any remaining unresolved issues to new milestone/project.
3.  Remove remote release branch.
4.  Update [`.travis.yml`][6] to use the new DITA-OT version for CI builds.
5.  Update [Wikipedia page][7] with latest release info _(at least for major releases)_

[1]: http://www.dita-ot.org/2.3/release-notes/
[2]: https://github.com/dita-ot/dita-ot.github.io/wiki/Release-preparation
[3]: https://github.com/dita-ot/dita-ot/blob/develop/build.gradle#L12
[4]: https://github.com/dita-ot/dita-ot.github.io/wiki/Building-site-output
[5]: https://github.com/dita-ot/docs/milestones
[6]: https://github.com/dita-ot/docs/blob/develop/.travis.yml
[7]: https://en.wikipedia.org/wiki/DITA_Open_Toolkit
[8]: http://central.sonatype.org/pages/releasing-the-deployment.html
[9]: https://github.com/dita-ot/docs/projects
