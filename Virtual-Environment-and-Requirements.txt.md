## Why use a Virtual Environment?
A virtual environment is a tool for developers to easily track dependencies for a specific project. This helps you avoid dependency conflicts with other projects on your system

### VENV Getting Started
[Documentation](https://packaging.python.org/guides/installing-using-pip-and-virtual-environments/)  
1. Install(Linux)  
`python3 -m pip install --user virtualenv`  
2. Create env within project directory  
`python3 -m venv [env_name]`

### VENV Usage
* Start env(Linux)  
`source ./[env_name]/bin/activate`
* Leave env  
`deactivate`
* Confirm location  
`which python`
* Include the venv in your `.gitignore` file
## This is where `requirements.txt` comes in
We want to install our packages while the venv is active. That way you can use `pip freeze` to list the dependencies needed for just that project.

### Generating `requirements.txt`
`pip freeze > requirements.txt`  
This takes all the packages tracked by pip in the venv and lists them in 'requirements.txt`. The venv must be activated.

### Installing packages from `requirements.txt`
Let's say you clone a repo with a `requirements.txt` file. You can install the packages listed in that file with  
`pip install -r requirements.txt`  
It is best practice to do this while your venv is activated, so that you don't use the global pip.

#### Extra
https://medium.com/@jtpaasch/the-right-way-to-use-virtual-environments-1bc255a0cba7
