Manjaro is an Arch-based distribution, which is popular because its packages tend to be rather more stable and not quite so 'bleeding-edge' as the main Arch ones.  A minimal xfce-desktop version has been used here.

Update all system packages before installing additional software  
  `sudo pacman -Syu`

Next, install the base-devel package group (which includes binutils, autoconf, automake, gcc, m4, makepkg, etc), plus cmake and intltool  
  `sudo pacman -S base-devel cmake intltool`
       
NB git is also needed, but is already included in the manjaro-xfce base system  

The dotdevelop build process requires __dotnet__ to be installed.  Packages for dotnet are available in the AUR for the latest versions of the host, sdk and runtime, but are gradually moving into the community repository as they become more stable.  For dotnet to work you need to EXPLICITLY install:-  

    * ONE dotnet-host - highest version possible (Currently 5.0.9)  
    * ANY NUMBER of dotnet-runtimes (and their sdks afterwards if you want to build as well)  

Currently (Sep 2021) `dotdevelop` will *build* with .Net 5.0 host, sdk and runtime installed, but will not run/debug user programs under .Net 5.0.  Consequently, install dotnet-host-bin to get the latest host, but use .Net 3.1 as the highest version for the runtime and sdk.  

From the AUR, the latest (5.0) packages are `dotnet-host-bin`, `dotnet-runtime-bin`, and `dotnet-sdk-bin`.  
The .Net 3.1 packages are `dotnet-runtime-3.1-bin`, `dotnet-sdk-3.1-bin` and `dotnet-targeting-pack-3.1-bin`  

Check:- `dotnet --info` reports
  
    .NET Core SDK (reflecting any global.json):
     Version:   3.1.412
     Commit:    751fd182ef

    Runtime Environment:
     OS Name:     manjaro
     OS Version:  
     OS Platform: Linux
     RID:         linux-x64
     Base Path:   /usr/share/dotnet/sdk/3.1.412/

    Host (useful for support):
      Version: 5.0.9
      Commit:  208e377a53

    .NET Core SDKs installed:
      3.1.412 [/usr/share/dotnet/sdk]  

    .NET Core runtimes installed:
      Microsoft.NETCore.App 3.1.18 [/usr/share/dotnet/shared/Microsoft.NETCore.App]  
      Microsoft.NETCore.App 5.0.9 [/usr/share/dotnet/shared/Microsoft.NETCore.App]


Install `mono-msbuild` and `mono-msbuild-sdkresolver` from the Official (Community) Repository. This also installs the Roslyn compiler (needed by the dotdevelop build scripts) into `/usr/lib/mono/msbuild/Current/bin/Roslyn`   
    
NB The current version (16.10.1) of the Arch `mono-msbuild` package is broken.  See below for a patch to fix this.  

FSharp is now only available from the Archlinux AUR (https://aur.archlinux.org/packages/fsharp-mono-bin)  
Edit the 'msbuild-stable' dependency in PKGBUILD to 'msbuild' and install in the usual way  
  `sudo pacman -U fsharp-mono-bin-4.5.0-1-any.pkg.tar.zst`
  
`libglade`, needed for `glade-sharp`, is now only available in the AUR (https://aur.archlinux.org/packages/libglade.git)  

The 'Stetic' Addin requires `glade-sharp` to be installed.  This is no longer part of the standard `gtk-sharp-2` package in Arch, but **is** included in the AUR package `gtk-sharp-2-git`.  
 
This should be all that is required to build DotDevelop, so, for a 'clean' download from GitHub and
a build of the current `main` branch of dotdevelop, run the following script from a convenient directory  
  
    #!/bin/sh
    rm -R -f dotdevelop
    git clone https://github.com/dotdevelop/dotdevelop.git
    cd dotdevelop
    ./configure --profile=gnome
    make  
  
This builds with no errors, and dotdevelop can be run from the MonoDevelop.exe binary that is produced.  

    mono dotdevelop/main/build/bin/MonoDevelop.exe --no-redirect  
  
**msbuild-16.10_fix**  
  
The `System.Reflection.Metadata.dll` in the Arch package is outdated, and the latest 5.0.0.0 version is required.  Thanks to some forensic debugging work by the KSP-CKAN/CKAN team (see https://github.com/KSP-CKAN/CKAN/issues/3361) the following patch (many thanks, @HebaruSan et all) will extract that version from the debian package and copy it to `/usr/lib/mono/4.5` to fix this.  
  
    mkdir -p /tmp/mono-deb
    cd /tmp/mono-deb
    FILE=$(curl --silent https://download.mono-project.com/repo/ubuntu/dists/preview-focal/main/binary-amd64/Packages | grep -Po "(?<=Filename: ).+mono-roslyn.+\\.deb")
    curl https://download.mono-project.com/repo/ubuntu/${FILE} > mono.deb
    ar p mono.deb data.tar.xz | tar xJf -  ./usr/lib/mono/4.5/System.Reflection.Metadata.dll --strip-components 5
    sudo mv /usr/lib/mono/4.5/System.Reflection.Metadata.dll /usr/lib/mono/4.5/System.Reflection.Metadata.dll_OLD
    sudo cp System.Reflection.Metadata.dll /usr/lib/mono/4.5  
  
      

