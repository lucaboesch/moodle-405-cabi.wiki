* In the first commit, in .github/workflows/push.yml add - MOODLE_405_STABLE-CABI to branches-ignore: to avoid having full Github Action runs at every push. It would consume away your given time in fast time. Raise the $version in version.php. Adopt the $release in version.php.

Implement all commits. For Moodle upstream, they are shown in https://github.com/moodle/moodle/commit/bd36c6495eaa597bf3f062e05bf9691c1676df3d.
Commit messages are

`Raise Moodle version number for CABI.`
in this commit, change $version and $release in version.php and modify .github/workflows/push.yml

`MDL-83985 core: change badges, grade_items, course_sections to 1333 char`
This touches badges/classes/form/badge.php#61, badges/classes/form/badge.php#105, course/editsection_form.php#40, course/format/classes/local/sectionactions.php#355, course/format/classes/local/sectionactions.php#356, course/format/tests/local/sectionactions_test.php#649, lib/db/install.xml#2, lib/db/install.xml#383, lib/db/install.xml#1994, lib/db/install.xml#2146, lib/db/install.xml#3175, lib/db/install.xml#3181, lib/db/upgrade.php

`MDL-83985 tool_recyclebin: change module names to 1333 chars`
This touches admin/tool/recyclebin/db/install.xml#2, admin/tool/recyclebin/db/install.xml#13, admin/tool/recyclebin/db/install.xml#28, admin/tool/recyclebin/db/install.xml#29, admin/tool/recyclebin/db/upgrade.php, admin/tool/recyclebin/version.php#27

`MDL-83985 mod_assign: change name to 1333 chars`
This touches mod/assign/db/install.xml#2, mod/assign/db/install.xml#11, mod/assign/db/upgrade.php#115, mod/assign/mod_form.php#57, mod/assign/version.php#28

`MDL-83985 mod_bigbluebuttonbn: change name to 1333 chars`
This touches mod/bigbluebuttonbn/db/install.xml#2, mod/bigbluebuttonbn/db/install.xml#12, mod/bigbluebuttonbn/db/upgrade.php, mod/bigbluebuttonbn/version.php

`MDL-83985 mod_book: change name, chapter title to 1333 chars`
This touches mod/book/db/install.xml#2, mod/book/db/install.xml#11, mod/book/db/install.xml#32, mod/book/db/upgrade.php#31, mod/book/db/upgrade.php#45, mod/book/edit_form.php#59, mod/book/edit_form.php#62, mod/book/mod_form.php#48, mod/book/version.php#28

`MDL-83985 mod_choice: change name to 1333 chars`
This touches mod/choice/db/install.xml#2, mod/choice/db/install.xml#11, mod/choice/db/upgrade.php#43, mod/choice/mod_form.php#25, mod/choice/version.php#27

`MDL-83985 mod_data: change name to 1333 chars`
This touches mod/data/db/install.xml#2, mod/data/db/install.xml#11, mod/choice/db/upgrade.php#43, mod/choice/db/upgrade.php#77, mod/data/mod_form.php#25, mod/data/version.php#27

`MDL-83985 mod_feedback: change name, item name to 1333 chars`
This touches mod/feedback/db/install.xml#2, mod/feedback/db/install.xml#11, mod/feedback/db/install.xml#53, mod/feedback/db/upgrade.php#43, mod/feedback/item/captcha/captcha_form.php#36, mod/feedback/item/info/info_form.php#42, mod/feedback/item/numeric/numeric_form.php#37, mod/feedback/item/textarea/textarea_form.php#36, mod/feedback/item/textfield/textfield_form.php#36, mod/feedback/mod_form.php#47, mod/feedback/version.php#27

`MDL-83985 mod_folder: change name to 1333 chars`
This touches mod/folder/db/install.xml#2, mod/data/db/install.xml#11, mod/folder/db/upgrade.php#46, mod/choice/db/upgrade.php#60, mod/folder/mod_form.php#46, mod/folder/version.php#27

`MDL-83985 mod_forum: change name to 1333 chars`
This touches mod/forum/db/install.xml#2, mod/forum/db/install.xml#12, mod/forum/db/upgrade.php#62, mod/forum/mod_form.php#49, mod/forum/version.php#27

