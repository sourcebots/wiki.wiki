Read all of this before attempting to do a release!

1. Validate everything is in `master` that needs to be released
2. Update submodules in `pi-image` as PR
3. Write changelog and update page for website (from diff in PR)
4. Draft announcement email (containing major fixes in this release and link to docs page)
5. Announce release on mailing list, leave at least 24 hours for objections / comments
6. Test the release!
7. Validate new release is ok, await reviews, merge PR into `pi-image` `master`
8. Bump the version of all repos that use a deb package:
 - https://github.com/sourcebots/robotd/
 - https://github.com/sourcebots/robot-api/
 - https://github.com/sourcebots/runusb/
 - https://github.com/sourcebots/sb-vision/
9. Update the `__VERSION__` variable in `robot-api/__init__.py`
10. Merge blocked docs PRs into `master`
11. Once CircleCI has finished, copy artifact links into docs page
12. Merge docs changelog PR, deploy
13. Send announcement email