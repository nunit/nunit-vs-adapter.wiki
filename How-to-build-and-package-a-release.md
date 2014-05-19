Introduction
------------
There are two purposes for building the adapter, one is for creating the packages for a  release - which is what this page is about, the other is for creating whatever you need for debugging or testing purposes.  For the latter, see [How to build and debug the adapter]

The procedure described here is for those people who need to release a new version of the adapter.

Preparing the source code
-------------------------

#### Versioning
The version numbers follow the basic principles of [semantic versioning]. 
(The fourth number is used for debug versions under development, and will always be 0 for release versions.)

The version numbers have to be edited in the following files, and should match:

* **Assemblyinfo.cs**,  found in the NUnitTestAdapter project
-- change both file and assembly version number
* **source.extensions.vsixmanifest**, found under the NUnitTestAdapterInstall project
-- change Version tag
* **nunit-vs-adapter.build**, found under the Solution Items folder. -- change the version number, but only use the two first digits.
* **license.rtf**, found under the NUNitTestAdapterInstall project.  If the major/minor number has changed, update that here, 2nd line. If year is changed, update copyright years accordingly. 


Build
-----
Build a release version, AnyCPU.



Packaging
------

Use NAnt and use the package target
```
NAnt package
```
Run this from the solutionroot folder

The resulting files can be found in the "package" folder.

The four files of interest is:
**NUnitVisualStudioTestAdapter-1.1.vsix**  This is the extension for Visual Studio, which is to be uploaded to the [Visual Studio Gallery]. 

**NUnitVisualStudioTestAdapter-1.1.zip**  This is a zipped package for use with TFS Server Builds when you don't use the NuGet package in your solution. See  [this blog] for more inforamtion. 
**NUnitVisualStudioTestAdapter-1.1.nupkg** This is the NuGet package, which is uploaded to [Nuget for the adapter]
**NUnitVisualStudioTestAdapterAndFramework-1.1.nupkg** This is a NuGet package which includes the NUnit 2.6.3 framework, uploaded to [Nuget for the adapter with framework]   



Prerequisites
-----
1. **Visual Studio 2013**
You need Visual Studio 2013.  We use the ultimate edition, but it should be enough with the premium edition.  (I will probably work with both the Pro or the Express editions too, but we haven't tried them).  The latest 1.1 version is built using Update 2 RC. 

1. **Visual Studio 2013 SDK**  
You need this to work with the vsix.  Download from <http://www.microsoft.com/en-us/download/details.aspx?id=40758>

1. **NAnt**
Download from <http://nant.sourceforge.net/>.  We use the 0.92 version.

1. **Nuget**
You need the nuget.exe in your path.  Download the exe from <http://nuget.codeplex.com/downloads/get/784779>.  We use the 2.8 version

1. **VS2012 Testplatform object model**
You need to have this around, the adapter and the testproject refers to this.  The easist way to get it, is to have VS2012 installed and get it from there. 
It is located at a location similar to "C:\Program Files (x86)\Microsoft Visual Studio 11.0\Common7\IDE\CommonExtensions\Microsoft\TestWindow" and is named Microsoft.VisualStudio.TestPlatform.ObjectModel.dll
1. 1. You might need to fix up these references if the locations doesn't match what has been used.


Documentation
------
The adapter relase notes should be updated.  The file can be found in the github wiki repository (<https://github.com/nunit/nunit-vs-adapter.wiki.git>), and the file is named **vsTestAdapterReleaseNotes.html**









[semantic versioning]:http://semver.org/
[Visual Studio Gallery]:http://visualstudiogallery.msdn.microsoft.com/6ab922d0-21c0-4f06-ab5f-4ecd1fe7175d
[Nuget for the adapter]:http://www.nuget.org/packages/NUnitTestAdapter/
[Nuget for the adapter with framework]:http://www.nuget.org/packages/NUnitTestAdapter.WithFramework/
