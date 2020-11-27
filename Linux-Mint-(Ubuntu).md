
### Linux Mint Setup
Linux Mint is a popular Ubuntu derivative, but the following notes should apply to any Ubuntu (APT) distribution.
A clean install to a virtual machine has been used (tested with both VirtualBox 6.1.16 and VMware 16.0.0)

Update all system packages before installing any additional software  
    `sudo apt-get upgrade`

Now start setting up the extra packages required for a DotDevelop build environment.
This can be done either with the Synaptic package manager or from a terminal with apt/apt-get

First install the build-essential package  
   `sudo apt-get install build-essential`
  
Additional developer packages are required as follows  
   `sudo apt-get install git autotools-dev autoconf automake cmake intltool`
    
### Install mono ###    
The stable release does not contain msbuild and Roslyn, so the preview-focal repo is needed  
Go to the mono project preview download website (https://www.mono-project.com/download/preview)  
Follow the instructions given there (repeated here, but always check the original)

    sudo apt install gnupg ca-certificates  
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF  
    echo "deb https://download.mono-project.com/repo/ubuntu preview-focal main" | sudo tee /etc/apt/sources.list.d/mono-official-preview.list  
    sudo apt update  
    sudo apt install mono-complete		// includes mono-msbuild and mono-roslyn (the Roslyn compiler)  
    
mono -V now reports:-  

    Mono JIT compiler version 6.12.0.107 (tarball Wed Nov  4 08:33:36 UTC 2020)  
    Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com  
  
and msbuild reports:-  
    
    Microsoft (R) Build Engine version 16.6.0 for Mono  
    Copyright (C) Microsoft Corporation. All rights reserved  
    
Install NuGet package manager, fsharp and gtk-sharp2 (all of which have mono as a dependency)    
    `sudo apt-get install nuget fsharp gtk-sharp2`  
   

This **should** be all that is required to build DotDevelop, so, for a 'clean' download from GitHub and
a build of dotdevelop_oe_8.1.5, run the following script from a convenient directory  
  
    #!/bin/sh
    target=dotdevelop_oe_8.1.5
    rm -R -f $target
    git clone -b $target https://github.com/dotdevelop/dotdevelop.git $target
    cd $target/
    ./configure --profile=gnome
    make

*Some questions...*  
*[building with the packages installed so far results in a number of errors. It seems that fsharpbinding is looking for imported project "/usr/lib/mono/xbuild/Microsoft/VisualStudio/v16.0/FSharp/Microsoft.FSharp.Targets" which is not found.  Is fsharpbinding using the outdated xbuild rather than msbuild?   { Could this be easily fixed? }  
One quick solution is to install monodevelop 7.8.4 from (https://www.monodevelop.com/download), which (like the mono-project) has a debian/ubuntu package for monodevelop (the last version that could be built before MonoDevelop was abandoned).   This has the xbuild package as one of its components, and this allows the dotdevelop build to continue with only 1 error.    
Also, glade-sharp2 is needed for building stetic, but is NOT installed with any of the mono-project packages. Installing monodevelop also seems to fix this issue, which then allows dotdevelop to build Gtk# GUI projects]*  
  
  
Although there is 1 error, this does not prevent dotdevelop being run from the MonoDevelop.exe binary that is produced.  From the 'main' directory run:-  
  ` mono ./build/bin/MonoDevelop.exe --no-redirect` 


### Mint setup for dotdevelop_oe_8.2.6

The 8.2.6 branch has **just** been released (Nov 2020), and some additional dependencies are needed in order to build this.  The main change is that the dotnet platform is required as well as the mono platform used for version 8.1.5
 
Get dotnet from (https://docs.microsoft.com/en-gb/dotnet/core/install/linux).  Select the architecture you need, and follow the instructions to  install the current .NET SDK and Runtimes.  If you need to install any other sdks or runtimes, edit the install command to the required version and rerun.  

As a check, dotnet --info prints:-  

    .NET Core SDK (reflecting any global.json):
     Version:   3.1.404
     Commit:    470f6754b3

    Runtime Environment:
     OS Name:     linuxmint
     OS Version:  20
     OS Platform: Linux
     RID:         linux-x64
     Base Path:   /usr/share/dotnet/sdk/3.1.404/

     Host (useful for support):
      Version: 3.1.10
      Commit:  1721e39439

    .NET Core SDKs installed:
      2.1.811 [/usr/share/dotnet/sdk]
      3.1.404 [/usr/share/dotnet/sdk]

    .NET Core runtimes installed:
      Microsoft.AspNetCore.All 2.1.23 [/usr/share/dotnet/shared/Microsoft.AspNetCore.All]
      Microsoft.AspNetCore.App 2.1.23 [/usr/share/dotnet/shared/Microsoft.AspNetCore.App]
      Microsoft.AspNetCore.App 3.1.10 [/usr/share/dotnet/shared/Microsoft.AspNetCore.App]
      Microsoft.NETCore.App 2.1.23 [/usr/share/dotnet/shared/Microsoft.NETCore.App]
      Microsoft.NETCore.App 3.1.10 [/usr/share/dotnet/shared/Microsoft.NETCore.App]
  
To install additional .NET Core runtimes or SDKs, see (https://aka.ms/dotnet-download)

*Some more questions...*  
*[msbuild is no longer installed as a separate package with dotnet, but instead is called with 'dotnet msbuild', which reports    
    Microsoft (R) Build Engine version 16.7.0+7fb82e5b2 for .NET  
 The dotdevelop 'make' files do not use this, instead relying on the version of msbuild installed with the mono-project system. Is this something that will need to change in the longer term?]*  
