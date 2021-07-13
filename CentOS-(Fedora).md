CentOS and Fedora are both derived from RedHat, and use the rpm type of package management.  Both are supported by the MonoProject and by dotnet directly.  A Fedora version (fedora 33) is used here, with the 'dnf' package manager.

Update all system packages before installing additional software  
  `sudo dnf update`

Next, install the Development Tools package group  
  `sudo dnf groupinstall "Development Tools" `
  
Also install cmake  
  `sudo dnf install cmake`  
  
### Install mono ###    
The stable release now includes msbuild and Roslyn, so the preview-focal repo is no longer needed  
Go to the mono project preview download website (https://www.mono-project.com/download/stable)  
Follow the instructions given there __from a root shell__ (repeated here, but check for any changes)

    rpm --import "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF"  
    su -c 'curl https://download.mono-project.com/repo/centos8-stable.repo | tee /etc/yum.repos.d/mono-centos8-stable.repo'  
    dnf update  
    dnf install mono-complete		// includes mono-msbuild and mono-roslyn (the Roslyn compiler)  
    
``mono -V`` now reports:-  

    Mono JIT compiler version 6.12.0.147 (tarball Mon Jul 12 08:22:37 UTC 2021)  
    Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com  
  
and ``msbuild -version`` reports:-  
    
    Microsoft (R) Build Engine version 16.10.1 for Mono  
    Copyright (C) Microsoft Corporation. All rights reserved  
    
Install fsharp,gtk-sharp2 and libglade2-devel (all of which have mono as a dependency)    
    `dnf install fsharp gtk-sharp2 libglade2-devel`  
   
The dotdevelop `main` branch is the current working branch, and requires the dotnet platform in order to build it.  
 
Get dotnet from (https://docs.microsoft.com/en-gb/dotnet/core/install/linux).  Select the architecture you need, and follow the instructions to  install the current .NET SDK and Runtimes.  Currently (Jul 2021) `dotdevelop` can be built (and run) with dotnet-sdk-5.0 and dotnet-sdk-3.1 installed, but fails with any dotnetcore/netstandard projects if dotnet-sdk-5.0 is installed.  Either remove sdk-5.0 specifically (``dnf remove dotnet-sdk-5.0``) or only install .Net Sdk 3.1 as the highest version:-  
   `sudo dnf install dotnet-sdk-3.1`  

As a check, ``dotnet --info`` prints:-  

    .NET Core SDK (reflecting any global.json):
     Version:   3.1.410
     Commit:    db62c6bbbb

    Runtime Environment:
     OS Name:     fedora
     OS Version:  33
     OS Platform: Linux
     RID:         fedora.33-x64
     Base Path:   /usr/share/dotnet/sdk/3.1.410/

    Host (useful for support):
  Version: 5.0.7
  Commit:  556582d964

    .NET Core SDKs installed:
      3.1.410 [/usr/share/dotnet/sdk]

    .NET Core runtimes installed:
      Microsoft.AspNetCore.App 3.1.16 [/usr/lib64/dotnet/shared/Microsoft.AspNetCore.App]
      Microsoft.NETCore.App 3.1.16 [/usr/lib64/dotnet/shared/Microsoft.NETCore.App]

    To install additional .NET Core runtimes or SDKs:
      https://aka.ms/dotnet-download

Note also that currently (Jul 2021) no dotnet Sdks are reported by ``dotnet --info``, possibly because they are installed into a non-standard location.  A link from /usr/lib64/dotnet/sdk to /usr/share/dotnet/sdk seems to fix this.  

It should now be possible to build DotDevelop, so, for a 'clean' download and build of the `main` branch from GitHub, run the following script from a convenient directory  
  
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
    

 

