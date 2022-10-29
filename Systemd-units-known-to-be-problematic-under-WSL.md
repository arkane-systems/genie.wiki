# apparmor.service

Even with an AppArmor-supporting kernel, the service runs but exits with the message "Not starting AppArmor in container."

This is working as intended since WSL technically is a container, but leaves the system insecure. To make AppArmor operate normally under WSL 2, an AppArmor patch is required.

Please see this article for further details and the patch:

https://randombytes.substack.com/p/apparmor-on-wsl-2

# auditd.service

Fails with the following error(s):

```
Error - audit support not in kernel
Cannot open netlink audit socket
```

The default WSL kernel does not include auditing support. (If you have a use case for auditing under WSL, compile and use a custom kernel which includes it.) Even if this is done, auditd does not support running within a PID namespace, which both the genie bottle and WSL itself are. auditd cannot be made to work under WSL at this time. Disable/mask this unit.

# cloud-init.service

Some images (including the Ubuntu distro) include cloud-init, a tool used to initialize various settings for containers or virtual machines running on cloud providers. This serves no purpose under WSL, and indeed will fail after a lengthy DHCP timeout.

Disable it with the following command:

`touch /etc/cloud/cloud-init.disabled`

# multipathd.service

Fails with the following error:

```
Condition check resulted in Device-Mapper Multipath Device Controller being skipped.
```

The default WSL kernel does not include the multipath support. If you have a use case for multipath under WSL, compile and use a custom kernel which includes it. Otherwise, disable/mask this unit.

# ssh.service
ssh.service fails to start with the following error:

```
ssh.service: Failed with result 'exit-code'.
```

when running /usr/sbin/sshd you get the error:

```
sshd: no hostkeys available -- exiting.
```

The fix is to run:

```
sudo ssh-keygen -A
```

# systemd-modules-load.service

The default WSL kernel does not require any kernel modules, and any modules supplied by a distribution are unlikely to match the WSL-supplied kernel. Unless you are running a custom kernel with module support compiled in/in use, or have otherwise supplied suitable module support, disable/mask this unit.

# systemd-networkd-wait-online.service

If this service is listed among the failed units when _systemd_ starts up, this indicates an issue with your network failing to configure itself properly. This is a consequence of a configuration error with another unit, most likely _cloud-init.service_ or _systemd-networkd.service_. Check the logs and see the entries for those here.

# systemd-remount-fs.service

Fails with the following error:

```
mount: /: can't find LABEL=cloudimg-rootfs.
```

This occurs because systemd-remount-fs is trying to remount the root partition to make sure that it has the options configured in /etc/fstab; and the Ubuntu default /etc/fstab assumes that the root partition is labeled "cloudimg-rootfs". This isn't the case under WSL (the root partition is one of its .vhdx files), so the remount fails. (This isn't strictly a problem with the service - you'd get the same error if you tried to remount / manually.)

There are two ways to solve this one: either find the device the root partition is mounted from (probably /dev/sdb, but check first), and label it appropriately:

```
sudo e2label /dev/sdb cloudimg-rootfs
```

or, if you're happy with the existing mount options for your root filesystem, simply delete the line for / from /etc/fstab entirely. WSL mounts it for you automatically and with reasonable options when starting up the distro, so unless you know that you need something different, there's not actually any point in having it there.

# systemd-sysusers.service

In some distributions, the _systemd-sysusers.service_ (which is responsible for ensuring that users and groups required by the system always exist in the passwd/groups files) fails when started. If this affects your distribution, a known problem is that the following lines exist in the configuration for this unit, found in the _/usr/lib/systemd/system/systemd-sysusers.service_ file:

```
# Optionally, pick up a root password and shell for the root user from a
# credential passed to the service manager. This is useful for importing this
# data from nspawn's --set-credential= switch.
LoadCredential=passwd.hashed-password.root
LoadCredential=passwd.plaintext-password.root
LoadCredential=passwd.shell.root
```

~~This functionality requires the kernel modules _sg_ and _crypto_user_, which do not exist and cannot be loaded in the stock WSL kernel. To work around this without using a custom kernel, edit the local override file for the unit with `systemctl edit systemd-sysusers.service` and add the lines:~~

~~`[Service]`~~

~~`LoadCredential`~~

~~Thanks to @xuanruiqi for tracking this one down (in [#190](https://github.com/arkane-systems/genie/issues/190)).~~

The solution for this one has changed. [Please see this post.](https://randombytes.substack.com/p/wsl-snaps-with-private-shared-memory)

# systemd-networkd.service

Finally, make the `eth0` interface unmanaged so `networkd` doesn't throw out the IP-address that HyperV / WSL2 assigned to it during boot:

```
cat << EOF > /etc/systemd/network/10-eth0.network
[Match]
Name=eth0

[Link]
Unmanaged=yes

[Network]
DHCP=no

[DHCP]
UseDNS=false
EOF
```

Based on issue [203](https://github.com/arkane-systems/genie/issues/203)


# fwupd-refresh.service & systemd-timedated.service

From time to time fwupd-refresh.service & systemd-timedated.service fail resulting with "genie: WARNING: systemd is in degraded state, issues may occur!" when returning inside bottle.

```
Apr 10 11:46:04 flies-pc-wsl systemd[557225]:: Failed to set up mount namespacing: /run/systemd/unit-root/: No such device
Apr 10 11:46:04 flies-pc-wsl systemd[557225]: fwupd-refresh.service: Failed at step NAMESPACE spawning /usr/bin/fwupdmgr: No such device

Apr 06 20:21:13 flies-pc-wsl systemd[498898]: systemd-timedated.service: Failed to set up mount namespacing: /run/systemd/unit-root/: No such device
Apr 06 20:21:13 flies-pc-wsl systemd[498898]: systemd-timedated.service: Failed at step NAMESPACE spawning /lib/systemd/systemd-timedated: No such device
```


Solution is to mask them: `sudo systemctl mask fwupd-refresh.service`

