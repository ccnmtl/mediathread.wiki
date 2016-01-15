_in progress_

## Basics
### Overview
>[Learning Tools Interoperability](http://www.imsglobal.org/activity/learning-tools-interoperability) is a specification developed by [IMS Global Learning Consortium](http://www.imsglobal.org). The principal concept of LTI is to establish a standard way of integrating rich learning applications (often remotely hosted and provided through third-party services) with platforms like learning management systems, portals, learning object repositories, or other educational environments. In LTI these learning applications are called Tools (delivered by Tool Providers) and the LMS, or platforms, are called Tool Consumers.

### Launch integration
A user logged into a configured LTI consumer can now seamlessly launch and login to a Mediathread course via an embedded module or LMS sidebar link. The user's existing Mediathead account will be looked up via e-mail address. Or, if the user is new to Mediathread, an LMS-specific account will be created via an auto-generated username (based on a hashed LTI consumer key and username). The user will be placed into a Mediathread course based on a configured parameter passed by the LTI consumer.

### Extended integration
In the Canvas platform, Mediathread also supports editor button integration to allow item and selection embedding in assignments and discussions.

### Secrets
The LMS Consumer authenticates to Mediathread via a shared consumer key and secret. To configure a specific key and secret for your installation:

1. Generate a Consumer Key and Secret. You can enter any combination of letters, numbers or symbols for either of these fields. Note: It's a good idea to choose a distinguishing name for the Consumer Key if you plan on having multiple Consumer Keys. 

2. In the local_settings.py or deploy_specific/settings.py, configure the keys and secret.

```python
PYLTI_CONFIG = {
    'consumers': {
        '_consumer_key_': {
            'secret': '_secret_key_'
        }
    }
}
```

### The Course & Mediathread
1. Administrators: In your deploy_specific/settings.py or your local_settings.py file, whitelist your server.
```python
SERVER_ADMIN_SECRETKEYS = {
    'https://your.courseworks.server/':
        'replace me with a short phrase',
}
```
1. Administrators: If you haven't already, create your Mediathread course via the /admin/ console. [See README](https://github.com/ccnmtl/mediathread/blob/master/README.markdown). Click "Back To Mediathread" at the top of the page to return to the main interface.
2. Administrators: Use the menu item Switch Course under your name to switch into the course.
3. Navigate to the Course Settings page by using the Manage > Settings menu.
4. Scroll down to the LTI Integration area. Choose Allow external tools to access this course: "Yes" and Save. 
5. When the page refreshes, scroll down and note the "Unique Course Id"

## Configuring Your LMS
### Blackboard
_coming soon_

### Canvas
1. Login and navigate to your Canvas course.
2. Click the **Settings** link on the left-hand sidebar.
3. Click the **Apps** tab
4. Click the **View App Configurations** button.
4. Click Add App
5. In the Add App Dialog
* Choose Configuration By Url
* Name: Mediathread
* Add your generated consumer key and secret
* Config Url: https://`your mediathread domain`/lti/config.xml
* Submit
* An **App Was Added** message will appear
6. Locate Mediathread in the list, click the Gear box, and choose **Edit**.
7. In the custom fields box, add custom_course_context=`Unique Course Id`
8. Submit

Mediathread will now be available on the left-hand sidebar. And, a Mediathread icon will display in the Canvas composition editor for discussions, assignments and assignment responses. Items and selections can be embedded in any written material.

### EdX
1. Login to EdX and access your course.
2. In the top menu, click Settings > Advanced Settings
3. In the Advanced Module List, verify or add: "lti" to the array
4. In the LTI Passports section, add: `"lti_mediathread:_consumer_key:_secret_key",`  
5. Return to the main course page.
6. In a existing or new unit, choose to add a new component > advanced > LTI.
7. Click Edit and configure the Mediathread interaction.
* Button Name: Launch
* Display Name: Mediathread
* LTI ID: lti_mediathread
* Custom Parameter: custom_course_context=`Unique Course Id`
* Open In New Page: True
* LTI URL: <http://yourmediathreaddomain/lti/>
* Save

The Mediathread component should now be configured. When you click Launch, EdX will launch Mediathread in a new tab, log the user in and navigate them to their course.
  
### Moodle
_coming soon_

### Architecture & Implementation
The [Mediathread LTI provider implementation](https://github.com/ccnmtl/mediathread/tree/master/lti_auth) relies on the [PyLTI library](https://github.com/mitodl/pylti), a python implementation of the LTI standard. The [lti interaction](https://github.com/ccnmtl/mediathread/blob/master/lti_auth/lti.py) is a Django port of the [MIT LTI Flask Sample](https://github.com/mitodl/mit_lti_flask_sample).

#### Authentication
On any interaction, the LMS will send along an oAuth authentication request. The user is authenticated via a [custom Django authentication layer](https://docs.djangoproject.com/en/1.8/topics/auth/customizing/), implemented in [auth.py](https://github.com/ccnmtl/mediathread/blob/master/lti_auth/auth.py). The following steps occur:

1. The oAuth request is [verified based on session type](https://github.com/ccnmtl/mediathread/blob/master/lti_auth/lti.py#L79).

2. A course is identified by the Unique Course Id (a uuid) generated by Mediathread and passed along by the LMS Consumer. The LTICourseContext holds pointers to two groups: one for all class members and one for faculty.

3. A user is created or retrieved. The code first attempts to match the user up by e-mail address. If that fails, an LTI-only username is [concocted based on the oauth_consumer_key and the user_id](https://github.com/ccnmtl/mediathread/blob/master/lti_auth/lti.py#L21) passed by the LMS consumer. This username is matched with an existing User (i.e. a return visit) or newly created.

4. The user is added to the groups identified by the LTICourseContext.

#### Launch

Once a user is authenticated, the view is routed appropriately. Edx and Moodle both can launch Mediathread in a new page. Canvas is routed to a special "landing page" to [force a launch in a new page](https://github.com/ccnmtl/mediathread/blob/master/lti_auth/views.py#L36).

### Issues, Notes, ToDo
* Verify interaction via HTTPS 
* Video annotations are not queued up correctly. ("seek" is missing)