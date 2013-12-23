### Introduction

1. App applications are Python modules
1. Installation will by via `setuptools`
1. Apps communicate to base framework and other apps via `hooks.txt`
1. Important: DocType names and module names must be unique throughout all apps! So please check existing names before creating new apps / modules / doctypes

### Setting up the Environment

1. Create your environment `bench` folder
1. In bench, you can create a separate folder for each app repository
1. In bench, create a `sites` folder. This is where sites will exist
1. Install `webnotes` and `erpnext`. For develop mode, checkout repositories in `bench` and run `python setup.py develop` in each app.
1. In create `sites/apps.txt` for list of globally installable apps.

### Creating a New App

1. Add setup.py
1. Add MANIFEST.IN
1. Add README
1. Create app folder
1. Add `[app]/__init__.py`
1. Add `[app]/hooks.txt`
1. Add `[app]/modules.txt`. List of modules in the app in code format (lowercase and no spaces)

### Installing for Development

`python setup.py develop`

### Hooks