`MDL-83985 mod_glossary: change name to 1333 chars`
This touches mod/glossary/db/install.xml#2, mod/glossary/db/install.xml#11, mod/glossary/db/upgrade.php#43, mod/glossary/db/upgrade.php#61, mod/glossary/mod_form.php#25, mod/glossary/version.php#27

`MDL-83985 mod_h5pactivity: change name to 1333 chars`
This touches mod/h5pactivity/db/install.xml#2, mod/h5pactivity/db/install.xml#11, mod/h5pactivity/db/upgrade.php#49, mod/h5pactivity/db/upgrade.php#78, mod/h5pactivity/mod_form.php#62, mod/h5pactivity/version.php#28

`MDL-83985 mod_imscp: change name to 1333 chars`
This touches mod/imscp/db/install.xml#2, mod/imscp/db/install.xml#11, mod/imscp/db/upgrade.php#30, mod/imscp/db/upgrade.php#44, mod/imscp/mod_form.php#56, mod/imscp/version.php#27

`MDL-83985 mod_label: change name to 1333 chars`
This touches mod/label/db/install.xml#2, mod/label/db/install.xml#11, mod/label/db/upgrade.php#47, mod/label/db/upgrade.php#68, mod/label/mod_form.php#42, mod/label/mod_form.php#48, mod/label/version.php#27

`MDL-83985 mod_lesson: change name to 1333 chars`
This touches mod/lesson/db/install.xml#2, mod/lesson/db/install.xml#11, mod/lesson/db/upgrade.php#51, mod/lesson/db/upgrade.php#65, mod/lesson/mod_form.php#97, mod/lesson/version.php#27

`MDL-83985 mod_lti: change name to 1333 chars`
This touches mod/lti/db/install.xml#2, mod/lti/db/install.xml#11, mod/lti/db/upgrade.php#127, mod/lti/mod_form.php#139, mod/lti/version.php#27

`MDL-83985 mod_page: change name to 1333 chars`
This touches mod/page/db/install.xml#2, mod/page/db/install.xml#11, mod/page/db/upgrade.php#46, mod/page/db/upgrade.php#60, mod/page/mod_form.php#49, mod/page/version.php#27

`MDL-83985 mod_quiz: change name to 1333 chars`
This touches mod/quiz/db/install.xml#2, mod/quiz/db/install.xml#11, mod/quiz/db/upgrade.php#139, mod/quiz/mod_form.php#83, mod/quiz/version.php#27

`MDL-83985 mod_resource: change name to 1333 chars`
This touches mod/resource/db/install.xml#2, mod/resource/db/install.xml#11, mod/resource/db/upgrade.php#46, mod/resource/db/upgrade.php#60, mod/resource/mod_form.php#57, mod/resource/version.php#27

`MDL-83985 mod_scorm: change name to 1333 chars`
This touches mod/scorm/db/install.xml#2, mod/scorm/db/install.xml#11, mod/scorm/db/upgrade.php#199, mod/scorm/mod_form.php#46, mod/scorm/version.php#27

`MDL-83985 mod_subsection: change name to 1333 chars`
This touches mod/subsection/db/install.xml#2, mod/subsection/db/install.xml#11, mod/subsection/db/upgrade.php#48, mod/subsection/mod_form.php#67, mod/subsection/version.php#27

`MDL-83985 mod_url: change name to 1333 chars`
This touches mod/url/db/install.xml#2, mod/url/db/install.xml#11, mod/url/db/upgrade.php#46, mod/url/db/upgrade.php#71, mod/url/mod_form.php#48, mod/url/version.php#27

`MDL-83985 mod_wiki: change name to 1333 chars`
This touches mod/wiki/db/install.xml#2, mod/wiki/db/install.xml#11, mod/wiki/db/upgrade.php#39, mod/wiki/db/upgrade.php#54, mod/wiki/mod_form.php#56, mod/wiki/version.php#27

`MDL-83985 mod_workshop: change name to 1333 chars`
This touches mod/workshop/db/install.xml#2, mod/workshop/db/install.xml#11, mod/workshop/db/upgrade.php#36, mod/workshop/db/upgrade.php#50, mod/workshop/mod_form.php#75, mod/workshop/version.php#27