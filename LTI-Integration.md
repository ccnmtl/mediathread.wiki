_in progress_

### Overview
>[Learning Tools Interoperability](http://www.imsglobal.org/activity/learning-tools-interoperability) is a specification developed by [IMS Global Learning Consortium](http://www.imsglobal.org). The principal concept of LTI is to establish a standard way of integrating rich learning applications (often remotely hosted and provided through third-party services) with platforms like learning management systems, portals, learning object repositories, or other educational environments. In LTI these learning applications are called Tools (delivered by Tool Providers) and the LMS, or platforms, are called Tool Consumers.

### Basic launch integration
A user logged into a configured LTI consumer can now seamlessly launch and login to a Mediathread course via an embedded module or LMS sidebar link. The user's existing Mediathead account will be looked up via e-mail address. Or, if the user is new to Mediathread, an LMS-specific account will be created via an auto-generated username (based on a hashed LTI consumer key and username). The user will be placed into a Mediathread course based on a configured parameter passed by the LTI consumer.

### Extended integration
In the Canvas platform, Mediathread also supports editor button integration to allow item and selection embedding in assignments and discussions.

### Secrets
The LMS Consumer authenticates to Mediathread via a shared consumer key and secret. 

```python
PYLTI_CONFIG = {
    'consumers': {
        '_consumer_key_': {
            'secret': '_secret_key_'
        }
    }
}
```

### Blackboard
##### Launch Configuration

### Canvas
##### Launch Configuration
1. Login to your Canvas course.
2. 

### EdX
##### Launch Configuration
##### Editor Integration


### Moodle
##### Launch Configuration

### Implementation
The [Mediathread LTI provider implementation](https://github.com/ccnmtl/mediathread/tree/master/lti_auth) relies on the [PyLTI library](https://github.com/mitodl/pylti), a python implementation of the LTI library. The [lti interaction](https://github.com/ccnmtl/mediathread/blob/master/lti_auth/lti.py) is a Django port of the [MIT LTI Flask Sample](https://github.com/mitodl/mit_lti_flask_sample).

#### Authentication

#### Launch