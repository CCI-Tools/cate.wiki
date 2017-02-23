
Python API only
===============
   
For the Python API only, we distribute cate-core to conda / pip(?) host so that users can install Cate using::

    $ pip install cate-core  

or::

    $ conda install cate-core  
   
Developers should always be able to get the latest version and install from sources::

    $ git clone https://github.com/CCI-Tools/cate-core.git
    $ cd cate-core
    $ python setup.py install
   

GUI Installer
=============   
   
Setup resources, for each platform:

1. Create Python resources
  * Execute platform *Python install script* that creates an isolated miniconda env, see .travis.yml, including all dependencies (including test dependencies).
  * Call ``python setup.py install``
  * Perform unit-level tests, incl. CLI tests
  * Uninstall test dependencies from isolated miniconda env
2. Create Electron resources 
  * use a web packager like *webpack*, https://github.com/webpack/webpack (recommended by most JS developers)
  * use the electron packager https://github.com/electron-userland/electron-packager
    * Using a Docker container, https://www.docker.com/
    * For Windows, we could use NullSoft Install System, http://nsis.sourceforge.net/Main_Page