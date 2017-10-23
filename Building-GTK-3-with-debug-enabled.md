First build `glib2` and `gtk+3` with `--enable-debug`:

```
sudo apt-get build-dep glib2.0 gtk+3.0
mkdir ~/libraries && cd ~/libraries
apt-get source glib2.0 gtk+3.0
cd ~/libraries/glib2.0-2.50.3
./configure --prefix=~/libraries/local --enable-debug
make && make install
cd ~/libraries/gtk+3.0-3.22.11
./configure --prefix=~/libraries/local --enable-debug
make && make install
```

Then build Coy with debug symbols (just in case you need to `gdb` this):

```
cd $GOPATH/src/github.com/coyim/coyim
make debug
```

And finally run Coy:

```
LD_LIBRARY_PATH=~/libraries/local/lib \
G_DEBUG=gc-friendly,fatal-warnings \
GOBJECT_DEBUG=instance-count \
GTK_DEBUG=interactive \
./coyim-debug -debug
```

This should open the GtkInspector automatically, and you should be able to monitor reference counts under the `Statistics` tab.