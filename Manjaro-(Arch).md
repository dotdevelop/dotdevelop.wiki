Manjaro is an Arch-based distribution, which is popular because its packages tend to be rather more stable and not quite so 'bleeding-edge' as the main Arch ones.  A minimal xfce-desktop version has been used here.

Update all system packages before installing additional software  
  `sudo pacman -Syu`

Next, install the base-devel package group (which includes binutils, autoconf, automake, gcc, m4, makepkg, etc), plus cmake  
  `sudo pacman -S base-devel cmake`
       
NB git-2.29.2 and intltool are already installed in manjaro base system  

Install mono and mono-msbuild-sdkresolver from the Official Repositories (pulls in dotnet-host 3.1 and libgdiplus). This also installs the Roslyn compiler (needed by the dotdevelop build scripts) into ``/usr/lib/mono/msbuild/Current/bin/Roslyn``   
  `sudo pacman -S mono mono-msbuild-sdkresolver`

Also nuget and gtk-sharp-2  
  `sudo pacman -S nuget gtk-sharp-2`
  
FSharp is needed, but is now only available from the Archlinux AUR (https://aur.archlinux.org/packages/fsharp-mono-bin).  
Edit the 'msbuild-stable' dependency in PKGBUILD to 'msbuild' and install in the usual way  
  `sudo pacman -U fsharp-mono-bin-4.5.0-1-any.pkg.tar.zst`

The 'Stetic' Addin requires `glade-sharp` to be installed.  This is no longer part of the standard `gtk-sharp-2` package in Arch, nor is it available from the AUR.  It  is, however, available (and enabled by default) as part of the `gtk-sharp` package available from https://github.com/mono/gtk-sharp. It is straightforward to build as follows:- 
 
    git clone -b gtk-sharp-2-12-branch https://github.com/mono/gtk-sharp.git  
    cd gtk-sharp  
    ./bootstrap-2.12
    make

The `make install` command, however would install this to `/usr/local` whereas the main Arch `gtk-sharp` package is installed to `/usr`.  The additional `glade` components can be installed by editing the `Makefile` in the `gtk-sharp/glade` directory to change the prefix from `/usr/local` to `/usr` (it only occurs once, on line 363) and running `make install` from this directory.  Remember, however, that `pacman` knows nothing of this, so any future updates to `gtk-sharp` will need `glade-sharp` manually adding again.
 
The dotdevelop build process also requires __dotnet__ to be installed.  Packages for dotnet are available in the AUR (https://aur.archlinux.org/packages/dotnet-host-bin) and are derived from the Microsoft releases. Currently (Jan 2021) `dotdevelop` does not work with .Net 5.0, so use .Net 3.1 as the highest version. For dotnet to work you need to EXPLICITLY install:-  

    * ONE dotnet-host - highest version possible (Currently 3.1)  
    * ANY NUMBER of dotnet-runtimes (and their sdks afterwards if you want to build as well)  

AUR maintainer's note:-  If you keep this install order in mind and you don't rely on pacman to resolve your dependencies you will be fine.  
  
Installation from the AUR is done in the standard way, eg
    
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

