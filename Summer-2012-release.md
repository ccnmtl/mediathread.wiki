Release: Feburary 11, 2011<br />
Branch: sliding_content merged into master<br />

## Overview
Just in time for summer:  a new release of Mediathread is now live on production at Columbia University; now code developed for this release in the sliding_content branch has been merged.  

The Summer 2012 release features a new panels interface for assignments, responses, and instructor feedback.  Students responding to an assignment posted by an instructor are now able to access the assignment (and embedded media) while composing a response.  Instructors, in turn, are able to reference both the original assignment as well as a student's responding composition when posting feedback.  Panels that allow users to view and embed media connected to assignments, compositions, and feedback may be opened and closed 'in place' as needed.  

The new interface works across browsers and screen resolution settings in order to maximize screen real estate when users are creating and assessing assigned compositions.  It is designed to further bolster Mediathread's support for assignment-driven selection and citation of multimedia drawn from a wide range of digital collections.  Other UI improvements have been made to edit, save, collaboration, and publishing designations for compositions, as well as the display of selected media within discussion boards.   

Thanks to the Mediathread team at Columbia for work on this new interface, which has involved substantial planning, design, and testing.  We will be monitoring use of the new assignments UI closely in courses this summer, in order to fold improvements into the Mediathread's Fall 2012 release, scheduled for August 24.

## Release Notes

### [South](http://south.aeracode.org/) integration. 
To update your database follow these steps:
* Perform a ./manage.py syncdb
* Run "Fakes" for each application
./manage.py migrate assetmgr 0001 --fake<br />
./manage.py migrate djangosherd 0001 --fake<br />
./manage.py migrate mediathread_main 0001 --fake<br />
./manage.py migrate projects 0001 --fake<br />
./manage.py migrate structuredcollaboration 0001 --fake<br />

### Flowplayer Upgraded
We've updated our flowplayer installation to 3.2.9 to resolve a few bugs and to prepare for audio integration for our next release.

### Submodule minimization
Mediathread now only contains the sherd.js submodule. Other submodules (django-modelversions, threadedcomments, etc.) are being accessed from library modules now.

### Lettuce Testing
Integrated BDD test framework [Lettuce](http://lettuce.it/index.html). In conjunction with Selenium, we're working to develop a strong test suite. Instructions on how to run tests are [here](https://github.com/ccnmtl/mediathread/blob/master/docs/lettuce_tests.txt).