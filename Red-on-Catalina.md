To run Red on Catalina you either need to wait for 64-bit version or run it in a container. The are multiple solutions, this guide will focus on [Multipass](https://multipass.run/) and [Docker]().

# Multipass

Get Multipass from https://multipass.run/

Create a new VM and connect to it:

```
multipass launch --name red
multipass shell red
```

Add 32bit support:

```
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install libc6:i386 libcurl4:i386 libgtk-3-0:i386 libgdk-pixbuf2.0-0:i386
```

Download Red:

(you need to have ssh access to Github, otherwise use HTTPS)

```
git clone git@github.com:red/red.git
```

Download Rebol:

```
wget http://www.rebol.com/downloads/v278/rebol-core-278-4-3.tar.gz
tar xvf rebol-core-278-4-3.tar.gz
cp releases/rebol-core/rebol red
rm -rf rebol-core-278-4-3.tar.gz releases/
chmod +x red/rebol
```

Compile Red

```
./rebol %red.r -r environment/console/CLI/console.red
```

To use Red anywhere in the VM we need to get rid of `/usr/bin/red`:

```
chmod +x console
sudo mv /usr/bin/red /usr/bin/red.old`
sudo cp console /usr/bin/red
```

## filesystem access

To access host filesystem from Multipass container, use `mount` command on macOS:

```
multipass mount ~ red
```

This will mount your macOS home directory to the container using the same path as on macOS, e.g. `/Users/<your-name>`.
 
## running Red

You can try `multipass exec red red` and if you followed this guide, Red console should open. To make things easier, you can create a script `red` in `/usr/local/bin` to run Red automatically:

```
#!/bin/sh

# get VM state

STATE=$(multipass info red | grep Running)

# if the VM isn’t running, run it

if [ -z "${STATE}" ]
then
multipass start red
fi

## now Red can run

multipass exec red red
```

Now you can try running Red in macOS console with `red`. Red console should open and you should be able to access macOS filesystem on the path specified with `mount`.

## TODO

* Find a way to automatically CD to a current directory

# Docker

