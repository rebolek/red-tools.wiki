# Multipass

You can get Multipass from https://multipass.run/

Create a new VM and connect to it:

```
multipass launch --name red
multipass shell red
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

Add 32bit support:

```
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install libc6:i386 libcurl4:i386 libgtk-3-0:i386 libgdk-pixbuf2.0-0:i386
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

# SSHFS

Because we are running in VM, we need to access it, `scp`ing every file would be PITA, so let’s use SSHFS. It’s easy with Homebrew:

```
brew install --cask osxfuse
brew install sshfs
sshfs ubuntu@192.168.64.2: /Volumes/vm
```

You need to allow running FUSE in System preferences. Replace `/Volumes/vm` with your preffered destination.

On VM:

```
sudo apt-get update
sudo apt-get install sshfs
```