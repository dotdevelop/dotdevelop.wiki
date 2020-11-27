CentOS and Fedora are both derived from RedHat, and use the rpm type of package management.  Both are supported by the MonoProject and by dotnet directly.  A Fedora version is used here, with the 'dnf' package manager.

Download **Fedora-Workstation-Live-x86_64-33-1.2** from (https://getfedora.org/en/workstation/download/).  This is a live version which can then be used to install manjaro to the VM hard drive.

Upgrade all packages to include updates since the iso  
  `sudo dnf update`

Next, install the Development Tools package group  
  `sudo dnf groupinstall "Development Tools" `
  
Also install cmake  
  `sudo dnf install cmake`  
  
### Install mono ###    
The stable release does not yet (Nov 2020) contain msbuild and Roslyn, so the preview-focal repo is needed  
Go to the mono project preview download website (https://www.mono-project.com/download/preview)  
Follow the instructions given there __from a root shell__ (repeated here, but always check the original!)

    rpm --import "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF"  
    su -c 'curl https://download.mono-project.com/repo/centos8-preview.repo | tee /etc/yum.repos.d/mono-centos8-preview.repo'  
    dnf update  
    dnf install mono-complete		// includes mono-msbuild and mono-roslyn (the Roslyn compiler)  
    
mono -V now reports:-  

    Mono JIT compiler version 6.12.0.107 (tarball Wed Nov  4 08:33:36 UTC 2020)  
    Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com  
  
and msbuild reports:-  
    
    Microsoft (R) Build Engine version 16.6.0 for Mono  
    Copyright (C) Microsoft Corporation. All rights reserved  
    
Install NuGet package manager, fsharp and gtk-sharp2 (all of which have mono as a dependency)    
    `dnf install nuget fsharp gtk-sharp2`  
   

This **should** be all that is required to build DotDevelop, so, for a 'clean' download from GitHub and
a build of dotdevelop_oe_8.1.5, run the following script from a convenient directory  
  
    #!/bin/sh
    target=dotdevelop_oe_8.1.5
    rm -R -f $target
    git clone -b $target https://github.com/dotdevelop/dotdevelop.git $target
    cd $target/
    ./configure --profile=gnome
    make
  
  
This should build with just 1 error, which does not prevent dotdevelop being run from the MonoDevelop.exe binary that is produced.  From the 'main' directory run:-  
  `mono ./build/bin/MonoDevelop.exe --no-redirect` 



### Fedora setup for dotdevelop_oe_8.2.6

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


It should now be possible to build DotDevelop, so, for a 'clean' download from GitHub and a build of dotdevelop_oe_8.2.6, run the following script from a convenient directory  
  
    #!/bin/sh
    target=dotdevelop_oe_8.2.6
    rm -R -f $target
    git clone -b $target https://github.com/dotdevelop/dotdevelop.git $target
    cd $target/
    ./configure --profile=gnome
    make

*[ However... there are still a few errors. GladeSharp (glade-sharp.dll) can't be found. It isn't supplied with gtk-sharp-2 now, but can be manually added to /usr/lib/mono/gac from monodevelop.  Is there a better/proper way to do this? ]*
