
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
   
The 8.4.3.12 branch has **just** been released (Dec 2020), and additionally requires the dotnet platform in order to build  
Get dotnet from (https://docs.microsoft.com/en-gb/dotnet/core/install/linux).  Select the architecture you need, and follow the instructions to  install the current .NET SDK and Runtimes.  If you need to install any other sdks or runtimes, edit the install command to the required version and rerun.  

As a check, dotnet --info prints:-  
    
    .NET SDK (reflecting any global.json):
     Version:   5.0.100
     Commit:    5044b93829

    Runtime Environment:
     OS Name:     linuxmint
     OS Version:  20
     OS Platform: Linux
     RID:         linux-x64
     Base Path:   /usr/share/dotnet/sdk/5.0.100/

    Host (useful for support):
      Version: 5.0.0
      Commit:  cf258a14b7

    .NET SDKs installed:
      5.0.100 [/usr/share/dotnet/sdk]

    .NET runtimes installed:
      Microsoft.AspNetCore.App 5.0.0 [/usr/share/dotnet/shared/Microsoft.AspNetCore.App]
      Microsoft.NETCore.App 5.0.0 [/usr/share/dotnet/shared/Microsoft.NETCore.App]

This **should** be all that is required to build DotDevelop, so, for a 'clean' download from GitHub and
a build of dotdevelop_oe_8.4.3.12, run the following script from a convenient directory  
  
    #!/bin/sh
    target=dotdevelop_oe_8.4.3.12
    rm -R -f $target
    git clone -b $target https://github.com/dotdevelop/dotdevelop.git $target
    cd $target/
    ./configure --profile=gnome
    make

This builds with just 1 error (in LibGit2Sharp) which does not prevent dotdevelop being run from the MonoDevelop.exe binary that is produced.  
From the 'main' directory run:-
  `mono ./build/bin/MonoDevelop.exe --no-redirect`


