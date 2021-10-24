CentOS and Fedora are both derived from RedHat, and use the rpm type of package management.  Both are supported by the MonoProject and by dotnet directly.  A Fedora version (fedora 33) is used here, with the 'dnf' package manager.

Update all system packages before installing additional software  
  `sudo dnf update`
  
Now install the extra packages required for a DotDevelop build environment.

Get dotnet from (https://docs.microsoft.com/en-gb/dotnet/core/install/linux). Select the architecture you need, and follow the instructions to install the current .NET SDK and Runtimes. Currently (Sep 2021) dotdevelop will *build* with .Net 5.0 host, sdk and runtime installed, but will not run/debug user programs under .Net 5.0. Consequently, use .Net 3.1 as the highest sdk version. Edit the command line to version 3.1 before running the final install command:-  

  `sudo dnf install dotnet-sdk-3.1`

As a check, `dotnet --info` prints:-

    .NET Core SDK (reflecting any global.json):  
    Version: 3.1.413  
    Commit: 8387734958

    Runtime Environment:
     OS Name:     fedora
     OS Version:  33
     OS Platform: Linux
     RID:         fedora.33-x64
     Base Path:   /usr/share/dotnet/sdk/3.1.413/
  
    Host (useful for support):
      Version: 3.1.19
      Commit:  aae002469c
  
    .NET Core SDKs installed:
      3.1.413 [/usr/share/dotnet/sdk]
   
    .NET Core runtimes installed:
      Microsoft.AspNetCore.App 3.1.19 [/usr/share/dotnet/shared/Microsoft.AspNetCore.App]
      Microsoft.NETCore.App 3.1.19 [/usr/share/dotnet/shared/Microsoft.NETCore.App]

  
### Install mono ###  
  
The latest version of mono, which includes msbuild and Roslyn, is in the **preview-focal** repo.  
Go to the mono project preview download website (https://www.mono-project.com/download/preview)  
Follow the instructions given there  __from a root shell__ (repeated here, but check for any recent changes)

    rpmkeys --import "http://pool.sks-keyservers.net/pks/lookup?op=get&search=0x3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF"  
    su -c 'curl https://download.mono-project.com/repo/centos8-preview.repo | tee /etc/yum.repos.d/mono-centos8-preview.repo'  
    dnf update  
    dnf install mono-complete msbuild  
    
mono --version now reports:-  

    Mono JIT compiler version 6.12.0.154 (tarball Fri Sep  3 22:23:25 UTC 2021)  
    Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com  
  
and msbuild -version reports:-  
    
    Microsoft (R) Build Engine version 16.10.1.31701 for Mono  
    Copyright (C) Microsoft Corporation. All rights reserved  
 
Install nuget, fsharp, gtk-sharp2 and libglade2-devel (all of which have mono as a dependency)    
    `dnf install fsharp gtk-sharp2 libglade2-devel`  
   
Install the Development Tools package group  
  `sudo dnf groupinstall "Development Tools" `
  
Also install automake and cmake  
  `sudo dnf install automake cmake`  

It should now be possible to build DotDevelop, so, for a 'clean' download and build of the `main` branch from GitHub, run the following script from a convenient directory  (eg `~/build`)  
  
    #!/bin/sh
    target=dotdevelop
    rm -R -f $target
    git clone -b main https://github.com/dotdevelop/dotdevelop.git $target
    cd $target/
    ./configure --profile=gnome
    make

This should build (with warnings, but no errors), and dotdevelop can be run from the MonoDevelop.exe binary that is produced.  
  
    cd ~/build/dotdevelop/main   
    mono ./build/bin/MonoDevelop.exe --no-redirect  
    
