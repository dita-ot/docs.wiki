# Release preparation for DITA-OT docs

Checklist of steps to follow when preparing a new release of the DITA-OT documentation.

## High-Level Process

1. Finalize docs content
2. Use Git Flow to finish release branch in `docs` repo:
    * merge release branch back to `develop` & `master`
    * tag `docs` repo
3. Update `docsrc` submodule pointer in main repo
4. Use Git Flow to finish release branch in main `dita-ot` repo:
    * merge release branch back to `develop` & `master`
    * tag `dita-ot` repo
5. **Draft a new release** on https://github.com/dita-ot/docs/releases/new

> For complete _Release Notes_, see [www.dita-ot.org/2.2/release-notes/](http://www.dita-ot.org/2.2/release-notes/).

## Docs Release Process

1. Update release notes based on list of resolved issues in release milestone
2. Increment (verify/update) version numbers in `key-definitions.ditamap`  
   (compare w/ version setting in dita-ot `build.gradle`):
    * `version` &
    * `release` keys 
3. Update list of contributors for target release based on `git-extras` output from `dita-ot` repo:
   <!-- https://github.com/tj/git-extras/blob/master/Commands.md#git-summary -->

        git summary 2.1..

4. Run `docs` build to generate messages & parameters topics, HTML & PDF output:

        ant

5. Run `site` build in docs repo, output to `dita-ot.github.io/dev`.

## Project Website: `dita-ot.github.io` 

1. Copy `dev` folder to `X.y` folder for new release version
2. Increment version numbers in configuration file `_config.yml`
    * {{site.release}} → 2.2
    * {{site.version}} → 2.2.0
3. Verify download links in `download.html` against GitHub tag/release URLs. 
    For 2-digit (non-maintenance) release tags, change: 
    {{site.version}} → {{site.release}}.
4. Add link to previous maintenance release in `download.html`.
5. Link to latest release in Documentation menu in `base.html`.
