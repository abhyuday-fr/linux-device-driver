# Notes for when creating device driver in linux

Always make it in a virtual machine/hypervisor. Multipass is the go-to choice.

## Setting up multipass

1. Go to official site and look at steps to install.

2. `multipass list` to ensure installation and see list of instances (none at the start).

3. `multipass shell` to retreive the ubuntu image, make an instance, mount on it and then open a shell on it. 

4. If using vscode then make sure to have the extension "Remote Development" in it so that we can make files on host and pass it to multipass instance, kinda do ssh in it.

### Inside the shell of instance

5. While in the shell of instance inside multipass, run this command to edit sshd_config

```bash
  sudo vim /etc/ssh/sshd_config
```

Some tips inside vim:
- the lines might not be visible so in vim do `:set nu` to show line numbers
- We are looking for "KbdInteractiveAuthentication" so do `/KbdInteractiveAuthentication` (to search)
- You will see a "no". We need to change that "no" to a "yes" going in the interactive mode and don't forget to `:w`

6. now run while inside the shell:

```bash
  sudo systemctl daemon-reload
```

then:

```bash
  sudo service ssh restart
```

7. By default multipass doesn't set a password to the instance so we can set it like this:

```bash
  sudo passwd ubuntu 
```

8. We need to get the IP address of the ubuntu vm:

```bash
  hostname -I
```

We need to create a ssh tunnel to that IP so for that:

- copy the IP
- got to vscode and then in the remote explorer, change the "Dev Containers" to "Remote (Tunnels/SSH)"
- Next to "SSH" click on new remote (the + sign), when the input pops up, enter "ubuntu@ip-address" replacing ip-address with the actual ip address we copied
- add it to `.ssh/config`
- hit the refresh button next to "REMOTES (TUNNELS/SSH)"
- click on the "connect in current window" button (-> button) next to the ip showing inside SSH. Click on continue. Enter the sudo password we set. Wait for it to connect.

Now the VsCode is connected inside the primary instance!

9. Make a new directory in the primary instance, like: `mkdir ldd`, `cd ldd`. Then open that folder inside vscode.

### Relaunching the primary instance

1. run `multipass shell primary` or whaterver the instance name you have set

2. When it is done, note the IPv4 address because we will need that when we connect in vscode

3. Connect to the dir you were working in

## Getting things ready to start

Run these commands:

```bash
  sudo apt update
  sudo apt upgrade
  sudo apt install -y build-essential linux-headers-$(uname -r) kmod
```

## Linux Kernel, System and Bootup

- We have some fundamental parts of hardware which are: CPU, DRAM, ROM, SSD

- Kernel essentially provides us with a *scheduler* which **manages the processes**. The other thing kernel does is, **managing hardware**, which is done with the help of *kernel drivers*

- Kernel is stored as an image in the SSD. If not really an image then a bunch of files

### What happens after Power on

1. We turn the power on, CPU is powered on.

2. CPU fetches the code from ROM and executes it. The code contains the BIOS and the code to turn everything else on.

3. While the ROM is exiting, DRAM is up and the ROM gives some *intermediate code* (Bootloader) from the SSD and stores it in DRAM, this contains the configuration, setting up of other hardwares, etc.

4. The linux kernel kernel is loaded in the RAM and then CPU executes it.

5. Kerenl internally has a lot of drivers which the machine makers alreaqdy ship in with (like the camera of laptop). In most cases it has, if not then we have to add the drivers later. Kernel is control, let's say we have 2 USB ports and someone needs to tell the kernel information about what all hardware is available, which is the make, what driver to use for, all that is needed to to be required. That's where the concept of *dtb* comes in.

6. DTB (Device Tree Blob) is a data structure which describes who is connected to whom, what all hardware is available and at what memory address, in a tree-like fashion. The *intermediate code* (the Bootloader) passes this dtb to the kernel. A register in CPU stores where the DTB is loaded.

7. When the linux kernel starts to boot, the linux kernel reads the dtb and figures out which USB port, who is the maker of the driver, etc.

**NOTE**: The driver is submitted to the Linux Source. So when the device is public, driver is already there.

## User Space, Kernel Space, System Calls and Device Drivers

- Kernel runs in Privilaged mode and has access to the hardware, other applications run in an unprivilaged mode.

- If the user application needs to access hardware then it asks the kernel via *system calls*.

- Device Drivers somewhere implement the system calls.

- If the driver isn't available in the Linux Kernel source, the developers will develop the driver, push it to the kernel main line, then download and create a new kernel image, basically recompile the kernel.

- When the developers are developing it, one of the ways by which they can check it is by injecting it or loading it into the live system. Those are called the **loadable kernel modules/drivers**.

- The kernel provides us with a way to load that in the live system which is similar to the *Constructor* and *Destructor*.

## Files and File Operations, System calls and Drivers

- Drivers typically implement *two* types of system calls: **file operation** related and **hardware management** related

- Linux treats everything as if it is a file and on a file you can perform some operations like: open, close, read, write, seek, etc. These operations are also fit on the hardware, like, open the hardware, read some content, write into the hardware if required, and, depenfind on the kind of hardware, you can also do some seeking and then we just close the hardware.

- Drivers can be majorly of *three* types: **Character Driver**, **Block Driver**, **Network Driver**

(right not specifically, we are going to write the character drviers because then it becomes easy to write block and network drivers).

- In **Block Drivers**: storage related like file system related, drive related (hard disk, ssd), in **Network Drivers**: ethernet related and all that.
