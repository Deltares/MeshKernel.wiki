Automatic semantic versioning is taken care of in GRIDEDIT-511 .

# Creating and pushing tags with semantic versioning


The aim is to create and push an annotated tag with a message. 

## Format of a Tag

A tag consists of a semantic version number (`<major>.<minor>.<patch>`) prefixed by `v`, which is short for version:
```
v<major>.<minor>.<patch>
```

## Creation of a tag
Before creating a release branch, checkout `master` and pull it.

To create a tag for the last commit, use
```
git tag -a v<major>.<minor>.<patch> HEAD -m 'Release <major>.<minor>.<patch>'
```
To create a tag for a specific commit, use the corresponding commit hash, `<commit_sha>`
```
git tag -a v<major>.<minor>.<patch> <commit_sha> -m 'Release <major>.<minor>.<patch>'
```
To verify that it was created successfully , use
```
git tag -n
```
which displays:
```
v<major>.<minor>.<patch>     Release <major>.<minor>.<patch>
```

## Pushing tags
To push the newly created tag, use
```
git push --tags
git push origin v<major>.<minor>.<patch>
```

## What happens next?
Once the newly created tag is pushed and the master branch is built, the semantic version of the generated artifacts will be increased to `<major>.<minor>.<patch>.<build_number>`. The base of the version, `<major>.<minor>.<patch>`, is obtained from the latest tag by CMake at the beginning of the configuration step. See the root CMakeLists.txt and `cmake/get_version_from_git.cmake` for more details. TeamCity provides the string `<build_number>` as an environment variable. This string is unique. It is the current value of a build counter that is incremented every time a build is triggered. CMake appends it to the version base and writes it to `version.rc`. Thus, each build has a unique version string `<major>.<minor>.<patch>.<build_number>`.

## Creating the release branch
Once the master branch is tagged, it is time to create a release branch:
```
git checkout -b release/v<major>.<minor>.<patch> master
```
For consistency, it is important that `<major>.<minor>.<patch>` match their tag counterparts.

Now the local release branch is ready to be pushed to remote:
```
git push -u origin release/v<major>.<minor>.<patch>
```

To do:
1. Protect the branch

## Managing new commits in the release and master branches
There are two options:
1. Merging the release branch into master: when work on the release branch is completed, it is merged into master.  
   Pros: done in one go, by one contributor  
   Cons: possibly many merge conflicts to be resolved by one contributor, hard to review
2. Cherry-picking on the fly: what is merged into the release branch gets cherry-picked the master branch.  
   Pros: done by several contributors, easy to review, manageable merge conflicts  
   Cons: likely more time consuming

# Useful resources
1. [Git Basics - Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)


