Manjaro is an Arch-based distribution, which is popular because its packages tend to be rather more stable and not quite so 'bleeding-edge' as the main Arch ones.  A minimal xfce-desktop version has been used here.

Update all system packages before installing additional software  
  `sudo pacman -Syu`

Next, install the base-devel package group (which includes binutils, autoconf, automake, gcc, m4, makepkg, etc), plus cmake  
  `sudo pacman -S base-devel cmake`
       
NB git-2.29.2 and intltool are already installed in manjaro base system  

Install mono, mono-msbuild-sdkresolver, and libglade from the Official Repositories (pulls in dotnet-host 3.1 and libgdiplus). This also installs the Roslyn compiler (needed by the dotdevelop build scripts) into ``/usr/lib/mono/msbuild/Current/bin/Roslyn``   
  `sudo pacman -S mono mono-msbuild-sdkresolver libglade`

FSharp is needed, but is now only available from the Archlinux AUR (https://aur.archlinux.org/packages/fsharp-mono-bin).  
Edit the 'msbuild-stable' dependency in PKGBUILD to 'msbuild' and install in the usual way  
  `sudo pacman -U fsharp-mono-bin-4.5.0-1-any.pkg.tar.zst`

The dotdevelop build process also requires __dotnet__ to be installed.  Packages for dotnet are available in the AUR (https://aur.archlinux.org/packages/dotnet-host-bin) and are derived from the Microsoft releases. Currently (Feb 2021) `dotdevelop` does not work with .Net 5.0, so use .Net 3.1 as the highest version. For dotnet to work you need to EXPLICITLY install:-  

    * ONE dotnet-host - highest version possible (Currently 3.1)  
    * ANY NUMBER of dotnet-runtimes (and their sdks afterwards if you want to build as well)  

AUR maintainer's note:-  If you keep this install order in mind and you don't rely on pacman to resolve your dependencies you will be fine.  
  
Installation from the AUR is done in the usual way, eg
    
    git clone https://aur.archlinux.org/dotnet-core-bin.git
    cd dotnet-core-bin
    makepkg  

This creates dotnet-host-bin-3.1.9.sdk403-1-x86_64.pkg.tar.zst, plus several runtimes and sdks  
 
Install dotnet-host with   
  `sudo pacman -U dotnet-host-bin-3.1.9.sdk403-1-x86_64.pkg.tar.zst` 

and install runtime(s) and sdk(s) in the same way. 

Check:-   
  `dotnet --info` 
  
    .NET Core SDK (reflecting any global.json):
     Version:   3.1.403
     Commit:    9e895200cd

    Runtime Environment:
     OS Name:     manjaro
     OS Version:  
     OS Platform: Linux
     RID:         linux-x64
     Base Path:   /usr/share/dotnet/sdk/3.1.403/

    Host (useful for support):
      Version: 3.1.9
      Commit:  774fc3d6a9

    .NET Core SDKs installed:
      3.1.403 [/usr/share/dotnet/sdk]  

    .NET Core runtimes installed:
      Microsoft.NETCore.App 3.1.9 [/usr/share/dotnet/shared/Microsoft.NETCore.App]  

The 'Stetic' Addin requires `glade-sharp` to be installed.  This is no longer part of the standard `gtk-sharp-2` package in Arch, but **is** included in the AUR package `gtk-sharp-2-git`.  Make and install from the AUR in the usual way.   
 
This **should** be all that is required to build DotDevelop, so, for a 'clean' download from GitHub and
a build of the current ``main`` branch of dotdevelop, run the following script from a convenient directory  
  
    #!/bin/sh
    rm -R -f dotdevelop
    git clone https://github.com/dotdevelop/dotdevelop.git
    cd dotdevelop
    ./configure --profile=gnome
    make  
  
This should build with no errors, and dotdevelop can be run from the MonoDevelop.exe binary that is produced.  

    cd dotdevelop/main   
    mono ./build/bin/MonoDevelop.exe --no-redirect  
    
There is still an issue with the Version Control.Git Extension, so disable this (Tools=>Extensions=>VersionControl=>Git support) until this is fixed  
    

