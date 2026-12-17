#This is the local hosts/inventory file.
#We have mentioned the variables in the hosts file itself.

#Two types of variables can be used here.
1. hosts vars
2. group vars

1. Below is the example of the group vars.

***********************hosts/inventory file***********************************

[ubuntu]
172.31.22.239

[amazon]
172.31.108.148
172.31.100.46

[ubuntu:vars]
file=/home/devops/stars
dir=/home/devops/gcp
copy=/home/devops/nicely
node_dest=/tmp/
pkg=apache2

[amazon:vars]
file=/home/devops/stars
dir=/home/devops/gcp
copy=/home/devops/nicely
node_dest=/tmp/
pkg=httpd

**********************************************

2. host vars

***********************hosts/inventory file*********************************

172.31.12.138 myfile=/etc/timezone mydir=/tmp/india mypkg=apache2,wget,curl
172.31.88.251 myfile=/etc/services mydir=/tmp/bangalore mypkg=nfs-kernel-server

************************************************************************

--------Group Vars Reference ----------------------

[web-server]
172.31.12.138
172.31.12.139


172.31.12.140 myfile=/etc/ld.conf mydir=/tmp/mumbai mypkg=curl
10.0.0.1
10.0.0.2
------

10.0.0.100

[db-server]
172.31.88.251
10.0.2.4
10.0.2.5
10.0.2.6
10.0.2.100


[web-server:vars]
myfile=/etc/timezone
mydir=/tmp/india
mypkg=apache2


[db-server:vars]
myfile=/etc/services
mydir=/tmp/bangalore
mypkg=nfs-kernel-server
