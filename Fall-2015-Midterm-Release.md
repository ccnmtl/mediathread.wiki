_tag: 2015.fall.1.1_

###Features

#####Chrome Bookmark Extension & Bookmarklet Upgrade

#####Scalar Export

#####LTI Integration Hooks (beta)
Mediathread now can be launched via LTI from three major LMS systems (EdX, Canvas and Moodle). Users are found or created automagically via email address or hashed username (consumer key + lms username). Users are placed into a Mediathread course via a custom_group parameter configured in the LMS that maps to a course's primary group name.

In EdX, Mediathread also supports editor button integration to allow item and selection embedding in LMS assignments and discussions.

###Infrastructure

#####Django
Django library upgraded to 1.8.

#####Mustache 2
The client-side templating engine has been upgraded to [Mustache 2](https://github.com/janl/mustache.js). All pages are now converted.
