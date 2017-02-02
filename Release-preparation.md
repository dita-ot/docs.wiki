Checklist of steps to follow when preparing a new release of the DITA-OT documentation.

## High-Level Process

1. Finalize docs content.
2. Use Git Flow to finish the release branch in the `docs` repo:

        git flow release finish RELEASE

   This performs the following steps automatically:

    * merges the release branch back to `develop` & `master`
    * tags the merge commit on the `master` branch

3. Update the `docsrc` submodule pointer in the main `dita-ot` repo.
4. Use Git Flow to finish the release branch in the main `dita-ot` repo:

        git flow release finish RELEASE

5. **Draft a new release** on https://github.com/dita-ot/dita-ot/releases/new

    > For complete _Release Notes_, see [www.dita-ot.org/2.3/release-notes](http://www.dita-ot.org/2.3/release-notes/).

6. Upload binary release package: `dita-ot.*.zip`.

## Docs Release Process

1. Update _Release Notes_ based on the list of resolved issues in the release milestone.
2. Increment (verify/update) version numbers in `key-definitions.ditamap`  
   (compare w/ [version](https://github.com/dita-ot/dita-ot/blob/develop/build.gradle#L12) setting in dita-ot `build.gradle`):
    * `version` &
    * `release` keys 
3. Update list of contributors for target release based on `git-extras` output from `dita-ot` repo:
   <!-- https://github.com/tj/git-extras/blob/master/Commands.md#git-summary -->

        git summary 2.2..

4. Run `docs` build to generate messages & parameters topics, HTML & PDF output:

        gradle

5. Run `site.gradle` build in docs repo, output to `dita-ot.github.io/dev`.
   _(For more information, see [building site output](https://github.com/dita-ot/dita-ot.github.io/wiki/Building-site-output) in the project website wiki.)_

## Post-Release Tasks

1. Update [`.travis.yml`](https://github.com/dita-ot/docs/blob/develop/.travis.yml) to use the new DITA-OT version for CI builds.
