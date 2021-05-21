# Makefile functions 
The Procursus `Makefile` has some useful functions defined.

## GITHUB_ARCHIVE
Fetches an archive from GitHub.

Parameters:

Index	|Required	|Description
|---|---|---|
1	|yes	|GitHub user or organisation that owns the repository
2	|yes	|the repository to create the archive from, is used as the tarball filename unless parameter 5 is specified
3	|yes	|the version to append the tarball filename
4	|yes	|tag, commit or branch to archive
5	|no	|tarball firename to use if it should be different than the repository specified in parameter 3

----
**Tag example:**

```makefile
APPUNINST_VERSION := 1.0.0

$(call GITHUB_ARCHIVE,quiprr,appuninst,$(APPUNINST_VERSION),v$(APPUNINST_VERSION))

# URL:     https://github.com/quiprr/appuninst/archive/v1.0.0.tar.gz
# tarball: $(BUILD_SOURCE)/appuninst-1.0.0.tar.gz
```

**Commit example:**
```makefile
ZBRFIRMWARE_COMMIT  := e4b7cf07bb491ecdbf08519063d7a9fa16aefdb8

$(call GITHUB_ARCHIVE,zbrateam,Firmware,$(ZBRFIRMWARE_COMMIT),$(ZBRFIRMWARE_COMMIT))

# URL:     https://github.com/zbrateam/Firmware/archive/e4b7cf07bb491ecdbf08519063d7a9fa16aefdb8.tar.gz
# tarball: $(BUILD_SOURCE)/Firmware-e4b7cf07bb491ecdbf08519063d7a9fa16aefdb8.tar.gz
```

**Branch example:**
```
$(call GITHUB_ARCHIVE,tihmstar,jssy,master,master)

# URL:     https://github.com/tihmstar/jssy/archive/master.tar.gz
# tarball: $(BUILD_SOURCE)/jssy-master.tar.gz
```

**Different tarball name example:**
```
GHOSTBIN_COMMIT   := 0e0a3b72c3379e51bf03fe676af3a74a01239a47

$(call GITHUB_ARCHIVE,DHowett,spectre,v$(GHOSTBIN_COMMIT),$(GHOSTBIN_COMMIT),ghostbin)

# URL:     https://github.com/DHowett/spectre/archive/0e0a3b72c3379e51bf03fe676af3a74a01239a47.tar.gz
# tarball: $(BUILD_SOURCE)/ghostbin-v0e0a3b72c3379e51bf03fe676af3a74a01239a47.tar.gz
```