ScrollStats uses [`hatch-vcs`](https://pypi.org/project/hatch-vcs/) to determine the project version with git tags. This means that the latest tag that follows the [semantic versioning](https://semver.org/) pattern is the latest version of ScrollStats.

Releases of new versions of ScrollStats reference these tags.

## New Release Process
1. LOCAL: Make edits in a feature branch

2. LOCAL: Test/correct edits
```
$ nox  # this lints and tests the code; run `nox -l` to see options
```

3. LOCAL: Tag your last commit
```
$ git tag -a <version_number> -m <tag message>
```

4. LOCAL: Build distribution files
 - building triggers `hatch_vcs` to set the version in `src/scrollstats/_version.py` (not tracked in git)
```
$ nox -s build
```

5. LOCAL: Build api docs 
```
$ nox -s build_api_docs
```

6. LOCAL: Build full docs
 - this must be ran after `build_api_docs`
 - `nox -s build_api_docs` only creates `.rst` files for the api in `docs/api`(not tracked in git); `nox -s docs` builds the html for everything in [docs](https://github.com/tamu-edu/scrollstats/tree/main/docs)
```
$ nox -s docs
```

7. LOCAL: Verify latest tag/version is correct in docs

8. LOCAL: Push changes to origin/<feature_branch>
 - do not push your local version tag, it will not be used in the final release
 - GitHub will create a new commit when the changes are merged ([even when rebased](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges#rebase-and-merge-your-commits)), so your tag will not correspond to the latest commit and the version, so the docs will not use the correct version number
```
$ git push origin
```

9. GITHUB: Create pull request for these edits
 - verify all actions complete successfully
 - the second half of [cd.yml](https://github.com/tamu-edu/scrollstats/blob/main/.github/workflows/cd.yml) will be skipped because this is not an official release yet

10. GITHUB: Complete pull request (rebase and merge preferred)

11. LOCAL: checkout main and pull the latest changes you just made
```
$ git checkout main
$ git pull
```

12. LOCAL: tag the latest commit with the new release version
```
$ git tag -a <version_number> -m "short message"
```

13. LOCAL: push this tag to GitHub 
```
$ git push origin <version_number>
```
 - this will NOT create a new commit, it will only push the tag
 - check readthedocs.org; the [latest](https://scrollstats.readthedocs.io/en/latest/) and [stable](https://scrollstats.readthedocs.io/en/stable/) versions should both have the correct version number

14. GITHUB: [Create a new release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) using the GitHub UI referencing the tag
 - title: <version_number>
 - body: use [automatically generated release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes#creating-automatically-generated-release-notes-for-a-new-release) and add additional info if desired

15. PYPI: Once the release is created, [cd.yml](https://github.com/tamu-edu/scrollstats/blob/main/.github/workflows/cd.yml) should execute fully and push the new version to [pypi](https://pypi.org/search/?q=scrollstats)

16. CONDA-FORGE: [conda-forge](https://github.com/conda-forge/scrollstats-feedstock) will then automatically detect the new version on pypi after a couple hours and generate a PR to update the recipe; merge this PR
 - once merged, the conda-forge CI will build the new version (~6hr cycle) and make it installable
 - if the dependencies changed in the new version, you will have to [update the recipe](https://github.com/tamu-edu/scrollstats/wiki/Updating-ScrollStats-on-conda%E2%80%90forge) manually on the feedstock repo
