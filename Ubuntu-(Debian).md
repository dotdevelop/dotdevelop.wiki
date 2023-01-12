
### Ubuntu/Debian/Mint Setup
Ubuntu is one of the most popular Debian derivatives, but the following notes should apply to any APT-based distribution.  They have been tested on Debian 10, Debian 11, Ubuntu 20.04 (LTS), Ubuntu 21.04, and Linux Mint, using a minimal install in each case.  

The instructions below follow the Continuous Integration (CI) workflow  (https://github.com/dotdevelop/dotdevelop/blob/main/.github/workflows/monodevelop.yml) which is based on Ubuntu 20.04 (LTS).  This is very silimar to another detailed document at [Building.md](https://github.com/dotdevelop/dotdevelop/Building.md)

Update all system packages before installing additional software  
    `sudo apt-get upgrade`

Now install the extra packages required for a DotDevelop build environment.  

Get dotnet from (https://docs.microsoft.com/en-gb/dotnet/core/install/linux).  Select the architecture you need, and follow the instructions to  install the current .NET SDK and Runtimes.  Currently (Jan 2023) dotdevelop will build and run with up to net6.0 installed, so, for example (if all .netcore Sdks are required) -  

    sudo apt-get install -y dotnet-sdk-6.0  
    sudo apt-get install -y dotnet-sdk-5.0  
    sudo apt-get install -y dotnet-sdk-3.1  

As a check, `dotnet --info` prints:-   

    .NET SDK (reflecting any global.json):
     Version:   6.0.403
     Commit:    2bc18bf292
    
    Runtime Environment:
     OS Name:     ubuntu
     OS Version:  20.04
     OS Platform: Linux
     RID:         ubuntu.20.04-x64
     Base Path:   /usr/share/dotnet/sdk/6.0.403/
    
    global.json file:
      Not found
    
    Host:
      Version:      6.0.11
      Architecture: x64
      Commit:       943474ca16
    
    .NET SDKs installed:
      3.1.425 [/usr/share/dotnet/sdk]
      5.0.408 [/usr/share/dotnet/sdk]
      6.0.403 [/usr/share/dotnet/sdk]
    
    .NET runtimes installed:
      Microsoft.AspNetCore.App 3.1.31 [/usr/share/dotnet/shared/Microsoft.AspNetCore.App]
      Microsoft.AspNetCore.App 5.0.17 [/usr/share/dotnet/shared/Microsoft.AspNetCore.App]
      Microsoft.AspNetCore.App 6.0.11 [/usr/share/dotnet/shared/Microsoft.AspNetCore.App]
      Microsoft.NETCore.App 3.1.31 [/usr/share/dotnet/shared/Microsoft.NETCore.App]
      Microsoft.NETCore.App 5.0.17 [/usr/share/dotnet/shared/Microsoft.NETCore.App]
      Microsoft.NETCore.App 6.0.11 [/usr/share/dotnet/shared/Microsoft.NETCore.App]
    
    Download .NET:
         https://aka.ms/dotnet-download


 ### Install mono ###    
The latest version of mono, which includes msbuild and Roslyn, is in the **preview-focal** repo  
Go to the mono project preview download website (https://www.mono-project.com/download/preview)  
Follow the instructions given there (repeated here, but check for any recent changes)  

    sudo apt install gnupg ca-certificates  
    sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF  
    echo "deb https://download.mono-project.com/repo/ubuntu preview-focal main" | sudo tee /etc/apt/sources.list.d/mono-official-preview.list  
    sudo apt update  
    sudo apt install mono-complete ca-certificates-mono  
    
mono --version now reports:-  

    Mono JIT compiler version 6.12.0.147 (tarball Wed July 14 08:46:29 UTC 2021)  
    Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com  
  
and msbuild -version reports:-  
    
    Microsoft (R) Build Engine version 16.10.1 for Mono  
    Copyright (C) Microsoft Corporation. All rights reserved  
    
Install nuget, fsharp,gtk-sharp2 and libglade2.0-cil-dev (all of which have mono as a dependency)   
    `sudo apt-get install nuget fsharp gtk-sharp2 libglade2.0-cil-dev`  
   
Install the `build-essential` package  
   `sudo apt-get install build-essential`
  
and the following developer packages  
   `sudo apt-get install git autotools-dev autoconf automake cmake intltool`
    
This should be all that is required to build DotDevelop, so, for a 'clean' download from GitHub and
a build of the current `main` branch of dotdevelop, run the following script from a convenient directory (eg `~/build`)  

    #!/bin/sh
    target=dotdevelop
    rm -R -f $target
    git clone -b main https://github.com/dotdevelop/dotdevelop.git $target
    cd $target/
    ./configure --profile=gnome
    make
    
This should build (with warnings but no errors), and dotdevelop can be run from the MonoDevelop.exe binary that is produced.  
  
    cd ~/build/dotdevelop/main  
    mono ./build/bin/MonoDevelop.exe --no-redirect 

**Running DotDevelop with .NET6.0+ installed**

With dotnet-sdk-6.0+ installed, the following error occurs:-  

"MSB4236 WorkloadAutoImportPropsLocator could not be found".  

This is described by  [this issue](https://github.com/dotnet/sdk/issues/17461) with the following workaround:-   

Set the environment variable `MSBuildEnableWorkloadResolver=false` prior to starting monodevelop  

eg, in a terminal, before starting dotdevelop as above...   
  
    export MSBuildEnableWorkloadResolver=false
    mono ./main/build/bin/MonoDevelop.exe --no-redirect 


  
 
  
