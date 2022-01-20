This document shows how to create Debian packages for [Apache Guacamole](https://guacamole.apache.org/). The packages are based on Debian's packages for Guacamole. The client package is built from upstream's WAR file, though.

Let's create a virtual machine.

    mkdir test-guacamole
    cd test-guacamole
    vagrant init generic/ubuntu2004
    vagrant up
    vagrant ssh

Install the build dependencies.

    sudo apt update
    sudo apt install -y \
     build-essential debhelper dh-systemd pkg-config git unzip \
     libavcodec-dev libavformat-dev libavutil-dev libcairo2-dev \
     libcunit1-dev freerdp2-dev libossp-uuid-dev libpango1.0-dev \
     libpulse-dev libssh2-1-dev libssl-dev libswscale-dev \
     libtelnet-dev libvncserver-dev libvorbis-dev libwebp-dev \
     libwebsockets-dev

Use the container's existing "vagrant" user to build the Guacamole packages.

    git clone https://github.com/voegelas/debian-mystuff

    cd ~/debian-mystuff/guacamole-server
    debian/rules get-orig-source
    dpkg-buildpackage -rfakeroot -uc -us

    cd ~/debian-mystuff/guacamole-client
    debian/rules get-orig-source
    dpkg-buildpackage -rfakeroot -uc -us

    cd ~/debian-mystuff/guacamole-auth-pam
    debian/rules get-orig-source
    dpkg-buildpackage -rfakeroot -uc -us

Let's test the created packages with a Telnet session in your web browser. First, install Guacamole in your container.

    cd ~ubuntu/debian-mystuff
    apt install -y tomcat8 telnetd
    dpkg -i libguac16_*.deb guacd_*.deb libguac-client-telnet0_*.deb
    dpkg -i guacamole_*.deb
    dpkg -i guacamole-auth-pam_*.deb

Add the below settings to the file "/etc/guacamole/unix-user-mapping.xml".

    <?xml version="1.0" encoding="UTF-8"?>
    <unix-user-mapping serviceName="guacamole">
        <config name="Telnet Connection" protocol="telnet">
            <param name="hostname" value="localhost" />
            <param name="username" value="${GUAC_USERNAME}" />
            <param name="password" value="${GUAC_PASSWORD}" />
        </config>

        <user name="ubuntu">
            <config-ref name="Telnet Connection" />
        </user>
    </unix-user-mapping>

Set the "ubuntu" user's password to something that you can easily remember.

    passwd ubuntu

Add the "tomcat8" user to the "shadow" group. This is not required in production when you are authenticating with LDAP or Kerberos.

    adduser tomcat8 shadow
    systemctl restart tomcat8.service

Get your container's IP address by running "ip addr show" in the container or "lxc list bionic-beaver" from the outside. In this example, the IP address is 10.92.188.185. Point your browser to Guacamole at `http://10.92.188.185:8080/guacamole`. Log in with the user "ubuntu" and the password that you have set.

Check the log files in the container's "/var/lib/tomcat8" directory if you cannot log in.

You can stop and delete the container by running the below commands on your host system.

    lxc stop test-guacamole
    lxc delete test-guacamole