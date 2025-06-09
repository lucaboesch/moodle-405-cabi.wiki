* In the first commit, in .github/workflows/push.yml add - MOODLE_405_STABLE_CABI to branches-ignore: to avoid having full Github Action runs at every push. It would consume away your given time in fast time. Raise the $version in version.php. Adopt the $release in version.php.

Implement all commits. Commit messages are

`Raise Moodle version number for CABI.`
in this commit, change $version and $release in version.php and modify .github/workflows/push.yml

`MDL-83985 core: change badges, grade_items, course_sections to 1333 char`

`MDL-83985 tool_recyclebin: change module names to 1333 chars`

`MDL-83985 mod_assign: change name to 1333 chars`

`MDL-83985 mod_bigbluebuttonbn: change name to 1333 chars`

`MDL-83985 mod_book: change name, chapter title to 1333 chars`

`MDL-83985 mod_choice: change name to 1333 chars`
