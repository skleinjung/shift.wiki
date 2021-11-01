# Status

## Timesheet

| Date | Hours | Points | Notes
|:----:|:-----:|:------:| ----- |
| 10/30 | 2.5 | 1 | 10:30pm - 1:00am
| 11/1 | 3.5 | 2 | 9:30am - 1:00pm<br />3:45pm - 4:45pm|
| 11/2 | - | - | |
| 11/3 | - | - | |
| 11/4 | - | - | |
| 11/5 | - | - | |
| 11/6 | - | - | |

## TODO

* Consider reviewing more thorough electron/create-react-app setup documentation: https://mmazzarolo.com/blog/2021-08-12-building-an-electron-application-using-create-react-app/

## October 31

* Completed planning tasks (design document, project epics, iteration 1 issues)
* Setup Electron project (Closed #8, 1pt)
  * https://www.section.io/engineering-education/desktop-application-with-react/
  * https://medium.com/@kitze/%EF%B8%8F-from-react-to-an-electron-app-ready-for-production-a0468ecb1da3
  * Complicated significantly by using Docker devcontainer. Required xwindows setup, seccomp configuration, etc. Probably not worth it in the end, but it's what I had.
* Decided not to setup Yarn 2/plug-n-play to avoid wasting more time on tooling.
* Found information on GitHub publishing:
  * https://www.electron.build/configuration/publish#githuboptions
  * https://www.electron.build/configuration/publish#recommended-github-releases-workflow

## November 1

* [#9](https://github.com/skleinjung/shift/issues/9): Setup automated publishing of electron builds to GitHub releases. Setting up the auto-merge workflows for PRs, release-drafter, and the appropriate electron-build config took several hours. It will be interesting to reflect later if the time savings from that was worth it.
* Changed to local dev, due to lack of GPU when running in docker.
* [#14](https://github.com/skleinjung/shift/issues/14): Basic app layout and styles. Began creation of text panel component.

### Lessons

* `release-drafter` ignores `name-template` and names everything 'Draft' if there are no prior releases
* Real annoying to line up the package.json version, tags, and release names with release-drafter and electron-build.
  * Release name must *not* have 'v' prefix
  * Tag name *must* have 'v' prefix
  * Release name must equal package.json version at the time electron build runs
* Electron apps bundle Chromium and are VERY large. ~75mb for 'hello world' on Windows

### Questions

* CICD worth it for these kinds of projects?