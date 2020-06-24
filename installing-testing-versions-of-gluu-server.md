Howto install testing versions on,
- as ROOT user run the following commands:

Ubuntu 18.04:
1- echo "deb https://repo.gluu.org/ubuntu/ bionic-devel main" > /etc/apt/sources.list.d/gluu-repo.list
2- curl https://repo.gluu.org/ubuntu/gluu-apt.key | apt-key add -
3- apt-get update
4- apt-get install gluu-server

Ubuntu 20.04:
1- echo "deb https://repo.gluu.org/ubuntu/ focal-devel main" > /etc/apt/sources.list.d/gluu-repo.list
2- curl https://repo.gluu.org/ubuntu/gluu-apt.key | apt-key add -
3- apt-get update
4- apt-get install gluu-server

Debian 10:
1- echo "deb https://repo.gluu.org/debian/ buster-testing main" > /etc/apt/sources.list.d/gluu-repo.list
2- curl https://repo.gluu.org/debian/gluu-apt.key | apt-key add -
3- apt-get update
4- apt-get install gluu-server

Centos7:
1- wget https://repo.gluu.org/centos/Gluu-centos7-testing.repo -O /etc/yum.repos.d/Gluu.repo
2- wget https://repo.gluu.org/centos/RPM-GPG-KEY-GLUU -O /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
3- rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
4- yum clean all
5- yum install gluu-server

Centos8:
1- wget https://repo.gluu.org/centos/Gluu-centos8-testing.repo -O /etc/yum.repos.d/Gluu.repo
2- wget https://repo.gluu.org/centos/RPM-GPG-KEY-GLUU -O /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
3- rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
4- yum clean all
5- yum install gluu-server

RHEL7:
1- wget https://repo.gluu.org/rhel/Gluu-rhel7-testing.repo -O /etc/yum.repos.d/Gluu.repo
2- wget https://repo.gluu.org/rhel/RPM-GPG-KEY-GLUU -O /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
3- rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
4- yum clean all
5- yum install gluu-server

RHEL8:
1- wget https://repo.gluu.org/rhel/Gluu-rhel8-testing.repo -O /etc/yum.repos.d/Gluu.repo
2- wget https://repo.gluu.org/rhel/RPM-GPG-KEY-GLUU -O /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
3- rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-GLUU
4- yum clean all
5- yum install gluu-server