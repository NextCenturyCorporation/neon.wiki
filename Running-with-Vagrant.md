##Vagrant##

### What is Vagrant ###
Vagrant is a tool used to quickly create fully configured virtual machines based on a predefined definition file.

### Prerequisites ###
1. Vagrant - Vagrant can be downloaded from [vagrantup.com][1]
  1. After installing Vagrant, run the command `vagrant plugin install vagrant-openstack-plugin`
1. [VirtualBox][2] **_OR_** an OpenStack server

###Puppet###
Vagrant will execute several commands, including the execution of a **puppet** configuration. For more information about puppet, refer to the [[Configuring with Puppet]] page.

[1]: http://www.vagrantup.com/downloads.html
[2]: https://www.virtualbox.org/wiki/Downloads
[3]: