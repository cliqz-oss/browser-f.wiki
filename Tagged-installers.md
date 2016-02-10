### How it works on Windows?
Idea taken from Omaha project. It is possible to create a special area in signed binary file (this area will be a part of digital certificate) and put information into it, so modifying this data will not brake a digital signature. This trick used in a lot of software. On installing stage just read this information and do smth. useful with it.

### CLIQZ browser specific
Job consists of two parts. First one - add this tagged area into installer (binary file). Another - read this information during install stage.

1. cliqz-helpers folder. Contains two files (from Omaha project):
 * certificate_tag.go - script from Omaha project (https://github.com/google/omaha/blob/master/common/certificate_tag/certificate_tag.go). Used to prepare empty tagged area in binary file with digital signature. Later this area can be filled with any useful information (look at ApplyTag.exe). Usage: `go.exe run certificate_tag.go -set-superfluous-cert-tag=Gact2.0Omaha -padded-length=8206 -out out_name.exe input_file.exe`

 * ApplyTag.exe - this is also part of Omaha project (https://github.com/google/omaha), simple console application for injecting data into binary file, which must be signed and must have special area prepared for data injection. We decided to store data in the next format: `key1=value1&key2=value2&...` Usage: `ApplyTag.exe binary_for_inject.exe result_binary.exe "inject=data"`

2. Special DLL plugin for NSIS, CliqzHelper.dll. Now it has only one function, `setBrand`. Expects two parameters: install directory and key name to get branding value from. If branding value exists and previous file doesn't exist (`$INSTALL_DIR/defaults/pref/distribution.js`), this information will be saved into this file.

### How to use?
In our case, after installer is created and signed, first create the tagged area, and then fill it with template value (`brand=XXXXXXXXXX`). Example of usage can be fond in `_prepare_template_installer.bat` script.

### CLIQZ for MacOS

Tag is written to two places: `Info.plist` bundle metadata file as `CQZDistributionTag` string property, and to `Contents/Resources/defaults/pref/distribution.js` pref file under `extensions.cliqz.currentDistribution` key.
This is done by `browser_installer/tag_macos_bundle.py` in `cliqz/concept-space.git` repo.
Bundle metadata portion is intended to be used to get the tag of CURRENTLY running copy. Pref file is automatically executed by browser, and preference is then copied by CLIQZ extension in order to survive update or reinstallation of differently tagged distribution.