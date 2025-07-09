# ACCESS‐NRI FRE-NCtools wiki
This is the [ACCESS-NRI](https://www.access-nri.org.au) fork of https://github.com/NOAA-GFDL/FRE-NCtools. See the [wiki of the upstream repo](https://github.com/NOAA-GFDL/FRE-NCtools/wiki) for more info about FRE-NCtools.

# Version tags

This fork exists to allow ACCESS-NRI to manage releases that build on upstream release tags. Release tags in this fork follow a similar versioning format to the upstream repo (`YYYY.MM[.RR]`) but are appended with `-I`, where `I` is an integer, to indicate ACCESS-NRI version increments. 

For example, `2024.05-1` adds some ACCESS-NRI changes on top of the `2024.05` upstream tag.

# Fork management

This fork follows a process of "rolling release branches". ACCESS-NRI changes are accumulated in a release branch that is branched from an upstream release tag. When new changes are wanted from upstream (e.g. a new release is tagged), a new release branch is created. Specifically:

1. When a release is tagged upstream, a new release branch is created in this fork that branches from the release tag. The name of this branch is `<upstream-release-tag>-x`. This new branch becomes the default branch. 

1. If there are any ACCESS-NRI changes from the previous release branch that have not since been included upstream, these are re-applied onto the new release branch (usually via cherry-picking). 

1. Additional changes can be made to the current release branch via PRs from feature branches. ACCESS-NRI releases on the release branch are tagged following the format `<upstream-release-tag>-I`, where `I` is an integer. 

1. When a release is tagged upstream, return to step 1. Release branches are never merged and are retained.
