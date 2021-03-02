# Getting started

## Contents
* [Installation](#installation)
   * [Prerequisites](#prerequisites)
   * [Dependencies](#dependencies)
   * [Installing from source](#installing-from-source)
   * [Installing module dependencies](#installing-module-dependencies)
   * [Updating from source](#updating-from-source)
* [Help](#help)

## Installation

### Prerequisites
Computist requires Python 3.6+. The installation instructions for source installation also uses the Python package manager, PiPI (`pip`). Users installing from source are encouraged to use Virtualenv (`virtualenv`) to create separate instances of the Python environment.

### Dependencies
All 3rd party dependencies must be installed prior to the use of modules that requires them. Module dependencies are not installed by the framework. While modules are reviewed prior to acceptance, users are responsible for anything that happens as a result of installing and using the modules and their dependencies.

### Installing from source
1. Clone the Computist repository.
   * `git clone https://github.com/Janjaya/computist.git`
2. Change into the Recon-ng directory.
   * `cd computist`
3. Install dependencies.
   * `pip install -r REQUIREMENTS`
4. Launch Computist.
   * `./computist`
5. Use the "-h" switch for information on runtime options.
   * `./computist -h`

### Installing module dependencies
To install module dependencies when installing from source:

1. Note dependency names from the Computist framework.
2. Exit Computist.
3. Install the dependencies using pip.
   * e.g. `pip install nltk`
4. Launch Computist.

### Updating from source
To update Computist when installing from source:

1. Change into the Computist directory.
2. Pull the latest changes to the repository.
   * `git pull`
3. Update dependencies.
   * `pip install --upgrade -r REQUIREMENTS`
4. Launch Computist.

## Help
This section will be filled in a future update.