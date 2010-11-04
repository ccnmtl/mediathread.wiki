Setting up a course requires access to the ADMIN interface.  This means in Django the user should be marked as Staff, and has permissions to create a course.

1. In the ADMIN section, click Courses +Add.  Alternatively, click Switch Course and then click the 'Create Course' link
2. If you have already created relevant groups, then select those.  A different group should be selected/made for the course group and the faculty group.
    * If you did not create a group already, click the "+" next to the group and create a group by setting a name and then Save.
    * Ignore the permissions.  These are unnecessary
3. Faculty do not need any extra permissions.  All the permissions in the Django administration interface are for setting privileges WITHIN the ADMIN interface.  For staff who have access to this interface, it will determine which parts of the site they have access to the low-level you-should-know-what-you're-doing 'Manage' link peppered throughout the interface for administrators.

NOTE: If you have developer resources, you can make this process more integrated with your institution.  The developer would:

* Make a comparable file to http://github.com/ccnmtl/django_courseaffils/blob/master/courseaffils/columbia.py
* In your deploy_specific/settings.py, set COURSEAFFILS_COURSESTRING_MAPPER equal to the CourseStringMapper from that file