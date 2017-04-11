### Issue1: What is the difference between Build Solution, Rebuild Solution, and Clean Solution in Visual Studio? When is the appropriate time to use each one of these?
* Build solution will perform an incremental build: if it doesn't think it needs to rebuild a project, it won't. It may also use partially-built bits of the project if they haven't changed (I don't know how far it takes this)
* Rebuild solution will clean and then build the solution from scratch, ignoring anything it's done before.
* Clean solution will remove the build artifacts from the previous build. If there are any other files in the build target directories (bin and obj) they may not be removed, but actual build artifacts are. I've seen behaviour for this vary - sometimes deleting fairly thoroughly and sometimes not - but I'll give VS the benefit of the doubt for the moment :)
 (The links are to the devenv.exe command line switches, but they do the same as the menu items.)

stackoverflow: http://stackoverflow.com/questions/3095901/difference-between-build-solution-rebuild-solution-and-clean-solution-in-visua

### Issue2: Visual Studio 2015 cannot find stdio.h
http://stackoverflow.com/questions/31736361/visual-studio-2015-gives-me-errors-upon-creating-a-simple-test-console-program

https://blogs.msdn.microsoft.com/vcblog/2015/03/03/introducing-the-universal-crt/

### Issue3: PSRP
Powershell

https://github.com/PowerShell/PowerShell

OMI

https://github.com/Microsoft/omi/releases

PSRP

https://github.com/PowerShell/psl-omi-provider

Note: On Windows 8.1 / Windows 2012R2, ensure Visual C++ Redistributable for VS2015 is installed from here

http://download.microsoft.com/download/9/3/F/93FCF1E7-E6A4-478B-96E7-D4B285925B00/vc_redist.x64.exe
