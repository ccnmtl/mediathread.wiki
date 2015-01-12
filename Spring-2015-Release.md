_tag: v2015_Spring_

###Spring 2014 Release 

###Features
* Self-registration. Mediathread users accessing http://mediathread.ccnmtl.columbia.edu can now register and access a Mediathread Guest Sandbox. This feature was designed to ease the on-ramp for potential Mediathread clients.

* Change password. Guest users can now recover and change their passwords.

* Item Visibility toggles. Instructors can now choose to disallow peer item viewing, in addition to peer selection viewing.

* Flowplayer upgrade for HTML5 browser compatibility.

* Homepage "From Your Instructor" title is now configurable via the Manage / Settings menu item.

* TinyMCE upgrade to resolve compatibility bugs with IE.

* TinyMCE word count feature turned on in the project, feedback and discussion spaces.

###Infrastructure
* Django 1.6 upgrade.

###Upgrading

* Complete a fresh source pull or merge the new code directly into a branched version of your source base.

* ./bootstrap.py

* ./manage.py migrate --settings=mediathread.settings_<env>

* ./manage.py jenkins  # full unit test run