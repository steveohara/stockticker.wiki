### Some History

Stock Ticker is written using Visual Basic 6 (VB6) which was introduced in 1998 and 
is still used by millions of people (perhaps unknowingly) in corporate applications that were 
built over the past 25 years to serve needs that have never changed i.e. a Desktop application that 
fronts a database or some other resource.
The scripting behind Office applications is VBA (a dialect of VB) so the language itself lives on.

It's because of the sheer scale of applications that depend on the VB6 runtime (`msvbvm60.dll`) 
that is has been shipped as part of the standard Windows installation since the early 2000's and shows
no sign of being retired. It's a 32bit application so at some point, Microsoft will get tired of
keeping the WOW64 emulator going, but I don't imagine it will anytime soon.

I built an installer for Stock Ticker 20 years ago using the beautiful InstallJammer (TCL based omni-installer)
which is still available for the curious in the `installer` folder; this installed the VB runtime and any 
associated OCX/DLLs that were required but after a bit of a clear out over 10 years ago, the application
doesn't require anything that isn't already embedded in Windows.

### How to Install
**The simple truth is, that in 2023, you don't need to install anything!**

All you need to do is download the executable from the `releases` folder and run it.

You will need to run it as Administrator if you want to save/restore your data and settings. This is because 
the app calls the shell `regdit` executable to do the heavy lifting and that elevated privileges. 

