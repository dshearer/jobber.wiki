We use semantic versioning: "Maj.Min.Patch"

## Patch Release
Suppose we are making patch P on version X.Y.
1. There should already be a branch for version X.Y called "maint-X.Y". Make sure the relevant commits are in this branch. If the commits should go into future major/minor releases, then they should also be in the master branch.
1. Add a commit, with commit message "Bump version to X.Y.P", to the maint-X.Y branch that bumps the version in
    * jobber/version
    * jobber/packaging/debian/debian-pkg/changelog
1. Make sure the "Build packages" action succeeds on this branch.
1. Download the packages
1. On GitHub, make a release on this branch named "vX.Y.P", and attach the packages to it
1. Move the following commits from maint-X.Y to master:
    * Commits that should go into future major/minor releases
    * The "Bump version" commit
1. Announce the release on the mailing list

# Making a New Docker Image

## Update image definition
NOTE: Docker image definitions are kept in https://github.com/dshearer/jobber-docker
1. Check out jobber-docker at the branch corresponding to the Jobber \<maj\>.\<min\> version
1. Change `JOBBER_VERSION` in alpine3.11/Dockerfile
1. Do `cd alpine3.11 && docker build .`. It will fail, but it will output the checksum of the new version.
1. Set the new version's checksum in `JOBBER_SHA256` in alpine3.11/Dockerfile
1. Do `cd alpine3.11 && docker build .` to make sure the image builds
1. Commit the changes and push to GitHub
1. Make a git tag called "v\<maj\>.\<min\>.\<patch\>"
1. Do `cd alpine3.11 && docker build -t dshearer/jobber:<maj>.<min>.<patch>-alpine3.11 .`
1. Do `docker push dshearer/jobber:<maj>.<min>.<patch>-alpine3.11`

## Update official image repo
1. In fork of `official-images`, do `git pull upstream master && git push`
1. Do `git checkout -b bump-jobber-version`
1. Update tags and commit in `library/jobber`
1. Commit changes with message "jobber: Update from X to Y"
1. Do `git push --set-upstream origin bump-jobber-version`
1. Open PR to merge new branch into upstream repo

# Updating Homebrew

(Homebrew people might update the version themselves...)

1. `brew update`
1. `cd $(brew --repo homebrew/core)`
1. `git checkout master`
1. `git pull origin master`
1. `git checkout -b update-jobber origin/master`
1. `brew uninstall --force jobber`
1. `brew edit jobber`, and change `url` value to point to new version
1. `brew install --verbose --debug foo`. It will fail, but it will output the checksum of the new version.
1. `brew edit jobber`, and update `sha256sum` value
1. `brew install --verbose --debug foo` to test
1. `git add Formula/jobber.rb`
1. `git commit`, with first line of message as "jobber <VERSION>"
1. `git push jobber-fork update-jobber`