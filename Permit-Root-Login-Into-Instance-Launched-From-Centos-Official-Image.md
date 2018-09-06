Login as the user “centos”: 
# ssh -i PrivateKey.pem  centos@Floating-IP-Address
Change to root: # sudo -s
Edit the file “/root/.ssh/authorized_keys” (# vi /root/.ssh/authorized_keys) and keep it only contains the key  (starts with “sh-rsa”) without the restrictions that exist at the begining of the file.
Open the file “/etc/ssh/sshd_config” and uncomment the line “PermitRootLogin yes”
Restart SSH daemon: # systemctl restart sshd