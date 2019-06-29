## Packaging Notes
- Packages built on Debian 9 work on Ubuntu 16+

## Preview Release
1. Make the changes on master (and make sure there are no changes in master that you don't want in the release).
1. Test!
1. Make a new branch called "maint-\<ver\>" (e.g., "maint-1.2").
1. In project settings page, mark the branch as protected.
1. The version name must take the form "\<major\>.\<minor\>.0-pr.\<nbr\>".
1. From branch "maint-\<ver\>", make a branch called "bump-ver" or something.
1. On that branch, bump the version in:
    * jobber/version
    * jobber/packaging/debian_9/debian-pkg/changelog
1. Commit the change and push the branch.
1. Wait for the CirclCI build to pass
1. Make a PR and then merge the branch into "maint-\<ver\>".
1. Wait for the CirclCI build to pass
1. Download the packages from CircleCI
1. On Github, make a release (make a tag based on the branch) and attach the packages to it
1. Announce the release on the mailing list.
1. Merge the branch to master.
1. If changes are to be made for the final release, make them in the branch.

## Major/Minor Release
NOTE: Before a major release, a preview release must be made.
1. From branch "maint-\<ver\>", make a branch called "bump-ver" or something.
1. On that branch, bump the version in:
    * jobber/version
    * jobber/packaging/debian_9/debian-pkg/changelog
1. Commit the change and push the branch.
1. Wait for the CirclCI build to pass
1. Make a PR and then merge the branch into "maint-\<ver\>".
1. Wait for the CirclCI build to pass
1. Download the packages from CircleCI
1. On Github, make a release (make a tag based on the branch) and attach the packages to it
1. Announce the release on the mailing list.
1. Merge the branch to master.

# Making a New Docker Image
NOTE: Docker image definitions are kept in https://github.com/dshearer/jobber-docker
1. Check out jobber-docker at the branch corresponding to the Jobber \<maj\>.\<min\> version
1. Replace alpine3.10/jobber.apk with the latest Alpine package
1. Do `cd alpine3.10 && docker build .` to make sure the image builds
1. Commit the changes and push to GitHub
1. Make a git tag called "v\<maj\>.\<min\>.\<patch\>"
1. Do `cd alpine3.7 && docker build -t dshearer/jobber:<maj>.<min>.<patch>-alpine3.10 .`
1. Do `docker push dshearer/jobber:<maj>.<min>.<patch>-alpine3.10`