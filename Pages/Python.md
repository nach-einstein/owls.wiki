# Concepts

## Basics
* [PEP8](https://www.python.org/dev/peps/pep-0008/) - Python code style guidelines

### Tooling
* **Package Manager**: `pip`

    Debian: `apt-get install python-pip`

* **Virtualenv**: Separate dependencies/version per project; helps reduce
    conflicts, etc.
```
pip: pip install virtualenv
     pip install virtualenvwrapper

setup:
    export WORKON_HOME=$HOME/.virtualenvs >> ~/.profile
    export PROJECT_HOME=<YOUR PROJECT DIR> >> ~/.profile
    source /usr/local/bin/virtualenvwrapper.sh

list projects:
    workon

new project:
    mkproject <PROJECT NAME>

cd to project:
    cdproject <PROJECT NAME>

work on project:
    workon <PROJECT NAME>

deactivate project:
    deactivate

freeze dependencies:
    pip freeze > requirements.txt

install dependencies:
    pip install -r requirements.txt
```


## Decorators
[Introduction to Decorators](http://simeonfranklin.com/blog/2012/jul/1/python-decorators-in-12-steps/)

[Decorators as Classes](http://www.artima.com/weblogs/viewpost.jsp?thread=240808)
