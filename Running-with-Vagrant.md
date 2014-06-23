## What is Vagrant ##
Vagrant is a tool used to quickly create fully configured virtual machines based on a predefined definition file.

### Prerequisites ###
1. Vagrant - Vagrant can be downloaded from [vagrantup.com][1]
  1. After installing Vagrant, run the command `vagrant plugin install vagrant-openstack-plugin`
1. [VirtualBox][2] **_OR_** an OpenStack server

### Running Vagrant###

#### VirtualBox ####
Executing the command `vagrant up` will create a virtual machine on VirtualBox

This machine will be configured with:
 * Java 7
 * MongoDB
 * Tomcat 7 - Tomcat can be accessed at [http://localhost:4567]
 * Git
 * Neon - Refer to the [[Demo Widget Guide|Demo Widget QuickStart Guide#connecting to the neon demo]] for details on accessing the demo. **Note** The port will be 4567 rather than 8080 as mentioned in the Demo guide.


##Puppet##
Vagrant will execute several commands, including the execution of a **puppet** configuration. For more information about puppet, refer to the [[Configuring with Puppet]] page.

[1]: http://www.vagrantup.com/downloads.html
[2]: https://www.virtualbox.org/wiki/Downloads
[3]: