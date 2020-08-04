# How to migrate from python 3.7 to python 3.8

This guide assumes that:
 
- You use brew for managing pyenv
- You use pyenv for managing python versions

## Verify you checked out last master commit of nestor-api
This is important as it ensures you have correct `.python-version` and `Pipfile.lock` in order to install the right dependencies.

## Upgrade  pyenv CLI to the last version
```bash
brew upgrade pyenv 
```
This will install the last version of `pyenv` (currently 1.2.20). It will allow you to have a fresh list of available python versions.

## Install python in its last version
```bash 
pyenv install 3.8.5
```
Last version is currently 3.8.5, the one we will use for Nestor

## Clean local dependencies to prevent errors
Go to the folder `/Users/<your_user>/.local/share/virtualenvs/` and then delete the folder `nestor-api-<some_random_string>` in which your project dependencies are installed.

## Fresh install project dependencies
```bash 
pipenv sync --dev
```
You should be good with a brand new environment ! Enjoy !