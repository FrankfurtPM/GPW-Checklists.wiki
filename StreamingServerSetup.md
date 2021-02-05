
# HostEurope setup in KIS

  * Debian 10.0
  * Allow only ssh-key login
  * Wait
  * Set up your local ~/.ssh/config with connection details, nickname "videoenc"

# Log in as root

    ssh root@videoenc

# Debian aktualisieren

    apt update
    apt upgrade

Set timezone to Europe/Berlin

    timedatectl set-timezone Europe/Berlin

(re)install grub to /dev/sda, during grub update

# Use debian buster-backports and debian-multimedia repo

    wget https://www.deb-multimedia.org/pool/main/d/deb-multimedia-keyring/deb-multimedia-keyring_2016.8.1_all.deb
    dpkg -i deb-multimedia-keyring_2016.8.1_all.deb


    deb http://www.deb-multimedia.org buster main non-free
    deb http://www.deb-multimedia.org buster-backports main

    deb http://deb.debian.org/debian buster-backports main contrib non-free
    deb-src http://deb.debian.org/debian buster-backports main contrib non-free

Rerun the updates

    apt update
    apt upgrade


# Install lxde, obs, xrdp, x264 encoder

    apt install task-lxde-desktop xrdp obs-studio x264

    adduser xrdp ssl-cert

# Create user gpw

    adduser gpw --disabled-password --name "GPW-Video"
    usermod -aG sudo gpw

# Copy credentials to user

    mkdir ~gpw/.ssh
    cat /root/.ssh/authorized_keys >> /home/gpw/.ssh/authorized_keys

# disable password logins for sshd

    vi /etc/ssh/sshd_config

    PasswordAuthentication no

Test with

    ssh -o PasswordAuthentication=yes -o PreferredAuthentications=keyboard-interactive,password -o PubkeyAuthentication=no gpw@videoenc

# reboot

    reboot now

# Use rdesktop to connect to newly rebooted machine

    rdesktop -u gpw -p oh-so-secret videoenc.example.com -g 1920x1200

# Change xrdp.ini to listen only on localhost

We need to prevent xrdp from binding as ipv6, hence we use a nasty
hack:

    address=127.0.0.2
    port=13389

Check that xrdp only listens locally

    systemctl restart xrdp ; systemctl status xrdp ;  netstat --tcp -a

# Reconnect through ssh+rdesktop

## Set up the tunnel

    ssh gpw@videoenc -f -L 3389:127.0.0.2:13389 sleep 10

This tunnel will close after 10 seconds, but existing connections will be
kept alive. So within the next 10 seconds, launch the next command.

## Connect to the desktop

    rdesktop -u gpw -p oh-so-secret localhost:3389 -g 1920x1200

# Launch OBS, run auto-config wizard for 1920x1080

# Be content.

# Build custom/latest OBS

    apt remove obs-studio
    # we will replace it with our own

# Install build packages as root

# Run compile as gpw

Check the instructions at
https://obsproject.com/wiki/Install-Instructions#linux-build-directions
again!

   dpkg -i /home/gpw/obs-build/obs-studio/build/obs-studio_20210202-git-1_amd64.deb

# enjoy new HTML backgrounds

# Build obs-websocket

https://github.com/Palakis/obs-websocket/

https://github.com/Palakis/obs-websocket/blob/4.x-current/BUILDING.md

    sudo apt-get install libboost-all-dev
    git clone --recursive https://github.com/Palakis/obs-websocket.git
    cd obs-websocket
    mkdir build && cd build
    cmake -DLIBOBS_INCLUDE_DIR="/home/gpw/obs-build/obs-studio" -DCMAKE_INSTALL_PREFIX=/usr -DUSE_UBUNTU_FIX=true ..
    make -j24
    sudo make install

Start OBS

Tools->WebSocket Server Settings -> "Enable Authentication", "Set Password"
