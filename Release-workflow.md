# Release (workflow)

## Summary
Performs actions relevant to making a release.

## Graph
![](https://github.com/TurboBoulder/TurboBoulder/blob/Documentation/documentation/release_workflow.png)

## Steps
1. Pull request is accepted into a branch that has a name that starts with "release_".
2. Files and folders are packaged in a zip file:
  /api/
  /frontend/
  /shared/
  /TurboBoulder.sln
3. Release is created.
4. Release is uploaded.
5. CLI tool settings file is updated with URL to release.
6. CLI tool is compiled for Linux.
7. CLI tool is compiled for Windows.
8. Release is created (for CLI tool)
9. Release is uploaded.

If any step fails, all files and releases created are deleted.