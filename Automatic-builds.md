We currently have 4 repositories for Cate for which we have setup automatic builds on travis and appveyor.
Jobs on the build servers are triggers once a git push happens on the respective repository.

* [cate-core](https://github.com/CCI-Tools/cate-core)
  * build and execute tests
  * **_NO_** artifacts
  * Travis [![Build Status](https://travis-ci.org/CCI-Tools/cate-core.svg?branch=master)](https://travis-ci.org/CCI-Tools/cate-core)
  * AppVeyor
* [cate-desktop](https://github.com/CCI-Tools/cate-desktop)
  * build and execute tests
  * **_NO_** artifacts
  * Travis
  * AppVeyor
* [cate-conda](https://github.com/CCI-Tools/cate-conda)
  * build conda package `conda build recipe`
    * Travis [![Build Status](https://travis-ci.org/CCI-Tools/cate-conda.svg?branch=master)](https://travis-ci.org/CCI-Tools/cate-conda)
    * AppVeyor [![Build status](https://ci.appveyor.com/api/projects/status/oqup2pgne4h9xa4t?svg=true)](https://ci.appveyor.com/project/ccitools/cate-conda)
  * upload conda packages to [anaconda](https://anaconda.org/ccitools/dashboard)
    * cate [![Anaconda-Server Badge](https://anaconda.org/ccitools/cate/badges/version.svg)](https://anaconda.org/ccitools/cate)
    * cate-cli [![Anaconda-Server Badge](https://anaconda.org/ccitools/cate-cli/badges/version.svg)](https://anaconda.org/ccitools/cate-cli)
    * cate-util [![Anaconda-Server Badge](https://anaconda.org/ccitools/cate-util/badges/version.svg)](https://anaconda.org/ccitools/cate-util)
* [cate-installer](https://github.com/CCI-Tools/cate-installer)
  * build _custom_ miniconda `constructor installer`
  * build electron installer `npm dist`
    * Travis
    * AppVeyor
  * upload cate-core installer to FTP
  * upload electron installer to FTP
 