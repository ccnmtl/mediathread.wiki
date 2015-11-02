_tag: 2015.fall.1.1_

###Features

#####Chrome Bookmark Extension & Bookmarklet Upgrade
We're anticipating that a new web standard called [Content Security Policy](https://en.wikipedia.org/wiki/Content_Security_Policy) will affect the stability of Mediathread's bookmarklet. This security concept allows websites and web browsers to prevent our bookmarklet's code from being loaded. We're planning on working around this limitation via browser extensions.
This release of Mediathread includes links to our [Chrome extension](https://github.com/ccnmtl/mediathread-chrome), which is also available from the [Chrome Web Store](https://chrome.google.com/webstore/detail/mediathread/gambcgmmppeklfmbahomokogelnaffbi).

In addition, this release includes a new version of our bookmarklet that is aware of Content-Security-Policy. The new bookmarklet provides appropriate steps to users when our code gets blocked by CSP.

[Nik Nyby](https://github.com/nikolas) from the [Columbia Center for Teaching & Learning](http://ctl.columbia.edu) completed this implementation.

#####Selection Export
[Camron Godbout](https://github.com/c0cky), from the ([Media Ecology Project](https://sites.dartmouth.edu/mediaecology/)), has added a feature to let superusers export all media annotations created by a class as JSON-encoded, W3C standard linked data. Scholars working with the Media Ecology Project use Mediathread as a tool for collaborative close reading of video stored in film and television archives. In conjunction with a similar MEP collaboration with the Alliance for Networking Visual Culture to extend the Scalar platform, the new exporter allows analysis created in private Mediathread environments to be migrated to Scalar for visualization and publication while maintaining annotation tags, descriptions, provenance, and time-based location data between both applications. The export tool also sets the stage for future planned MEP development, including a third party metadata server that stores and distributes time-based media markup as a queryable, platform-neutral data service. Camron was supported in his efforts by [John Bell](https://github.com/novomancy) from Dartmouth and the Media Ecology Project. The feature is currently accessible sans UI at /scalar/.

#####LTI Integration Hooks (beta)
Mediathread now can be launched via LTI from three major LMS systems (EdX, Canvas and Moodle). In Canvas, Mediathread also supports editor button integration to allow item and selection embedding in assignments and discussions.

For information on how to integrate your LMS with Mediathread, see [LTI Integration](https://github.com/ccnmtl/mediathread/wiki/LTI-Integration) 

[Susan Dreher](https://github.com/sdreher/) from the [Columbia Center for Teaching & Learning](http://ctl.columbia.edu) completed this implementation.

#####Assignment Response Visibility
Last semester's launch of the Selection Assignment added the ability for an instructor to limit the visibility of student responses. Instructors could choose to allow students to see each other's submitted work: always, never, or on submit of their own response. The assignment response visibility feature is now extended to composition assignments.

###Infrastructure

#####Django
Django library upgraded to 1.8.

#####Mustache 2
The client-side templating engine has been upgraded to [Mustache 2](https://github.com/janl/mustache.js). All pages are now converted.