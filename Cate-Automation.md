We currently have 4 repositories for Cate for which we have setup automatic builds on travis and appveyor.
Jobs on the build servers are triggers once a git push happens on the respective repository.

* [cate](https://github.com/CCI-Tools/cate) [![GitHub issues](https://img.shields.io/github/issues/CCI-Tools/cate.svg)](https://github.com/CCI-Tools/cate/issues) [![GitHub pull requests](https://img.shields.io/github/issues-pr/CCI-Tools/cate.svg)](https://github.com/CCI-Tools/cate/pulls)
  * build and execute tests, **_NO_** artifacts
    * Linux [![Build Status](https://travis-ci.org/CCI-Tools/cate.svg?branch=master)](https://travis-ci.org/CCI-Tools/cate)
    * Windows last: [![Build status](https://ci.appveyor.com/api/projects/status/leugvo8fq7nx6kym?svg=true)](https://ci.appveyor.com/project/ccitools/cate-core)  master branch: [![Build status](https://ci.appveyor.com/api/projects/status/leugvo8fq7nx6kym/branch/master?svg=true)](https://ci.appveyor.com/project/ccitools/cate-core/branch/master)
  * [Documentation on readthedocs](http://ect-core.readthedocs.io/en/latest/?badge=latest)
    * [![Documentation Status](https://readthedocs.org/projects/ect-core/badge/?version=latest)](https://readthedocs.org/projects/ect-core/builds/)
  * test coverage [![codecov.io](https://codecov.io/github/CCI-Tools/cate/coverage.svg?branch=master)](https://codecov.io/github/CCI-Tools/cate?branch=master)
* [cate-desktop](https://github.com/CCI-Tools/cate-desktop) [![GitHub pull requests](https://img.shields.io/github/issues-pr/CCI-Tools/cate-desktop.svg)](https://github.com/CCI-Tools/cate-desktop/pulls)
  * build and execute tests, **_NO_** artifacts
    * Linux and macOS [![Build Status](https://travis-ci.org/CCI-Tools/cate-desktop.svg?branch=master)](https://travis-ci.org/CCI-Tools/cate-desktop)
    * Windows last: [![Build status](https://ci.appveyor.com/api/projects/status/5fxybbffvfjkdtbk?svg=true)](https://ci.appveyor.com/project/ccitools/cate-desktop) master branch: [![Build status](https://ci.appveyor.com/api/projects/status/5fxybbffvfjkdtbk/branch/master?svg=true)](https://ci.appveyor.com/project/ccitools/cate-desktop/branch/master)
* [cate-conda](https://github.com/CCI-Tools/cate-conda)
  * build conda packages `conda build recipe`
    * Linux and macOS [![Build Status](https://travis-ci.org/CCI-Tools/cate-conda.svg?branch=master)](https://travis-ci.org/CCI-Tools/cate-conda)
    * Windows [![Build status](https://ci.appveyor.com/api/projects/status/oqup2pgne4h9xa4t?svg=true)](https://ci.appveyor.com/project/ccitools/cate-conda)
  * upload conda packages to [Anaconda Cloud](https://anaconda.org/ccitools/dashboard)
    * cate [![Anaconda-Server Badge](https://anaconda.org/ccitools/cate/badges/version.svg)](https://anaconda.org/ccitools/cate)
    * cate-cli [![Anaconda-Server Badge](https://anaconda.org/ccitools/cate-cli/badges/version.svg)](https://anaconda.org/ccitools/cate-cli)
    * cate-util [![Anaconda-Server Badge](https://anaconda.org/ccitools/cate-util/badges/version.svg)](https://anaconda.org/ccitools/cate-util)
* [cate-installer](https://github.com/CCI-Tools/cate-installer)
  * build _custom_ miniconda `constructor installer`, build electron installer `npm dist`
    * Linux and macOS [![Build Status](https://travis-ci.org/CCI-Tools/cate-installer.svg?branch=master)](https://travis-ci.org/CCI-Tools/cate-installer)
    * Windows [![Build status](https://ci.appveyor.com/api/projects/status/sc52gjejowpgmatb/branch/master?svg=true)](https://ci.appveyor.com/project/ccitools/cate-installer/branch/master) 
  * upload miniconda and electron installer to FTP
    * Server : ftp.brockmann-consult.de
    * User : ccitbx
    * Directory : software/${OS}/
  * Manually create release with artifacts and notes on Github:
    * Internal releases [![GitHub release](https://img.shields.io/github/release/CCI-Tools/cate/all.svg)](https://github.com/CCI-Tools/cate/releases)
    * Public releases [![GitHub release](https://img.shields.io/github/release/CCI-Tools/cate.svg)](https://github.com/CCI-Tools/cate/releases)