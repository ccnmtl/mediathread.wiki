The Mediathread team is celebrating the application’s 10th anniversary with a major release! The team set out a year ago to
modernize and streamline the user-interface to provide a more accessible and intuitive experience for faculty and students. A comprehensive QA was completed in early August by staff members across the CTL. The team fixed bugs and added final polish for the release in late August.

The clean redesign and many feature improvements were unveiled to Mediathread power users at the end of August to positive feedback. 

## Features

### User-interface Overhaul
The Mediathread user-interface represented a patchwork of styles and approaches. The team has taken the opportunity to fully refresh the interface using a minimal, modern approach, leaning heavily on Bootstrap components like cards, accordions and badges. Every page in the site was updated to reflect the new design, achieving a consistent visual experience.

### Collection as Homepage
A new course homepage focuses on the collected course media, allowing a user to quickly see their media items or find instructions on collecting and uploading material. The collection space and annotation spaces were all migrated to the React framework in a move away from the aging `sherdjs` libraries.

### Prominent Media Displays
The item detail space was redesigned to put the focus on the media, creating a significantly larger viewing area. The annotation process has been simplified to remove "item-level" notes and tags, a significant source of confusion to users over the years.

### Modern Media Players
All video and audio files are now played through the `[react-player](https://www.npmjs.com/package/react-player)`, which supports a variety of format including YouTube and Vimeo. The [OpenLayers library](https://openlayers.org/) that underpins the image display and annotation was upgraded to version 6x from 2x.

### Global Navigation
A three-tab triptych offers omnipresent navigational access to the primary application sections -- Collection, Assignments and Projects. Assignments were separated from standalone projects to simplify workflow for faculty and students.

### Composition Remodel
The composition assignment was reconceived in a vertical space, ending the aging horizontal "sliding panels" interface that seemed so chic in 2011. The media window is significantly more prominent, creating a sleeker published view.

### The New Discussion Assignment
The discussion feature was transformed into an assignment and given a thorough review to fix bugs and user-interface awkwardness.

### Assignment Lists
Assignments and projects are listed in a utilitarian table format, allowing quicker ways of finding information through searching and sorting.

###  New & Improved Integration Tests
The long-deprecated Lettuce integration tests were finally migrated to Cypress. All existing tests were rewritten in the new framework and additional tests added.

### Addressable Courses
The course infrastructure was refactored to remove cookie'd context. Course ids were added to all urls to allow users to navigate directly to their class space.

### Merging mediathread.info and mediathread.ctl.columbia.edu
Mediathread's publicly accessible pages now hold all the information about the application history, pedagogy and use cases. Our static site `mediathread.info` has been retired.

### Infrastructure Updates
Additional core infrastructure improvements were completed to ensure the application is sustainable for many years. These included a Python3 upgrade and a Django 2.2 upgrade.