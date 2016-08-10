## 1. Prerequisites
### 1.1 mongo/rabbit-mq installation

* RabbitMQ:
Detailed location here:  
https://www.rabbitmq.com/install-rpm.html   
**Remark:** the package need to be installed is erlang, NOT esl-erlang.

* MongoDB:
Follow the instruction here:   
https://docs.mongodb.com/v3.0/tutorial/install-mongodb-on-red-hat/

### 1.2 isc-dhcp install from source
Original reference is [here](http://prefetch.net/articles/iscdhcpd.html).  

Need to run following command as sudo or su.  
`$ curl http://ftp.isc.org/isc/dhcp/dhcp-4.1.0.tar.gz > dhcp-4.1.0.tar.gz`  
`$ tar xfvz dhcp-4.1.0.tar.gz`  
`$ cd dhcp-4.1.0`  
`$ ./configure --prefix=/usr/local`  
`$ make && make install`  

After installation, there should be configuration directory at following path:  
`/etc/dhcp/`

And put [configuration file](https://github.com/RackHD/RackHD/blob/master/packer/ansible/roles/isc-dhcp-server/files/dhcpd.conf) at:  
`/etc/dhcp/dhcp.conf`

### 1.3 install n from script

### 1.4 firewall management

### 1.5 network configuration

## 2. Product modification
### 2.1 Add feature: daemon control scripts for on-* daemons

### 2.2 Bug fix: on-dhcp-proxy cannot show correct port listening status