Welcome to the Mycroft wiki!

# Configuration
To set up the project, you will have to install Django and Django REST.
To do this you will probably want to create a _Python Virtual Environment_.

## Prerequisites
The following tools are expected to be installed on the hosting machine.

If building on _Windows_, makes sure to update the _PATH Environment Variable_.
This is usually an option in the installer.

* Python 3.8.1
* Node.js

## Create Virtual Environment
Run `python -m venv venv` in the root-folder of the project.

## Enter Virtual Environment
To enter the virtual environement:
* run `source venv/bin/activate` on **Linux**
* run `"venv/Scripts/activate.bat"` on **Windows**

## Exit Virtual Environment
To exit the virtual environment, run `deactivate`.

## Install Tools

First, enter the virtual environment, then run `pip install -r requirements.txt`.

You are now ready to roll!

# Development
This chapter describes where code should be written.

## Frontend
Frontend code should be written in the `frontend/src`.

## Backend
Backend interfaces should be implemented in different Django apps, not frontend.

# Operations
There are several scripts in the root-folder of the project. This chapter describes what they do.

## run
This script starts the Django server.

## pack
This script packs the frontend using _webpack_. This process combines all dependencies and compiles them to a single file. Whenever the frontend has been updated, this scripts must be run. Note that there is no need to stop the server whilst doing this.

## migrate
This script migrates all current Django-models into actual databases. This effectively runs `makemigrations` and `migrate`. See [documentation](https://docs.djangoproject.com/en/3.0/topics/migrations/).