Howto install testing versions on,
- as ROOT user run the following commands:

Ubuntu 18.04:
1. echo "deb https://repo.gluu.org/ubuntu/ bionic-devel main" > /etc/apt/sources.list.d/gluu-devel-repo.list
1. curl https://repo.gluu.org/ubuntu/gluu-apt.key | apt-key add -
1. apt-get update
1. apt-get install gluu-server

Ubuntu 20.04:
1. echo "deb https://repo.gluu.org/ubuntu/ focal-devel main" > /etc/apt/sources.list.d/gluu-devel-repo.list
1. curl https://repo.gluu.org/ubuntu/gluu-apt.key | apt-key add -
1. apt-get update
1. apt-get install gluu-server

Debian 10:
1. echo "deb https://repo.gluu.org/debian/ buster-testing main" > /etc/apt/sources.list.d/gluu-testing-repo.list
1. curl https://repo.gluu.org/debian/gluu-apt.key | apt-key add -
1. apt-get update
1. apt-get install gluu-server

Centos7:
1. 1- wget https://repo.gluu.org/centos/Gluu-centos-7-testing.repo -O /etc/yum.repos.d/Gluu-testing.repo
1. 2- wget https://repo.gluu.org/centos/RPM-GPG-KEY-GLUU -O /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
1. 3- rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
1. 4- yum clean all
1. 5- yum install gluu-server

Centos8:
1. wget https://repo.gluu.org/centos/Gluu-centos-8-testing.repo -O /etc/yum.repos.d/Gluu-testing.repo
1. wget https://repo.gluu.org/centos/RPM-GPG-KEY-GLUU -O /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
1. rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
1. yum clean all
1. yum install gluu-server

RHEL7:
1. wget https://repo.gluu.org/rhel/Gluu-rhel-7-testing.repo -O /etc/yum.repos.d/Gluu-testing.repo
1. wget https://repo.gluu.org/rhel/RPM-GPG-KEY-GLUU -O /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
1. rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
1. yum clean all
1. yum install gluu-server

RHEL8:
1. wget https://repo.gluu.org/rhel/Gluu-rhel-8-testing.repo -O /etc/yum.repos.d/Gluu-testing.repo
1. wget https://repo.gluu.org/rhel/RPM-GPG-KEY-GLUU -O /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
1. rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
1. yum clean all
1. yum install gluu-server