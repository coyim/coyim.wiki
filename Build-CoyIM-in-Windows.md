In this guide you would setup a build environment for CoyIM in Windows. For this you would need to install Go for Windows and msys2. All commands in this guide assume that we are using msys2 shell, unless otherwise stated.  

## Install Go

Install [Go for Windows](https://golang.org/dl/go1.14.15.windows-amd64.msi) version 1.14.x and follow the wizard, by default it would configure the PATH variable with the following value:

```
C:\Program Files\Go\bin
```

There is no need to change anything there. 

In order to compile CoyIM you would need to configure the Configure the `GO111MODULE` user variable. For this right click in "This PC" and select properties. Then click in "Advanced system settings". Then go to "Environment Variables...". Create a new user variable with the name *GO111MODULE* and the value *off*.

## Install msys2 and configure it

Msys2 is a shell that would allow us to build Go applications with GTK support in Windows. Most of the commands that follow would assume you are using this shell, unless otherwise stated.

Download [msys2](https://www.msys2.org/) and follow the installation wizard. 

Upgrade msys2

```
pacman --noconfirm --needed -Syuu
```

Install build dependencies

```
pacman --noconfirm --needed -Sy autoconf automake make sed zlib-devel git
```

Install other dependencies

```
pacman --noconfirm --needed -Sy mingw-w64-x86_64-gcc mingw-w64-x86_64-gdb mingw-w64-x86_64-gtk3 mingw-w64-x86_64-libiconv mingw-w64-x86_64-make mingw-w64-x86_64-nsis mingw-w64-x86_64-pango mingw-w64-x86_64-pkg-config mingw-w64-x86_64-gsettings-desktop-schemas
```

Configure the path by adding the following line in \~/.bashrc

```
export PATH=$PATH:"/c/Program Files/Go/bin:/mingw64/bin/:~/go/bin"
```

Make sure that the values are refresh in your shell. (only need to this the first time)

```
source ~/.bashrc
```
## Build CoyIM

Create the file structure using the `GOPATH` variable.

```
mkdir -p $GOPATH/src/github.com/coyim
```

In the case of this tutorial the `$GOPATH` variable expanded to:

```
C:\Users/<<your_windows_user_name>>/go
```

Clone the repository

```
cd $GOPATH/src/github.com/coyim
git clone https://github.com/coyim/coyim.git
```

Create the release directory and copy libraries

```
cd $GOPATH/src/github.com/coyim/coyim
mkdir -p release/share
mkdir -p release/lib

export LDIR=/mingw64/bin

cp $LDIR/gdbus.exe
cp $LDIR/libatk-1.0-0.dll release
cp $LDIR/libbz2-1.dll release
cp $LDIR/libbrotlicommon.dll release
cp $LDIR/libbrotlidec.dll release
cp $LDIR/libcairo-2.dll release
cp $LDIR/libcairo-gobject-2.dll release
cp $LDIR/libdatrie-1.dll release
cp $LDIR/libepoxy-0.dll release
cp $LDIR/libexpat-1.dll release
cp $LDIR/libffi-*.dll release
cp $LDIR/libfontconfig-1.dll release
cp $LDIR/libfreetype-6.dll release
cp $LDIR/libfribidi-0.dll release
cp $LDIR/libgcc_s_seh-1.dll release
cp $LDIR/libgdk_pixbuf-2.0-0.dll release
cp $LDIR/libgdk-3-0.dll release
cp $LDIR/libgio-2.0-0.dll release
cp $LDIR/libglib-2.0-0.dll release
cp $LDIR/libgmodule-2.0-0.dll release
cp $LDIR/libgobject-2.0-0.dll release
cp $LDIR/libgraphite2.dll release
cp $LDIR/libgtk-3-0.dll release
cp $LDIR/libharfbuzz-0.dll release
cp $LDIR/libiconv-2.dll release
cp $LDIR/libintl-8.dll release
cp $LDIR/libjpeg-8.dll release
cp $LDIR/liblzma-5.dll release
cp $LDIR/libpango-1.0-0.dll release
cp $LDIR/libpangocairo-1.0-0.dll release
cp $LDIR/libpangoft2-1.0-0.dll release
cp $LDIR/libpangowin32-1.0-0.dll release
cp $LDIR/libpcre-1.dll release
cp $LDIR/libpixman-1-0.dll release
cp $LDIR/libpng16-16.dll release
cp $LDIR/librsvg-2-2.dll release
cp $LDIR/libstdc++-6.dll release
cp $LDIR/libthai-0.dll release
cp $LDIR/libtiff-5.dll release
cp $LDIR/libtiffxx-5.dll release
cp $LDIR/libturbojpeg.dll release
cp $LDIR/libwinpthread-1.dll release
cp $LDIR/libxml2-2.dll release
cp $LDIR/zlib1.dll release
cp -r /mingw64/lib/gdk-pixbuf-2.0 release/lib
cp -r /mingw64/share/icons release/share
cp -r /mingw64/share/glib-2.0 release/share
```

Build CoyIM

```
make win-ci-deps
make -C ci/ release-gui-win
```
In the release directory you would find the executable with the name `coyim_windows_amd64.exe`.

## References

* <https://gianlucacosta.info/blog/go-gui-apps-on-windows>
* <https://github.com/coyim/coyim/actions/runs/576070409/workflow>
* <https://github.com/coyim/coyim/runs/1922033101>

