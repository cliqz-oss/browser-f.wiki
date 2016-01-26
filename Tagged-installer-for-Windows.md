How it's work?

Idea taken from Omaha project. It is possible to generate a special area in binary file (this area is part of digital certificate) and put some information into it after digital signing, so this data do not make a sign invalid. This trick used in a lot of software. On installing stage, on of step is checking this area for some information and do something useful, based on it.

How it work in browser-f?

1. Special plugin (DLL) for NSIS, CliqzHelper.dll. Now it have only one function, setBrand. It found tagged area, check by key does any value exist. If yes - it check does distribution file already exist. If file doesn't exist - create a new one and put information from installer into it.
2. cliqz-helpers folder. Contain two files (from Omaha project):
 * certificate_tag.go - adding tagged area into signed installer. GO must be installed and GOROOT environment variable must be declared and point where GO exist. Example of use: "%GOROOT%\bin\go.exe" run certificate_tag.go -set-superfluous-cert-tag=Gact2.0Omaha -padded-length=8206 -out installer_intermediate.exe installer.exe
 * ApplyTag.exe - application for Windows, which searching for tagged area (must exist and be empty) and inject information into it.

How to use?
In our case, after installer created and signed, first need to create the tagged area, and then fill it with template. Example of use can be find in _prepare_template_installer.bat script