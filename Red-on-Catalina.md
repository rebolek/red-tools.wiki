To run Red on Catalina you either need to wait for 64 bit version or run it in a container. Docker is a common solution, but I don’t understand Docker, it’s too complicated IMO. I found [Multipass](https://multipass.run/) from Canonical which took me about five minutes to install and understand. I expect that Docker would take like five years and by then, I hope we will have 64bit version of Red.
# Prerequisites

Allow SSH access to your Mac.

# Multipass

Get Multipass from https://multipass.run/

Create a new VM and connect to it:

```
multipass launch --name red
multipass shell red
```

Create or copy SSH keys to VM and from the VM gain passwordless SSH access to Mac:

```
ssh-copy-id user@<mac-ip>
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

# SSHFS

Because we are running in VM, we need to access it, `scp`ing every file would be PITA, so let’s use SSHFS:

On VM:

```
sudo apt-get update
sudo apt-get install sshfs
sudo vim /etc/fstab
```

Now add the host filesystem you want to access from VM. To do it, modify the `/etc/fstab` file. Add as a last line for example:

```
<mac-user>@<mac-ip>:/ /mnt/mac  fuse.sshfs x-systemd.automount,_netdev,user,idmap=user,transform_symlinks,identityfile=/home/ubuntu/.ssh/id_ed25519,allow_other,default_permissions 0 0
```

To get the <mac-ip>, run `ifconfig` on Mac and look for `bridge100` interface (at least that’s the name on my system).

Reboot the VM and check if you have access to macOS filesystem from VM, for example with `ls /mnt/mac`. If yes, you should be ready to use Red on Catalina.

# running Red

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

# now Red can run

multipass exec red red
```

Now you can try running Red in macOS console with `red`. Red console should open and you should be able to access macOS filesystem with `cd %/mnt/mac`

# TODO

* find a way to automatically CD to a current directory