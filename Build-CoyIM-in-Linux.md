
This mini how was tested with Debian Buster. You would need golang 1.14 or higher so we use Debian Bakcports for Buster, depending on your distribution you might have the right version of golang in the distro repositories. 

## Install building tools

`sudo apt install git make libgtk-3-dev `

Install Golang 1.14 in Debian Buster, for this we are going to enable [Debian Backports](https://wiki.debian.org/Backports).

Edit the sources list file and Backport repository. 

`sudo vim /etc/apt/sources.list`

Add the following line at the end, save and close.

`deb http://deb.debian.org/debian buster-backports main`

Update the repositories

`sudo apt update`

Install golang and golint

`sudo apt install golang golint -t buster-backports `

Configure GOPATH variable by editing ~/.bashrc

`vim ~/.bashrc`

Add the following line at the end of the file:

`export GOPATH=~/go`

Make sure the configuration of bashrc is loaded by running the following command (only needed the first time)

`source ~/.bashrc`

`Clone the repository`

```
mkdir -p ~/go/src/github.com/coyim
cd ~/go/src/github.com/coyim
git clone
```

Build CoyIM

```
cd ~/go/src/github.com/coyim/coyim
make deps
make build
```

CoyIM binary would be located in ~/go/src/github.com/coyim/coyimbin/coyim. You can run CoyIM from that location or you can copy it to other places where you keep programs such as ~/bin, /usr/local/bin, etc...