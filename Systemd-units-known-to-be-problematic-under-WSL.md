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

This functionality requires the kernel modules _sg_ and _crypto_user_, which do not exist and cannot be loaded in the stock WSL kernel. To work around this without using a custom kernel, edit the local override file for the unit with `systemctl edit systemd-sysusers.service` and add the lines:

```
[Service]
LoadCredential=
```

Thanks to @xuanruiqi for tracking this one down (in [#190](https://github.com/arkane-systems/genie/issues/190)).

# systemd-networkd.service
#### & systemd-networkd-wait-online.service

On the default WSL2 image for Ubuntu 20.04 some cloud-native networking configurations are bundled. These try to do a DHCP-request multiple times which fail to complete, resulting in genie waiting a long time (2x 200 seconds + overhead) for a time-out. One solution for this would be to link everything network-related to `/dev/null` and remove `cloud-init` entirely, however, that is quite drastic.

Another workaround is to change the config of `cloud-init` to not configure networking (run as root):

```
cat << EOF > /etc/cloud/cloud.cfg.d/99_nonet.cfg
network:
  config: disabled
EOF
```

Cloud-init / udevadm will still try to do DHCP through dhclient, to avoid this taking a long time, change the timeout of dhclient (this is not used elsewhere):

```
sed -i 's/^timeout.*/timeout 1;/g' /etc/dhcp/dhclient.conf
```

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