## Завдання 1
```
diana@DESKTOP-E5EPJ14:/mnt/c/Users/HP EliteBook/Linux_2$ cd /
diana@DESKTOP-E5EPJ14:/$ ls
bin                boot  etc   init  lib.usr-is-merged  lost+found  mnt  proc  run   sbin.usr-is-merged  srv  tmp  var
bin.usr-is-merged  dev   home  lib   lib64              media       opt  root  sbin  snap                sys  usr
diana@DESKTOP-E5EPJ14:/$ cd /etc
diana@DESKTOP-E5EPJ14:/etc$ ls
PackageKit              dconf           hostname        mime.types           rc0.d          subuid-
X11                     debconf.conf    hosts           mke2fs.conf          rc1.d          sudo.conf
adduser.conf            debian_version  init.d          modprobe.d           rc2.d          sudo_logsrvd.conf
alternatives            default         inputrc         modules              rc3.d          sudoers
apparmor                deluser.conf    iproute2        modules-load.d       rc4.d          sudoers.d
apparmor.d              depmod.d        issue           mtab                 rc5.d          supercat
apport                  dhcp            issue.net       nanorc               rc6.d          sysctl.conf
apt                     dhcpcd.conf     kernel          netconfig            rcS.d          sysctl.d
bash.bashrc             dpkg            landscape       netplan              resolv.conf    systemd
bash_completion         e2scrub.conf    ld.so.cache     network              rmt            terminfo
bash_completion.d       environment     ld.so.conf      networkd-dispatcher  rpc            timezone
bindresvport.blacklist  environment.d   ld.so.conf.d    networks             rsyslog.conf   tmpfiles.d
binfmt.d                ethertypes      ldap            newt                 rsyslog.d      ubuntu-advantage
byobu                   fonts           legal           nsswitch.conf        security       ucf.conf
ca-certificates         fstab           libaudit.conf   opt                  selinux        udev
ca-certificates.conf    fuse.conf       locale.alias    os-release           sensors.d      update-manager
cloud                   gai.conf        locale.conf     pam.conf             sensors3.conf  update-motd.d
console-setup           glvnd           locale.gen      pam.d                services       vconsole.conf
credstore               gnutls          localtime       passwd               sgml           vim
credstore.encrypted     gprofng.rc      logcheck        passwd-              shadow         vtrgb
cron.d                  groff           login.defs      perl                 shadow-        vulkan
cron.daily              group           logrotate.conf  pm                   shells         wgetrc
cron.hourly             group-          logrotate.d     polkit-1             skel           wsl-distribution.conf
cron.monthly            gshadow         lsb-release     profile              ssh            wsl.conf
cron.weekly             gshadow-        machine-id      profile.d            ssl            xattr.conf
cron.yearly             gss             magic           protocols            subgid         xdg
crontab                 gtk-3.0         magic.mime      python3              subgid-        xml
dbus-1                  host.conf       manpath.config  python3.12           subuid         zsh_command_not_found
diana@DESKTOP-E5EPJ14:/etc$ ls /home
diana
```

## Завдання 2
```
diana@DESKTOP-E5EPJ14:/mnt/c/Users/HP EliteBook/Linux_2$ mkdir ~/lab2
diana@DESKTOP-E5EPJ14:/mnt/c/Users/HP EliteBook/Linux_2$ cd ~/lab2
diana@DESKTOP-E5EPJ14:~/lab2$ touch file.txt
diana@DESKTOP-E5EPJ14:~/lab2$ cp file.txt file_copy.txt
diana@DESKTOP-E5EPJ14:~/lab2$ mv file_copy.txt renamed_file.txt
diana@DESKTOP-E5EPJ14:~/lab2$ ln file.txt hardlink_file
diana@DESKTOP-E5EPJ14:~/lab2$ ln -s file.txt softlink_file
diana@DESKTOP-E5EPJ14:~/lab2$ find . -name "file.txt"
./file.txt
```

## Завдання 3
```
diana@DESKTOP-E5EPJ14:~/lab2$ ls -l file.txt
-rw-r--r-- 2 diana diana 0 May  4 20:08 file.txt
diana@DESKTOP-E5EPJ14:~/lab2$ chmod 444 file.txt
diana@DESKTOP-E5EPJ14:~/lab2$ chmod u+w file.txt
diana@DESKTOP-E5EPJ14:~/lab2$ umask
0022
diana@DESKTOP-E5EPJ14:~/lab2$ umask 022

diana@DESKTOP-E5EPJ14:~/lab2$ sudo adduser trainee
[sudo] password for diana: 
info: Adding user `trainee' ...
info: Selecting UID/GID from range 1000 to 59999 ...
info: Adding new group `trainee' (1001) ...
info: Adding new user `trainee' (1001) with group `trainee (1001)' ...
info: Creating home directory `/home/trainee' ...
info: Copying files from `/etc/skel' ...
New password: 
Retype new password: 
passwd: password updated successfully
Changing the user information for trainee
Enter the new value, or press ENTER for the default
        Full Name []: Diana
        Room Number []: 
        Work Phone []: 
        Home Phone []: 
        Other []: 
Is the information correct? [Y/n] 
info: Adding new user `trainee' to supplemental / extra groups `users' ...
info: Adding user `trainee' to group `users' ...
diana@DESKTOP-E5EPJ14:~/lab2$ sudo usermod -aG sudo trainee
diana@DESKTOP-E5EPJ14:~/lab2$ grep "trainee" /etc/passwd
trainee:x:1001:1001:Diana,,,:/home/trainee:/bin/bash
```