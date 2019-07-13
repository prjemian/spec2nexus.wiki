# Release Procedure #

Describes how to make a new release of **spec2nexus**.

## Preparatory Steps

Start planning long before the time to make a new release.
These preparatory steps will be useful in automatically creating a set of
release notes ([[example||releasenotes__2017-07-bugfixes]]).

1. create a GitHub [milestone](https://help.github.com/articles/tracking-the-progress-of-your-work-with-milestones/) for the new release
   - start here: https://github.com/prjemian/spec2nexus/milestones
   - assign (estimate) a date this is expected to be complete
2. create issues and [assign them to the milestone](https://help.github.com/articles/associating-milestones-with-issues-and-pull-requests/)
   - this cross-reference is needed to build the release notes
2. commit work referencing the issues by number in the commit message, such as `#175 resolve ambiguity`
   - this cross-reference is needed to build the release notes
2. create pull requests, assign them to the milestone
   - this cross-reference is needed to build the release notes
2. create tags for any new or modified files, assign them to the milestone
   - this cross-reference is needed to build the release notes

## Release Steps

1. resolve pull requests for milestone
   - or merge, close, or reassign to different milestone(s)
2. resolve issues for milestone
   - close or reassign to different milestone(s)
2. verify that all [unit tests are successful](https://travis-ci.org/prjemian/spec2nexus) in all configurations tested
2. update the file `CHANGES.rst`
2. Commit the changes into the repository and note the GitHub commit code (SHA)
2. Create a tag from that commit using the chosen version string (such as `2017-07`)
2. Create a release from that tag using the same version string (such as `2017-07`)
2. generate new wiki page for the release notes
   - use `create_release_notes.py` script
   - example: `python ./create_release_notes.py 2017.711.0 "2017-09 release" | tee release.txt`
   - reference new release notes on master [[Release Notes|Release-Notes]] page: (newest release first)
2. build wheel and push to PyPI, build for conda (no-arch) and push
   - All this with the `publish.sh` bash script (only on linux)
2. close the milestone
