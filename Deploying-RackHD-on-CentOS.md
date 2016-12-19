## 1. Prerequisites

After CentOS 7 is installed and have a sudoer account and root account enabled. Then install following components. The installation of components is not ordered.

### 1.1 mongo/rabbit-mq installation

* RabbitMQ:
Detailed location here:  
https://www.rabbitmq.com/install-rpm.html   
**Remark:** the package need to be installed is erlang, NOT esl-erlang.

* MongoDB (Not needed if you are using docker to run RackHD):
Follow the instruction here:   
https://docs.mongodb.com/v3.0/tutorial/install-mongodb-on-red-hat/

### 1.2 set-up network interfaces

run command:  
`nmtui`  
and use graphical interface setup the network interfaces.  

Set up the southbound interface as:  

ip address: 172.31.128.1  
netmask: 255.255.240.0  
broadcast: 172.31.128.255  
gateway: 172.31.128.1  
DNS: 172.31.128.1  
Router: 172.31.128.254

### 1.3 isc-dhcp install from source
Original reference is [here](http://prefetch.net/articles/iscdhcpd.html).  

First, install the isc-dhcp daemon from source code. Run following command as sudo or su.  
`$ wget http://ftp.isc.org/isc/dhcp/4.3.4/dhcp-4.3.4.tar.gz`  
`$ tar xfvz dhcp-4.3.1.tar.gz`  
`$ cd dhcp-4.3.1`  
`$ ./configure --prefix=/usr/local`  
`$ make && make install`  

After installation, there should be configuration directory at following path:  
`/etc/dhcp/`

Then, put [configuration file](https://github.com/RackHD/RackHD/blob/master/packer/ansible/roles/isc-dhcp-server/files/dhcpd.conf) at:  
`/etc/dhcp/dhcp.conf`

Then touch the lease file with:  
`$ touch /var/db/dhcpd.leases`

Finally, start the service with command:  
`$ /usr/local/sbin/dhcpd -q -lf /var/db/dhcpd.leases -cf /etc/dhcpd.conf`

### 1.4 install n from script
Simply follow the instrcuction here at:  
https://github.com/mklement0/n-install  

### 1.5 firewall management
Currently there is no accurate exception list that firewall need to manage. Simply turn off and disable firewall here in CentOS.  

Original instruction is here: http://www.liquidweb.com/kb/how-to-stop-and-disable-firewalld-on-centos-7/  

To stop and disable firewall, simply run following commands:  
`$ systemctl stop firewalld`  
`$ systemctl disable firewalld`  

### 1.6 miscellaneous requirements
Here is the list of required components that varies depending on which version of CentOS Linux you are installing.  
* snmp  
* ipmitool  

## 2. Install and configure RackHD
### 2.1 Install and Run RackHD via Git

&nbsp;&nbsp;&nbsp;&nbsp;a. Use git to clone following list of repositories  

| Repository name | Git url |
|---|---|
|on-taskgraph|https://github.com/RackHD/on-taskgraph.git|
|on-dhcp-proxy|https://github.com/RackHD/on-dhcp-proxy.git|
|on-http|https://github.com/RackHD/on-http.git|
|on-tftp|https://github.com/RackHD/on-tftp.git|
|on-syslog|https://github.com/RackHD/on-syslog.git|  

&nbsp;&nbsp;&nbsp;&nbsp;b. Go to each of the cloned direcotry and run following commands:

&nbsp;&nbsp;&nbsp;&nbsp;`$ git pull`  
&nbsp;&nbsp;&nbsp;&nbsp;`$ npm install`

&nbsp;&nbsp;&nbsp;&nbsp;c. Configure RackHD

&nbsp;&nbsp;&nbsp;Download this [file](https://github.com/RackHD/RackHD/blob/master/packer/ansible/roles/monorail/files/config.json) to  

`/opt/monorail/config.json`  

&nbsp;&nbsp;&nbsp;&nbsp;d. Get boot image

&nbsp;&nbsp;&nbsp;Use `wget` to download follwing image at corresponding locations (URL may vary based on version):
* ///on-http/static/http/common:  
https://dl.bintray.com/rackhd/binary/builds/base.trusty.3.16.0-25-generic.squashfs.img  
https://dl.bintray.com/rackhd/binary/builds/discovery.overlay.cpio.gz  
https://dl.bintray.com/rackhd/binary/builds/initrd.img-3.16.0-25-generic  
https://dl.bintray.com/rackhd/binary/builds/vmlinuz-3.16.0-25-generic  

* ///on-tftp/static/tftp:  
https://dl.bintray.com/rackhd/binary/ipxe/monorail.ipxe
https://dl.bintray.com/rackhd/binary/ipxe/monorail-efi32-snponly.efi
https://dl.bintray.com/rackhd/binary/ipxe/monorail-efi64-snponly.efi
https://dl.bintray.com/rackhd/binary/ipxe/monorail-undionly.kpxe

### 2.2 Install RackHD through docker
&nbsp;&nbsp;&nbsp;&nbsp; a. Pull docker configuration directory  
* Simply clone the latest version of this git repository:   
https://github.com/RackHD/RackHD.git  

* Use the basic version of docker images  
`$ cd /wherever/RackHD/docker`  
`$ mv docker-compose.yml docker-compose.yml.full`  
`$ ln -s docker-compose-centos.yml docker-compose.yml`  

&nbsp;&nbsp;&nbsp;&nbsp; b. Install docker-compose  
* From this step on, all the details comes from the document [here](https://github.com/RackHD/RackHD/tree/master/docker) only highlight the outstanding part here.  

* Install and run [docker-compose](https://docs.docker.com/compose/install/) and its prerequisites provided by docker.
  
&nbsp;&nbsp;&nbsp;&nbsp; c. Run docked RackHD  
* For directly running: simply do (after make sure the internet connection is good)  
`$ sudo docker-compose pull`  
`$ sudo docker-compose up`
  
&nbsp;&nbsp;&nbsp;&nbsp; d. Manage images  
* The mounted file system (accessible from southbound) is at `/wherever/RackHD/docker/files/mount`  
* The configuration file is at `/wherever/RackHD/docker/monorail/config.json`  
* If any of these static files/folders got changed, stop the docker-compose and run following commands to restart docker services.   
`$ docker-compose restart`  
`$ docker-compose up`  

## 3. Future work to RackHD
### 3.1 Add feature: daemon control scripts for on-* daemons

Script for making on-http, on-syslog, on-dhcp-proxy, on-taskgraph and on-tftp system daemons that can use following command to control:  
`$ sudo service <service-name> start/stop/restart`

### 3.2 Bug fix: on-dhcp-proxy cannot show correct port listening status
on-dhcp-proxy log reports listening port 4011 when firewall is blocking this port. Need to add firewall check/port check on start up.

### 3.3 Research: ethernet port exception list in firewall
As mentioned in 1.4, need a way to manage firewall on CentOS.