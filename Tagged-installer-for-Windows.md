### How it's work?
Idea taken from Omaha project. It is possible to create a special area in signed binary file (this area will be a part of digital certificate) and put information into it, so this data will not brake a digital sign. This trick used in a lot of software. On installing stage just read this information and do smth. useful with it.

### How it work in browser-f?
Contain of two part. First one - add this tagged area into installer (binary file). Another - read this information on install stage.

1. cliqz-helpers folder. Contain two files (from Omaha project):
 * certificate_tag.go certificate_tag.go - script from Omaha project (https://github.com/google/omaha/blob/master/common/certificate_tag/certificate_tag.go). Used for prepare empty tagged area in binary file with digital signature. Later this area can be filled with any usefull information (look at ApplyTag.exe). Usage: `go.exe run certificate_tag.go -set-superfluous-cert-tag=Gact2.0Omaha -padded-length=8206 -out out_name.exe input_file.exe`

 * ApplyTag.exe - this is part of Omaha project (https://github.com/google/omaha), simple console application for injecting data into binary file, which must be signed and must have special area for data injection. We are decide to use data in inject area in next format: key1=value1&key2=value2&... Usage: `ApplyTag.exe binary_for_inject.exe result_binary.exe "inject=data"`

2. Special DLL plugin for NSIS, CliqzHelper.dll. Now it have only one function, setBrand. Expect two parameters, install directory and key name, where from get a branding value. If branding value exist and previous file doesn't exist ($INSTALL_DIR/defaults/pref/distribution.js) this information will be saved into this file.
 
### How to use?
In our case, after installer created and signed, first create the tagged area, and then fill it with template value (brand=XXXXXXXXXX). Example of use can be find in _prepare_template_installer.bat script