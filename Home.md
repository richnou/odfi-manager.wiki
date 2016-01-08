The ODFI manager is a simple TCL tool, that can clone repositories registered in a configuration file.
Each installed repository is a folder called "module".

The Manager can then produce an environment configuration for all the modules, and load it in the current console instance.

## Getting Started

To start using the package manager, follow the steps:

- Install system packages
- Clone the manager
- Load the environment in your console
- Make it available on your path if required

### Requirements

To install the package manager, you will need: 

- TCL 8.5 at least
- The itcl extension    
- GIT

On Debian/Ubuntu:

    apt-get install tcl8.5
    apt-get install itcl3
    apt-get install git
    

### Installation

To install the package manager, first clone the sofware:

  git clone https://github.com/richnou/odfi-manager.git

A few other TCL modules are required for the basic operation, but they will be cloned by the tool if not already present

To test functionality, you can list the modules present in the default configuration:

    odfi-manager/bin/odfi --info

Note that you do not need to add the _bin/_ folder to your path, this will be done when you load the environment.


### Load the environment

Now, every time you need to use the modules installed in the manager, you can source a bash script:

    source odfi-manager/setup.linux.bash (adapt the path to the setup.linux.bash depending on your current working folder)

If you want to see the modifications made to the environment, or if you think an error might have occurred during environment loading, use the following commmand:

    odfi-manager/setup.linux.bash --debug

### Daily Usage

To use ODFI on a daily basis, you can load the setup script every time you open a bash console, or add the source command to your bashrc/bash_profile.

Please beware that some installed modules might modify your environment quite strongly and disturb other applications.

## Module Installation

See module documentation

## Update Modules

For the moment, the manager relies on GIT for updates.
Calling the manager with the --update switch will update the manager usign git, and do the same for all modules:

    odfi --update



