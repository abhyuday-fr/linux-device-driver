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


