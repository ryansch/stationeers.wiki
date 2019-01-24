Here's a reference guide on how to set up a Debian based VPS (linode, etc) to run stationeers.

1. Create your Debian based VPS and connect as root.
2. Update and install system packages.
```sh
apt-get update
apt-get -y upgrade
apt-get -y install iptables-persistent htop
```
3. Set the hostname.
```sh
echo "stationeers" > /etc/hostname
hostname -F /etc/hostname
```

4. Add entry to /etc/hosts external ip and hostname.
```sh
echo "<external ip>  stationeers" >> /etc/hosts
```

5. Create a user and give them sudo access.
```sh
adduser me
adduser me sudo
```

6. Disconnect from VPS.

7. Set up ssh keys with `ssh-copy-id root@<external ip>`.

8. SSH as the user you created earlier.

9. Update `/etc/ssh/sshd_config`:
- Change `PermitRootLogin` to `no`
- Change `PasswordAuthentication` to `no
- Add `UseDNS no`
- Optionally add the following block to further secure ssh:
```
KexAlgorithms curve25519-sha256@libssh.org
Protocol 2
HostKey /etc/ssh/ssh_host_ed25519_key
PasswordAuthentication no
ChallengeResponseAuthentication no
PubkeyAuthentication yes
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,umac-128-etm@openssh.com,hmac-sha2-512,hmac-sha2-256,umac-128@openssh.com
```

10. Restart ssh
```sh
sudo systemctl restart sshd
```