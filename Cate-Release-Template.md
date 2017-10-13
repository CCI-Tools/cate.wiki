Create an issue named "Release {version}" and use this template:

---

- [ ] Make sure [cate/CHANGES.md](https://github.com/CCI-Tools/cate/blob/master/cate/CHANGES.md) is complete
- [ ] Make sure [cate-desktop/CHANGES.md](https://github.com/CCI-Tools/cate/blob/master/cate-desktop/CHANGES.md) is complete
- [ ] Fix version number in [cate/version.py](https://github.com/CCI-Tools/cate/blob/master/cate/version.py) 
- [ ] Adapt version number refs in [cate-conda](https://github.com/CCI-Tools/cate-conda), commit + push. As commit message use "{version}, b{build-no}". This will deploy `cate-cli` to Anaconda Cloud, channel `ccitools`. 
- [ ] Once `cate-cli` is available in Anaconda channel, adapt version number refs in [cate-conda](https://github.com/CCI-Tools/cate-conda), commit + push. As commit message use "{version}, b{build-no}". This will copy installers to `ftp.brockmann-consult.de`, user `ccitbx`. 
- [ ] Draft a new release on [cate/releases](https://github.com/CCI-Tools/cate/releases). Reuse name, tag, and text of previous release as template. Tag name must be "v{version}".
- [ ] Upload installers to draft release.
- [ ] Release.
- [ ] Adapt docs to current version number in web page [cci-tools.github.io](http://cci-tools.github.io)
- [ ] Adapt [cate/doc](https://github.com/CCI-Tools/cate/blob/master/doc) to current version number with special care on [user_manual/um_setup.rst](https://github.com/CCI-Tools/cate/blob/master/doc/source/user_manual/um_setup.rst). 

---

Note that it is ok to change [cate/doc](https://github.com/CCI-Tools/cate/blob/master/doc) after the release as it should refer to the latest, recent cate release. Any `cate/doc` updates that refer to not-yet-released changes should be made on an extra doc branch.


