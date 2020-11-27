Manjaro is an Arch-based distribution, which is popular because its packages tend to be rather more stable and not quite so 'bleeding-edge' as the main Arch ones.  A minimal xfce-desktop version has been used here.

Download **manjaro-xfce-20.1.2-minimal-201019-linux58.iso** from (https://manjaro.org/get-manjaro).  This is a live version which can then be used to install manjaro to the VM hard drive.

Upgrade all packages to include updates since the iso  
  `sudo pacman -Syu`

Next, install the base-devel package group (which includes binutils, autoconf, automake, gcc, m4, makepkg, etc)  
  `sudo pacman -S base-devel`
  
  This package group contains 24 members - install all for simplicity  

    autoconf automake binutils bison fakeroot file findutils flex gawk gcc  
    gettext grep groff gzip libtool m4 make pacman patch pkgconf sed sudo texinfo  
     
NB git-2.29.2 and intltool are already installed in manjaro base system  

Install mono and mono-msbuild-sdkresolver from the Official Repositories (pulls in dotnet-host 3.1.8 and libgdiplus). This also installs the Roslyn compiler (needed by the dotdevelop build scripts) into /usr/lib/mono/msbuild/Current/bin/Roslyn   
  `sudo pacman -S mono mono-msbuild`

Also nuget and gtk-sharp-2...  
  `sudo pacman -S nuget gtk-sharp-2`
  
FSharp is needed, but is now only available from the Archlinux AUR (https://aur.archlinux.org/packages/fsharp-mono-bin).  
Edit the 'msbuild-stable' dependency in PKGBUILD to 'msbuild' and install in the usual way  
  `sudo pacman -U fsharp-mono-bin-4.5.0-1-any.pkg.tar.zst`
   
These packages are sufficient to build dotdevelop 8.1.5 (using just the mono platform).   Although there is 1 error, this does not prevent dotdevelop being run from the MonoDevelop.exe binary that is produced.  From the 'dotdevelop' directory run:-  
  `mono ./main/build/bin/MonoDevelop.exe --no-redirect` 

However, the latest dotdevelop version (8.2.6) build process now requires __dotnet__ to be installed.  Packages for dotnet are available in the AUR (https://aur.archlinux.org/packages/dotnet-host-bin) and are derived from the Microsoft releases.   
For dotnet to work you need to EXPLICITLY install:-  

    * ONE dotnet-host - highest version possible (Currently 5.0)  
    * ANY NUMBER of dotnet-runtimes (and their sdks afterwards if you want to build as well)  

AUR maintainer's note:-  If you keep this install order in mind and you don't rely on pacman to resolve your dependencies you will be fine.  
Installation from the AUR is done in the standard way, eg  
    git clone https://aur.archlinux.org/dotnet-core-bin.git
    cd dotnet-core-bin
    makepkg  

This creates dotnet-host-bin-5.0.0.sdk100-1-x86_64.pkg.tar.zst, plus several runtimes and sdks  
 
Install dotnet-host with   
  `sudo pacman -U dotnet-host-bin-5.0.0.sdk100-1-x86_64.pkg.tar.zst` 

and install runtime(s) and sdk(s) in the same way. 

Check:- 
  `dotnet --info`  
  
    .NET Core SDK (reflecting any global.json):
     Version:   5.0.100
     Commit:    5044b93829

    Runtime Environment:
     OS Name:     manjaro
     OS Version:  
     OS Platform: Linux
     RID:         linux-x64
     Base Path:   /usr/share/dotnet/sdk/5.0.100/

     Host (useful for support):
      Version: 5.0.0
      Commit:  cf258a14b7

    .NET Core SDKs installed:
      5.0.100 [/usr/share/dotnet/sdk]

    .NET Core runtimes installed:
      Microsoft.NETCore.App 5.0.0 [/usr/share/dotnet/shared/Microsoft.NETCore.App]  
  
  To install additional .NET runtimes or SDKs:
    https://aka.ms/dotnet-download
  
It should now be possible to build DotDevelop, so, for a 'clean' download from GitHub and a build of dotdevelop_oe_8.2.6, run the following script from a convenient directory  
  
    #!/bin/sh
    target=dotdevelop_oe_8.2.6
    rm -R -f $target
    git clone -b $target https://github.com/dotdevelop/dotdevelop.git $target
    cd $target/
    ./configure --profile=gnome
    make

*[ However... there are still a few errors. GladeSharp (glade-sharp.dll) can't be found. It isn't supplied with gtk-sharp-2 now, but can be manually added to /usr/lib/mono/gac from monodevelop.  Is there a better/proper way to do this? ]*
