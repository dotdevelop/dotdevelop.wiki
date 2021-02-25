
### Linux Mint Setup
Linux Mint is a popular Ubuntu derivative, but the following notes should apply to any Ubuntu (APT) distribution.
A clean install to a virtual machine has been used (tested with both VirtualBox 6.1.16 and VMware 16.0.0)

Update all system packages before installing additional software  
    `sudo apt-get upgrade`

Now install the extra packages required for a DotDevelop build environment.

Install the `build-essential` package  
   `sudo apt-get install build-essential`
  
Additional developer packages are required as follows  
   `sudo apt-get install git autotools-dev autoconf automake cmake intltool`
    
### Install mono ###    
The stable release now includes msbuild and Roslyn, so the preview-focal repo is no longer needed  
Go to the mono project preview download website (https://www.mono-project.com/download/stable)  
Follow the instructions given there (repeated here, but check for any changes)  

    sudo apt install gnupg ca-certificates  
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF  
    echo "deb https://download.mono-project.com/repo/ubuntu stable-focal main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list  
    sudo apt update  
    sudo apt install mono-complete		// includes mono-msbuild and mono-roslyn (the Roslyn compiler)  
    
mono -V now reports:-  

    Mono JIT compiler version 6.12.0.107 (tarball Wed Nov  4 08:33:36 UTC 2020)  
    Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com  
  
and msbuild reports:-  
    
    Microsoft (R) Build Engine version 16.6.0 for Mono  
    Copyright (C) Microsoft Corporation. All rights reserved  
    
Install fsharp,gtk-sharp2 and libglade2.0-cil-dev (all of which have mono as a dependency)    
    `sudo apt-get install fsharp gtk-sharp2 libglade2.0-cil-dev`  
   
The dotdevelop `main` branch is the current working branch, and requires the dotnet platform in order to build it.  
  
Get dotnet from (https://docs.microsoft.com/en-gb/dotnet/core/install/linux).  Select the architecture you need, and follow the instructions to  install the current .NET SDK and Runtimes.  Currently (Feb 2021) `dotdevelop` does not work with .Net 5.0, so use .Net 3.1 as the highest version.  Edit the command line to version 3.1 before running the final install command:-  
   `sudo apt-get install -y dotnet-sdk-3.1`    

As a check, dotnet --info prints:-  
    
    .NET Core SDK (reflecting any global.json):
     Version:   3.1.405
     Commit:    3fae16e62e

    Runtime Environment:
     OS Name:     linuxmint
     OS Version:  20
     OS Platform: Linux
     RID:         linux-x64
     Base Path:   /usr/share/dotnet/sdk/3.1.405/

    Host (useful for support):
      Version: 3.1.11
      Commit:  f5eceb8105

    .NET Core SDKs installed:
      3.1.405 [/usr/share/dotnet/sdk]

    .NET Core runtimes installed:
      Microsoft.AspNetCore.App 3.1.11 [/usr/share/dotnet/shared/Microsoft.AspNetCore.App]
      Microsoft.NETCore.App 3.1.11 [/usr/share/dotnet/shared/Microsoft.NETCore.App]

    To install additional .NET Core runtimes or SDKs:
      https://aka.ms/dotnet-download

This **should** be all that is required to build DotDevelop, so, for a 'clean' download from GitHub and
a build of the current ``main`` branch of dotdevelop, run the following script from a convenient directory  

    #!/bin/sh
    target=dotdevelop
    rm -R -f $target
    git clone -b main https://github.com/dotdevelop/dotdevelop.git $target
    cd $target/
    ./configure --profile=gnome
    make

This should build with no errors, and dotdevelop can be run from the MonoDevelop.exe binary that is produced.  
  
    cd dotdevelop/main   
    mono ./build/bin/MonoDevelop.exe --no-redirect  
    
There is still an issue with the Version Control.Git Extension, so disable this (Tools=>Extensions=>VersionControl=>Git support) until this is fixed  



