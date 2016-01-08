The ODFI manager is a simple TCL tool, that can clone repositories registered in a configuration file.
Each installed repository is a folder called "module".

The Manager can then produce an environment configuration for all the modules, and load it in the current console instance.

## Getting Started

    Test

    
### Requirements
To install the package manager, you will need: 

- TCL 8.5 at least, and the itcl extension    
- GIT

On Debian/Ubuntu:

    apt-get install tcl8.5
    apt-get install itcl3
    apt-get install git
    

### Installation

To install the package manager, first clone the sofware:

  git clone https://github.com/richnou/odfi-manager.git

A few other TCL modules are required for the basic operation, but they will be cloned by the tool if not already present

### Load the environment

Now, every time you need to use the modules installed in the manager, you can source a bash script:

  source odfi-manager/setup.linux.bash


