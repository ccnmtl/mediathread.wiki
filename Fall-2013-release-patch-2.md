_tag: v2013_Fall.2_

#####Flowplayer configuration
Mediathread instantiates a Flowplayer .swf to play many video flavors. Flowplayer now requires you to have a local installation and will not allow you to serve the player off their site. The default (very old) Flowplayer swf reference has been removed in settings_shared.py. And, Flowplayer is now fully configured via your deploy_specific/settings.py or a local_settings.py file. See [README](https://github.com/ccnmtl/mediathread/blob/master/README.markdown)  for more info.

#####Courseaffils bug fix update
Bugfix for password hashers bug in [django-courseaffils] (https://github.com/ccnmtl/django_courseaffils). Courseaffils admin forms were creating UNI users with '' as unusable password rather than '!'), which triggers a 500 error when that user attempts to login locally instead of just a failed login.