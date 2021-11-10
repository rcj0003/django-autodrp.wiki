## About the dependencies
Obviously, `django-autodrp` requires Django / Django Rest Framework. Optional (but **strongly** recommended) is `dry-rest-framework`.

## Installing
1. Install `django-autodrp` via you preferred process (`pip install django-autodrp` is the typical process for this)
2. Add 'autodrp' to your INSTALLED_APPS in your settings below all the apps you wish to use AutoDRP for (failing to add django-autodrp after the apps that will use it will result in the autoconfiguration of AutoDRP not running).
```python
INSTALLED_APPS = [
  # Django apps / packages
  'all-django-apps',
  # Your apps
  'yourapp'
]
```

```python
INSTALLED_APPS = [
  # Django apps / packages
  'all-django-apps',
  # Your apps
  'yourapp',
  'autodrp', # <- Here (notice its last!)
]
```
3. AutoDRP will now automatically configure the models to use DRY Rest Permissions at runtime.