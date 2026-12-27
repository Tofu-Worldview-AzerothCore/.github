# Changing a large codebase without owning it

## Problem

The server is mostly other people's work: a large C++ core and dozens of community modules, all still changing. Editing them directly is quick at first, until every upstream update turns into a merge conflict.

## Approach

Each change goes in at the lowest level that can do the job:

1. A configuration value.
2. Custom SQL, or a server data table.
3. A client patch, when players must see the change.
4. A module.
5. A patch to the core, only when no module can do it.

### Forks

A forked module keeps its original branch identical to upstream. My changes sit on a separate `tofu` branch, so comparing the two shows exactly what I changed. Each fork credits its original author.

### The core

The core is never edited or forked. The ten changes it needs are small patch files, applied just before each build and removed before the next update. Every one that changes server behavior is off by default behind a setting. If upstream moves the code under a patch, the build stops before the running server is touched.

### Builds

The server keeps running while the new version compiles, then stops for a backup and the final link. Players are offline for a few minutes instead of the whole build.

## Trade-offs

- Many small modules mean more repositories to track.
- Some modules depend on others here, mostly the bot modules, so not every one works alone. Each README says what it needs.
