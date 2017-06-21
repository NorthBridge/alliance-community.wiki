```
vagrant@vagrant-ubuntu-trusty-32:~$ python /vagrant/alliance/manage.py migrate
Found a local_settings.py file. OVERRIDING ALL THE THINGS!
Operations to perform:
  Synchronize unmigrated apps: staticfiles, shared, django_extensions, messages
  Apply all migrations: admin, contenttypes, social_auth, auth, sessions
Synchronizing apps without migrations:
  Creating tables...
    Creating table application
    Creating table schedule
    Creating table status
    Creating table campaign
    Creating table event
    Creating table project
    Creating table volunteer
    Creating table team
    Creating table team_volunteer
    Creating table backlog
    Creating table acceptance_criteria
    Creating table estimate
    Creating table team_project
    Running deferred SQL...
  Installing custom SQL...
Running migrations:
  Rendering model states... DONE
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying sessions.0001_initial... OK
  Applying social_auth.0001_initial... OK
  Applying social_auth.0002_add_related_name... OK
  Applying social_auth.0003_alter_email_max_length... OK
  Applying social_auth.0004_auto_20160423_0400... OK
  Applying social_auth.0005_auto_20160727_2333... OK
vagrant@vagrant-ubuntu-trusty-32:~$ 
```