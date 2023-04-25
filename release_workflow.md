# Release workflow

A release workflow of the MeshKernel libraries is necessary. The following subsections provide more details on:

1. Creating annotated tags on the master branch to signal a release.
2. Creation of a release branch.
3. Working with the release and master branches.
4. Creation of a new release.

## Creating and pushing tags with semantic versioning

In preparation for the creation of a release branch, an annotated tag is cerated and pushed to the master branch. This tag signals a release. This means that once a release branch is created from master after the the latter has been tagged, no features shall be added to the newly-created release branch. The release branch serves for bug fixing and testing existing features. All commits to this branch should be eventually merged into the master branch. This can be achieved in various ways.

### Format of a Tag

A tag consists of a semantic version number (`<major>.<minor>.<patch>`) prefixed by `v`, which is short for version:
```powershell
v<major>.<minor>.<patch>
```

### Creation of a tag
Before creating a release branch, checkout `master` and pull it.

To create a tag for the last commit, use
```powershell
git tag -a v<major>.<minor>.<patch> HEAD -m 'Release <major>.<minor>.<patch>'
```
To create a tag for a specific commit, use the corresponding commit hash, `<commit_sha>`
```powershell
git tag -a v<major>.<minor>.<patch> <commit_sha> -m 'Release <major>.<minor>.<patch>'
```
To verify that it was created successfully , use
```powershell
git tag -n
```
which displays:
```powershell
v<major>.<minor>.<patch>     Release <major>.<minor>.<patch>
```

### Pushing tags
To push the newly created tag, use
```powershell
git push origin v<major>.<minor>.<patch>
```

### What happens next?
Once the newly created tag is pushed and the master branch is built, the semantic version of the generated artifacts will be increased to `<major>.<minor>.<patch>.<build_number>`. The base of the version, `<major>.<minor>.<patch>`, is obtained from the latest tag by CMake at the beginning of the configuration step. See the root CMakeLists.txt and `cmake/get_version_from_git.cmake` for more details. TeamCity provides the string `<build_number>` as an environment variable. This string is unique. It is the current value of a build counter that is incremented every time a build is triggered. CMake appends it to the version base and writes it to `version.rc`. Thus, each build has a unique version string `<major>.<minor>.<patch>.<build_number>`. If the build is not managed by TeamCity, the build number is et to 0.

## Creating a release branch
Once the master branch is tagged, it is time to create a release branch:
```
git checkout -b release/v<major>.<minor>.<patch> <commit_sha>
```
For consistency, it is important that `<major>.<minor>.<patch>` match their desired tag counterparts. The commit hash is required if a the release branch is to be cerated from specific commit belonging to the master branch.

Now the local release branch is ready to be pushed to remote:
```
git push -u origin release/v<major>.<minor>.<patch>
```
The remote branch must be be protected so that commits can be only merged via pull requests.

## Working with the release and master branches
A few rules should be followed:
- A release branch must be protected: nothing shall be merged without a pull request and code review.
- No features shall be added to a release branch: the release branch serves for bug fixing and testing features that are planned to be included in the release.
- Any merged fix must be re-tested.
- Relevant issues must not be closed until testing is complete.
- All commits should be eventually merged into the master branch.
- Release branches should not be deleted.

### Managing new commits in the release and master branches
There are two options:
1. Merging the release branch into master: when work on the release branch is completed, it is merged into master.  
   Pros: done in one go, by one contributor  
   Cons: possibly many merge conflicts to be resolved by one contributor, hard to review
2. Cherry-picking on the fly: what is merged into the release branch gets cherry-picked the master branch.  
   Pros: done by several contributors, easy to review, manageable merge conflicts  
   Cons: likely more time consuming

## Creation of a new release
These [instructions](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) should be followed to create a release. The tag and release branch created above must be used in the configuration of the release.

## Useful resources
1. [Git Basics - Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
2. [Atlassian Tutorial: Git Tag](https://www.atlassian.com/git/tutorials/inspecting-a-repository/git-tag)


